HA will run in a python virtual environment, on vanilla rPi Jessie. 

> `$ sudo apt-get update`
> `$ sudo apt-get upgrade -y`
`# $ sudo apt-get install python3 python3-pip`
(https://gist.github.com/jaydenkieran/75b2bbc32b5b70c4fdfb161ecdb6daa2)
Debian Jessie does not come with the correct Python version out of the box, and instead comes with Python 2. To be able to install Python 3(.5), we have a few options. We could build and install from source, but as per Debian's website, we shouldn't do this. Instead, we will use pyenv, a tool that allows users to switch Python versions easily without breaking their system.

Installing pyenv
To install pyenv, we will use the official installer.

> `$ curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash`

Setting the system-wide Python version
Now we've installed the correct version, setting the version of Python we wish to use system-wide is as simple as running this command:


* Now add pyenv to path
> `nano ~/.bash_profile`
> `export PATH="/home/homeassistant/.pyenv/bin:$PATH"`
> `eval "$(pyenv init -)`
> `eval "$(pyenv virtualenv-init -)"`
> `$ pyenv global 3.5.2`
> `$ pyenv install 3.5.2`

`$ sudo useradd -rm homeassistant`
`$ cd /srv`
`$ sudo mkdir homeassistant`
`$ sudo chown homeassistant:homeassistant homeassistant`

`$ sudo su -s /bin/bash homeassistant`
`$ cd /srv/homeassistant`
`$ python3 -m venv --without-pip .`
`$ source bin/activate`
`$ curl https://bootstrap.pypa.io/get-pip.py | python`
`$ deactivate`
`$ source venvdir/bin/activate`
`$ python3 -m pip install --upgrade homeassistant`
`# Fails, as HA nor requires python >=3.5.3`

`$ python3 -m pip install wheel`
`$ pip3 install homeassistant`