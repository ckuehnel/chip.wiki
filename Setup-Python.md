# Setup Python

If you want to use Python as programming language for your application you have to install some packages.
This is an example working for my needs.

`$ sudo apt-get install python` \
`$ python –version`\
`Python 2.7.9`\
`$ sudo apt-get install python-pip python-psutil  python-smbus`

To use serial interface PySerial must be installed

`$ pip install pyserial`



axp209 is a pure python library for getting information from AXP209 Power Management Unit used on C.H.I.P ([https://pypi.python.org/pypi/axp209/0.0.2](https://pypi.python.org/pypi/axp209/0.0.2))
I use it to get values for PMU temperature (see _chiplog.py_) and battery status when using LiPo battery as buffer (see _BatStatus.py_).

`$ sudo pip install smbus2`\
`$ sudo pip install axp209`

For visualization of sampled data I use Thingspeak often.

`$ sudo pip install thingspeak`
