We support integration tests running on Travis CI using a stack consisting of containerized fapolicyd, Podman, and Bats.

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
  - the file `simple.rules` from the integration testing etc directory is installed in the container as `/etc/fapolicyd/fapolicyd.rules`
  - a sample script from the integration testing bin directory is copied into a volume
  - for demonstration purposes the volume is mounted as `/allow` and `/deny`
2. In the deny test the script under the /deny volume is called and fapolicyd rejects the execution
3. In the allow test the script is again called but from the /allow volume, this time fapolicyd allows the execution

This works because fanotify events are propagated for volume directories.

Requirements
- Privileged container
- Modifications to volume directories
- Podman


### Future

- Roll this into a reusable library that contains the docker build and bats scripts and helpers
- Investigating modifications to fapolicyd to allow rootless containers to run with `cap-add` rather than as privileged

### Reference
- Bats https://github.com/bats-core/bats-core
- Podman https://podman.io/
- https://ortiz.sh/linux/2020/01/11/FANOTIFY-DOCKER.html
- https://blog.yadutaf.fr/2015/04/25/how-i-shrunk-a-docker-image-by-98-8-featuring-fanotify/
