# Real Tor network

## pastly

- 1 helper relay
- 1 sbws server
- 1 sbws client

## juga

vps A, Debian stretch:
- sbws scanner: from master, using python 3.5.3 and pastly's Web server A

# Test Tor network

## pastly

- 1 helper relay
- 1 sbws server
- 1 sbws client

## juga

vps A, chroot with Debian jessie:
- sbws scanner: from master, using python 3.4.2 and pastly's Web server A.

vps A, Debian stretch:
- sbws scanner: from master, using python 3.5.3 and pastly's Web server A.
- DirAuth using results from sbws scanner
- Torflow: currently stop due to RAM limitations

vps A, chroot with Debian sid:
- sbws scanner: from master, using python 3.6.5 and pastly's Web server A.