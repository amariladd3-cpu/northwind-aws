Root Account: MFA on, not used day to day. Why: Root can do anything, including close the account


IAM Admin user fro daily work. Why: least priviledge, and actions are traceable to a named user


Budget Alert at $50/month. Why: Cost control; some services bill hourly even when idle


SSH limited to my IP/32 plus key-based login, so the server isn't open to the internet

Symptom: the site went down after a config change.
Checked: systemctl status nginx showed failed; sudo nginx -t pointed to a bad line at line 93.
Cause: an invalid line in the site config.
Fix: removed the line, nginx -t passed, restarted.
Prevention: always run nginx -t before restarting or reloading.
