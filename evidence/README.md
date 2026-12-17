# Evidence

This folder is where I put screenshots and notes from my own lab run. Nothing in this folder is a result yet.

Screenshot pending: every file listed in [docs/screenshot-checklist.md](../docs/screenshot-checklist.md). I add the image files only after I take them. I do not draw, download or generate pictures to fill a gap. If a step produced nothing, I skip that file and say so in the report.

## Redact before I commit

Screenshots and notes from Azure and Windows often show data that should not be public. I check every file before `git add`.

I blur or crop these if they appear:

* Public and private IP addresses
* Subscription IDs and tenant IDs
* Resource IDs, because they contain the subscription ID
* Email addresses
* Real names other than the name I want on the portfolio
* Usernames that I also use outside this lab
* Passwords, keys, tokens, connection strings and storage account keys
* My home or workplace name if a device name shows it

A written note next to a screenshot says "Source IP 1" or "lab account", not the real value.

I do not put secrets in file names. I do not commit `.rdp` files, CSV exports or copies of the Security event log. Raw exports are ignored by `.gitignore` on purpose.

This lab uses my own Azure account only. I do not put employer data, customer data or another person's personal data in this folder.
