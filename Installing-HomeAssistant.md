HA will run in a python virtual environment, on vanilla rPi Jessie. If you are running jessie, skip to the next step.

    sudo apt-get update
    sudo apt-get upgrade -y

Note: Since Home Assistant now requires Python >= 3.5.3, we download, if you are using the rPi with Debian Jessie, you need to either compile from source, or upgrade to the stretch distribution to have an up to date Python 3.5.

1. Upgrade

Open /etc/apt/sources.list and change the first line from `jessie` to `stretch`

    sudo nano /etc/apt/source.list
    <make change>
    sudo apt-get update
    sudo apt-get dist-upgrade

2. Compile and install it

  wget https://www.python.org/ftp/python/3.5.3/Python-3.5.3.tar.xz

    tar -xvf Python-3.5.3.tar.xz
    cd Python-3.5.3
    ./configure
    make
    make altinstall

Now that Python is installed, we add a new user named homeassistant, create some directories and gives the right permissions

    sudo useradd -rm homeassistant
    cd /srv
    sudo mkdir homeassistant
    sudo chown homeassistant:homeassistant homeassistant

Now we change to the `homeassistant` user, and start /bin/bash as the shell

    sudo su -s /bin/bash homeassistant
    cd /srv/homeassistant

***
Since ensurepip is not installed by default, we need to install python3-venv, and python3-pip before starting our virtual environment

    sudo apt-get install python3-pip python3-venv

These will not be available to run as commands, but will give you the tools necessary for running the virtual environment in a correct manner.

***

If you're having problems with venv reporting missing pip, you can do it like this

    python3 -m venv --without-pip .
    source bin/activate
    curl https://bootstrap.pypa.io/get-pip.py | python3
    deactivate
    source venvdir/bin/activate

***

Now on to installing home assistant. Since we are doing this in a virtual environment, we first need to install the `wheel` package.

    python3 -m pip install wheel
    python3 -m pip install --upgrade homeassistant