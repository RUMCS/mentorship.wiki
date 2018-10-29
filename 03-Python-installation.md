In order to prepare our VM for Python development go to this link: [https://cloud.google.com/python/setup](https://cloud.google.com/python/setup)

Linux

Most Linux distributions include recent versions of Python. Install the appropriate packages for your distribution. For Debian and Ubuntu, these packages are python, python-dev, python3, and python3-dev:

sudo apt update
sudo apt install python python-dev python3 python3-dev
You will also need pip. While Debian and most other distributions include a python-pip package, we recommend that you install pip yourself to get the latest version:

wget https://bootstrap.pypa.io/get-pip.py

sudo python get-pip.py

Afterwards, you should have pip:

$ pip --version
pip 9.0.1 from /usr/local/lib/python2.7/dist-packages (python 2.7)

Your version of pip might be newer than the output shown here.


Installing and using virtualenv
virtualenv ("virtual environment") is a tool that creates isolated Python environments. These isolated environments can have their own separate versions of Python packages, which allows you to isolate your projects dependencies from the dependencies of other projects. We recommend that you always use a per- project virtualenv when developing locally with Python.

You will need to install virtualenv globally before you can use it. It doesn't matter if you install it with Python 2 or Python 3:

pip install --upgrade virtualenv
Note: For macOS users, use pip2 install --upgrade virtualenv or pip3 install --upgrade virtualenv instead.
After you install virtualenv, you can create a virtualenv in your project. Use the --python flag to tell virtualenv which Python version to use:

cd your-project
virtualenv --python python3 env
If you're on Windows, you may need to specify the full path to the Python installation directory:

virtualenv --python "c:\python36\python.exe" env
virtualenv will create a virtual copy of the entire Python installation in the env folder.

After the copy is created, you'll need to "activate" the virtualenv. Activating the virtualenv tells your shell to use the virtualenv's paths for Python.

source env/bin/activate
