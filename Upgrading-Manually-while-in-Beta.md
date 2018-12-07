# Upgrading from the Console

Console access is needed to upgrade at this time.

1. Log in to the `Pocket PiAP` Command Line Console (`ssh`, physical login, etc.)

2. Upgrade in a single line:

_(Copy-paste this into your favorite terminal app.)_
```bash
#sudo echo "user can sudo test" 
curl -fsSL --tlsv1.2 --url https://raw.githubusercontent.com/reactive-firewall/Pocket-PiAP/stable/upgrade.sh 2>/dev/null 3>/dev/null | sudo bash -s
```
If you have not done so already you will need to enter your password for sudo when prompted.

3. Wait for the script to complete

## Now Wait 🕛
The script will output a clear **status** message when it is complete.

Wait for the following line in the log:
```plain
[DONE] SCRIPT IS NOW DONE.
```

(the script may pause without out put a few times while doing cpu intensive tasks, please be patient)

# Submitting logs for debugging
During the Beta sometimes the upgrade will fail. If this happens [please report the issue](https://github.com/reactive-firewall/Pocket-PiAP/issues/new) to help with testing. If you don't wish to post the logs you can send the logs to reactive-firewall+bug@gmail.com to aid in bug fixes.