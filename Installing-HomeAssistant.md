HA will run in a python virtual environment, on vanilla rPi Jessie.

    sudo apt-get update
    sudo apt-get upgrade -y

Note: Since Home Assistant now requires Python >= 3.5.3, we download, if you are using the rPi with Debian Jessie, you need to either compile from source, or upgrade to the stretch distribution to have an up to date Python 3.5.

1. Upgrade

Open /etc/apt/sources.list and change the first line from `jessie` to `stretch`

    sudo nano /etc/apt/source.list
    <make change>
    sudo apt-get update
    sudo apt-get dist-upgrade

2. Compile and install it.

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

Here we create a new virtual environment. Since pip is a a bit messed up, for reasons, we create the venv without pip and install it properly

    python3 -m venv --without-pip .
    source bin/activate
    curl https://bootstrap.pypa.io/get-pip.py | python3
    deactivate
    source venvdir/bin/activate
    python3 -m pip install --upgrade homeassistant


***

(https://gist.github.com/jaydenkieran/75b2bbc32b5b70c4fdfb161ecdb6daa2)
Debian Jessie does not come with the correct Python version out of the box, and instead comes with Python 2. To be able to install Python 3(.5), we have a few options. We could build and install from source, but as per Debian's website, we shouldn't do this. Instead, we will use pyenv, a tool that allows users to switch Python versions easily without breaking their system.

Requirements:

`sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev \
libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev \
xz-utils tk-dev`

Installing pyenv
To install pyenv, we will use the official installer.

`curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash`

Add pyenv to path

    nano ~/.bash_profile
    export PATH="/home/homeassistant/.pyenv/bin:$PATH"
    eval "$(pyenv init -)
    eval "$(pyenv virtualenv-init -)"

Install 3.5.3 and set as global

    pyenv install 3.5.3
    pyenv global 3.5.3
