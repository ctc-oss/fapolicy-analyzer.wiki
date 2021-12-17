# Using scripted VMs as development environments

## Creating the development VMs

To create a Fedora 34 development environment, go to the `scripts/vagrant/fc34` directory in this repo and issue the command:

```{shell}
ENV="dev" vagrant up
```

To create a RedHat Enterprise Linux 8 (RHEL8) development environment, go to the `scripts/vagrant/rhel8` directory in this repo and issue the command:

```{shell}
export RHSM_USERNAME="<USERNAME-HERE>"
export RHSM_PASSWORD="<PASSWORD-HERE>"
ENV="dev" vagrant up
```

Be sure to populate the environment variables `RHSM_USERNAME` and `RHSM_PASSWORD` with your RedHat subscription credentials prior to running vagrant up in this directory.  If you don't have a RedHat account, you can get one for free [here](https://sso.redhat.com/auth/realms/redhat-external/login-actions/registration?client_id=rhd-web&tab_id=zXZZLn2YOxs).

## Development using the VMs

The VMs are using a host-side persisted shared folder called `.shared` that resides in the folder where vagrant was run.  Inside the VM, this folder is mounted to `/shared`.  In this shared folder is a `vagrant/git/fapolicy-analyzer` folder where the source repository is cloned and the `origin/master` branch is checked out and built *by default*.  If a branch other than `origin/master` is desired, you can use the environment variable `GIT_BRANCH` when doing a `vagrant up` or `vagrant provision` and the branch indicated will be checked out and built instead.  When logging in as the `vagrant` user, from the vagrant home direcory, there is a `git` symlink that will take you to `/shared/vagrant/git`, then from there is a folder called `fapolicy-analyzer` where development and testing can take place. Typically I like to use a IDE on my host system (vscode) to make changes and then inside the VM, do the building and testing.  From the host machine, you can use `git` to `pull` and `push` code into and from the `.shared` directory.  I prefer to treat my development and testing environment like [cattle rather than pets](http://cloudscaling.com/blog/cloud-computing/the-history-of-pets-vs-cattle/) and have gotten a lot of milage doing so.

## Rebuilding

From the top of the repo in the VM:

```{shell}
pipenv install --dev
pipenv run python setup.py develop
```

## Running the fapolicy_analyzer UI

From the top of the repo in the VM:

```{shell}
pipenv run python -m fapolicy_analyzer.ui
```
## Vagrant Demo Scenarios
The current vagrant/ansible scripting runs a vagrant VM instance through a number of user scenarios that generate fapolicyd events that are captured within the logs.

