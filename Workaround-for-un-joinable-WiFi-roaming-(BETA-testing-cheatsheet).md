# This is an advanced workaround requested by a beta tester (NON-STANDARD DOCUMENTATION - USE AT OWN RISK)

# USE AT OWN RISK, THIS IS WRITTEN FOR ADVANCED TESTERS (Readers beware)

# This is probably NOT what you are looking for. Read through the steps before starting. (and backups wouldn't hurt)
## This has only been tested in a controlled WiFi environment and may contain errors and mistakes

While usually the issue is solve by a few re-ties and being patient (it can take up to 5 minutes to join a new wifi)

In Testing upstream wifi during the private beta of `Pocket PiAP` you may run into WiFi that can't be just joined.
The following is a workaround for that.

## Option 1:
In most cases the wifi is just not broadcasting it's SSID and you need to join by mac address.

In the Web UI navigate to the Wan Setup page.

At the bottom you will see a form for joining wifi.

In the Wifi Name Field enter the MAC address of the base station. (If you don't know it move to option 2)

## Option 2:
### WARNING THIS OPTION IS NOT SUPPORTED
(Directions may mention unsupported third party software. Disclaimer: this is unofficial workaround)
See Option 1

If Option 1 has failed you will need to `ssh` into `Pocket-PiAP` and manually set up a network configuration.
```bash
# force an active wifi scan (this can take minutes or just seconds)
sudo iwlist wlan0 scan ; wait ;

# check the results
sudo USE_HTML=0 /srv/PiAP/bin/scan_the_air.bash
```
if the WiFi you want to join shows up in the list you're in good shape and can join like so:
```bash
sudo /srv/PiAP/bin/do_updateWiFi.bash "WIFI mac" "wifi password"
```
caveat: (check file permissions in future)
if it does not show the wifi you want you will need to go to option 3 and join blind (A SECURITY RISK to great for `Pocket-PiAP` to support)

# OPTION 3
This is a last resort, it will not use any Pocket PiAP logic to connect, and this may just fail:

1. copy your LGV (last good version) of wpa_supplicant.conf

```bash
sudo cp -vfpub /etc/wpa_supplicant/wpa_supplicant.conf /etc/wpa_supplicant/wpa_supplicant.conf.new
```

2. use `wpa_passphrase` to generate a blind config and add the output of `wpa_passphrase` to the file: `wpa_supplicant.conf.new`


```bash
# $ wpa_passphrase badwifiexample testtest
# network={
#	ssid="badwifiexample"
#	#psk="testtest"
#	psk=5dac662855242a2fa8cc7f751d1f69470928e72ab8b41581904dc79026c36524
#}
```

3. test it

note this may disconnect you for a few minutes (or fail and not come back up)
```bash
/usr/sbin/service wirelessWiFi restart
```
Caveat: This may need to be run twice to commit changes

4. If it works you can save the settings with
```bash
/usr/sbin/service wirelessWiFi backup
```

---
Testing if it worked:
- try a system restart
- wait 15 minutes and check if it reset to the previous settings or kept the new configuration?
- any unexpected results? report these please.
---
OPTIONAL: Please consider submitting console logs if this was helpful so I can possibly support new configurations of wifi in the future (note console contains sensitive info like passwords in this case, so it is best if you redact those first)
