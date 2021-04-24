## As a user

Download the distribution RPM and install...


## As a developer

The [Dockerfile](https://github.com/ctc-oss/fapolicy-analyzer/blob/master/scripts/docker/Dockerfile) is a good reference to set up and build the system as it does all of that.

But it goes something like 

```
# install rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# install python
dnf install python38 python38-devel

# install pipenv
pip install pipenv

# from the python directory
pipenv install --dev

# install the bindings
pipenv run python setup.py develop

# from the python/fapolicy_analyzer directory
python -m ui
```

To run the integration tests you need
- Podman installed, see https://podman.io/getting-started/installation
- Bats installed, run `scripts/install_bats.sh`

From the root directory you can run all tests with

```
bats tests/bats
```

or a specific test

```
bats tests/bats/basic_trust.bats
```


```

## The fastest demo

Start a container
- `sudo podman run --rm -it --privileged --entrypoint='' ctcoss/fapolicy-analyzer bash`

Run the python examples
```
[root@463dbb504ac8 app]# python3 examples/changeset.py 
system1 has 0 trust entries
adding 5 trust entries
adding 5 trust entries
applying changeset to current state...
system2 has 5 trust entries
applying changeset to current state...
system3 has 10 trust entries
```
