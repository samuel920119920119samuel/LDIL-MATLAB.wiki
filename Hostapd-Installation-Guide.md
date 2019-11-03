## Hostap
### Install

```
# Install hostapd
$ sudo apt-get install hostapd

# Use example config
$ zcat /usr/share/doc/hostapd/examples/hostapd.conf.gz | sudo tee -a /etc/hostapd/hostapd.conf

# Set config in /etc/default/hostapd
# DAEMON_CONF="/etc/hostapd/hostapd.conf"
$ sudo vim /etc/default/hostapd

# Start hostapd with configuration
sudo hostapd /etc/hostapd/hostapd.conf
```

### hostapd.conf
```
interface=wlan0
ssid=csitool-test
channel=1
hw_mode=g
ieee80211n=1          # 802.11n support
```
[Hostapd config resource](https://wiki.gentoo.org/wiki/Hostapd)

### Note
Remember to load driver after reboot.
```
$ sudo modprobe iwlwifi connector_log=0x1
```

### Common Error
Problem:
```
rfkill: WLAN soft blocked
Could not set interface wlan0 flags (UP): Operation not possible due to RF-kill
```
Soluton：
```
$ rfkill unblock all
```

Problem:
```
nl80211: Could not configure driver mode
nl80211 driver initialization failed.
hostapd_free_hapd_data: Interface wlan0 wasn't started
```
Solution：
```
# Maybe forget to close hostapd process
$ killall hostapd

# Need to disable GUI Wifi
$ sudo nmcli nm wifi off

# Restart
$ sudo service isc-dhcp-server restart
$ sudo service hostapd restart
```
**Or**

Excluding wlan0 from networkmanager fixed the issue:-

* /etc/NetworkManager/NetworkManager.conf
```
[keyfile]
unmanaged-devices=mac:[mac address of interface to exclude]
```
and restart network-manager and hostapd