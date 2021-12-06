Development resources
===
Various development resources.

## Python GTK+ 3 with Glade
- [glade schema directory](ui/glade)
- https://python-gtk-3-tutorial.readthedocs.io/en/latest/builder.html
- https://pygobject.readthedocs.io/en/latest/getting_started.html

## python bindings
- [python bindings directory](py)
- https://github.com/PyO3/pyo3
- https://github.com/PyO3/setuptools-rust

## Development Notes ##
Task and issue specific observations and notes.
- [polkit Integration](fapa_polkit_integration)

## Environment setup

### Ubuntu 20.04
```
apt install -y python3.9 python3.9-dev
pipenv --python 3.9
```
### Fedora 34
Depending on the state of your system in terms of currently installed packages, you may or may not need to install the following:
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
sudo dnf install -y python-devel # python 3.9.+ is the default
sudo dnf install -y cairo cairo-devel python3-wheel gcc zlib-devel bzip2 bzip2-devel \
  readline-devel sqlite sqlite-devel openssl-devel tk-devel git python3-cairo-devel \
  cairo-gobject-devel gobject-introspection-devel dbus-devel
pip install pipenv --user
```
Install the `fapolicyd` daemon and add your non-root development user to the fapolicyd group. You won't be able to deploy your trust changes nor start or stop the daemon directly, but the application will run. The daemon will need to be executed at least once to create 
```
sudo dnf install fapolicyd
sudo usermod -a -G fapolicyd development_user

# Set the fapolicyd daemon to run in permissive mode. Modify /usr/lib/systemd/system/fapolicyd.service:
# ExecStart=/usr/sbin/fapolicyd --permissive
sudo <your choice of editor> /usr/lib/systemd/system/fapolicyd.service

# Start the daemon
sudo systemctl start fapolicyd.service
```
With the above installed, I successfully set up my virtual environment, built the bindings, and ran the utility from the top-level repository directory with the standard command sequence:
```
pipenv install --dev
pipenv shell
python setup.py develop
python -m fapolicy_analyzer.ui
```