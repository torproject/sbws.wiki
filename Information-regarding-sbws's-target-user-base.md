# Distros

- 1 would use this as an opportunity to upgrade to Debian Stretch
- 1 tracks Debian stable (currently Stretch)
- 1 is Ubuntu 16.04
- 1 is RHEL 6.9 (most likely using EPEL repos)

Plus devs and devs acting as testers on things that aren't Windows.

# PyPI

Is a nonstarter for one Debian Stretch user and the RHEL user.

# Library support

## [Requests](http://docs.python-requests.org/en/master/)

- Debian Jessie has [Requests 2.4.3](https://packages.debian.org/jessie/python3-requests)
- Debian Streth has [2.12.4](https://packages.debian.org/stretch/python3-requests)
- Ubuntu Xenial (16.04 LTS) has [2.9.1](https://packages.ubuntu.com/xenial/python3-requests)
- Ubuntu Trusty (14.04 LTS) has [2.2.1](https://packages.ubuntu.com/trusty/python3-requests)
- EPEL for RH 6 seems to have [2.12](http://mirror.utexas.edu/epel/6Server/SRPMS/Packages/p/) (scroll all the way down)

.

- SOCKS5 support in Requests was [added in 2.10](http://docs.python-requests.org/en/master/user/advanced/#socks)
- Tor supports HTTPTunnelPort[ as of 0.3.2.1-alpha](https://blog.torproject.org/tor-0321-alpha-released-support-next-gen-onion-services-and-kist-scheduler), and it can be used to tunnel HTTPS (might have been common knowledge to everyone else)


## Stem

- EPEL for RH 6 seems to have [1.2.2](http://mirror.utexas.edu/epel/6Server/SRPMS/Packages/p/) (look for `python-stem`)

## PySocks

## Filelock

(Do we even need this?)