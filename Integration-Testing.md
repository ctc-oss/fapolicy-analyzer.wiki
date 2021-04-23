We support integration tests running on Travis CI using a stack consisting of containerized fapolicyd, Podman, and Bats.  The same tests run locally on your development machine or in your CI process in the cloud.  The current integration testing suite (a whopping three tests) runs in ~90 seconds on Travis CI.

The examples shown below are in our CI process and currently run on every pull request and on every commit to master.

### tl;dr;

We are running fapolicyd in a container, using Podman, from a host machine that has a kernel with appropriate fanotify support.  Any directory that is volumed in from the host system can be written from the container and the containerized fapolicyd will pick up the events and do what it does.  We add in some conveniences to make tests look pretty and easier to setup, define, and run.  We use Travis for cloud CI because we need a VM, other services may also provide this but GitHub Actions does not. 


### A basic example
A basic test file looks like this ([basic_fapolicy.bats](https://github.com/ctc-oss/fapolicy-analyzer/blob/master/tests/bats/basic_fapolicyd.bats)).

```bash
setup() {
  load "helper/podman"
  setup_with_rules ctcoss/fapolicyd simple.rules
  add bin/simple.sh
}

@test "rule: deny script" {
  run in_container /deny/simple.sh
  assert_output --partial "permission denied"
}

@test "rule: allow script" {
  run in_container /allow/simple.sh
  assert_output "OK"
}
```

1. `setup` sets up the environment for each test.
  - tests run in a Podman container using image `ctcoss/fapolicyd`
  - `simple.rules` from the integration testing etc directory is installed in the container as `/etc/fapolicyd/fapolicyd.rules`
  - a sample script from the integration testing bin directory is copied into a volume
  - for demonstration purposes the volume is mounted as `/allow` and `/deny`
2. In the deny test the script under the /deny volume is called and fapolicyd rejects the execution
3. In the allow test the script is again called but from the /allow volume, this time fapolicyd allows the execution


### A slightly more complex example
This example demonstrates updating the trust database and restarting fapolicyd all while validating the expected output of each step.

```bash
setup() {
  load "helper/podman"
  setup_with_rules ctcoss/fapolicy-analyzer trust.rules
  add bin/simple.sh
}

@test "trust: add" {
  # initially denied :thumbs_down:
  run in_container /deny/simple.sh
  assert_output --partial "permission denied"

  # trust the script
  run in_container python3 examples/add_trust.py /deny/simple.sh
  assert_output --partial "applying"
  assert_output --partial "signaling"

  # give fapolicyd a second to update
  sleep 1

  # check the db for the script
  run in_container python3 examples/show_ancillary.py
  assert_output --partial "/deny/simple.sh"

  # now its runs :thumbs_up:
  run in_container /deny/simple.sh
  assert_output "OK"
}
```

1. Again the `setup` function prepares the environment for the unit test
  - this time using our image with fapolicy tools installed.
  - we use a different set of rules for this test that consults the trust database
2. The test begins by trying to execute an untrusted script, which is denied as expected
3. Using the fapolicy library we add the script to the trust database, verifying the expected output
4. Pause a second, the fapolicyd update signal is not a blocking operation (yet)
5. Verify that the trust entry for the script has been added to the fapolicyd lmdb trust database
6. Execute the previously untrusted script, this time it completes successfully as verified by the output


### Requirements
- Podman
- Privileged container
- Modifications to volume directories
- For CI a VM is required, we use Travis CI 


### Future
- Parse useful messages from the fapolicy log to declare in tests
  - eg. `wait_for_update` to parse the trust database updated message so that the test execution blocks until received
- Roll this into a reusable library that contains the docker build and bats scripts and helpers
- Investigating modifications to fapolicyd to allow rootless containers to run with `cap-add` rather than as privileged

### Reference
- Bats https://github.com/bats-core/bats-core
- Podman https://podman.io/
- https://github.com/jw3/example-fapolicyd-integration-tests
- https://ortiz.sh/linux/2020/01/11/FANOTIFY-DOCKER.html
- https://blog.yadutaf.fr/2015/04/25/how-i-shrunk-a-docker-image-by-98-8-featuring-fanotify/
