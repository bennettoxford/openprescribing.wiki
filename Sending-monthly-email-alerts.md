This process is janky in various ways and we would ideally like to [automate it](https://github.com/ebmdatalab/sysadmin/issues/174) but for now this are the steps we go through.

```bash
ssh largeweb2.ebmdatalab.net

# Create a new screen session named like "evansd-20240802-alerts"
screen -S $(whoami)-$(date +%Y%m%d)-alerts

# Other instructions may tell you to use the "hello" user. That will probably work OK, but it makes
# more sense to run as the bot which does other similar tasks.
sudo su ebmbot

cd /webapps/openprescribing/openprescribing/
source ../.venv/bin/activate

./manage.py send_monthly_alerts
```

Important notes:
 * The process can take many hours (more than 24) to run because of the number of relatively slow chart images it generates.
 * You will see a number of errors appearing in the console. These are of two sorts:
    - Transient errors due to timeouts when generating chart images.
    - Permanent errors due to charts which reference things (drugs, practices) which no longer exist. (In an ideal world we'd identify and remove the permanent failures, but the references here are buried in an encoded URL and so doing so is slightly more work than I've ever had time for.)
 * Instead of dealing with these transient and permanent errors properly we take a simpler approach: after the command has finished we run it again. If the number of errors doesn't go down then we assume they're all permanent errors and call it a day.
 * This is safe to do because the command will **never send the same email twice**.
 * However, try to avoid killing the command mid-way through because it may [fail to send](https://github.com/ebmdatalab/openprescribing/issues/4804) some emails at all.
 * Once you're done, exit the `screen` session (which requires pressing Ctrl-D twice: once to exit the `su` shell and then again to exit `screen`).

