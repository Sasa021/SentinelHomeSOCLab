# Home SOC lab: Microsoft Sentinel honeypot

> **Status: 80% complete, pending screenshots.**
> The build guide, queries, analytics rules, workbook and write up are done. I have not run the lab yet. Every result below is marked "Pending lab run" or is clearly written as what I expect to see. Screenshots are marked "Screenshot pending". I will add them after the lab run and redact them first.

This is my personal lab. A Windows virtual machine in my own Azure subscription is open to the internet on Remote Desktop (TCP 3389) for a short, timed window. The Azure Monitor Agent sends two Windows Security events to a Log Analytics workspace through a data collection rule. Microsoft Sentinel runs on that workspace. The detection work is four hunting queries, four scheduled analytics rules and an attack map workbook.

The repository holds the guide and all the files I need for the run. It does not hold a finished run yet. Query results, incidents, costs and screenshots come from my own tenant after I follow [docs/lab-guide.md](docs/lab-guide.md). I will not copy numbers from anywhere else.

This lab is the base for three other portfolio labs. They are listed in the [next labs](#next-labs) section.

## Cost and safety

I read this before I create anything.

* I use my own Azure account. I do not use an employer tenant, customer data or anyone else's identity data.
* A new Azure free account includes a credit for the first 30 days, 750 hours each month of `Standard_B1s`, `Standard_B2pts_v2` and `Standard_B2ats_v2` for 12 months, and two 64 GiB P6 disks for 12 months. I confirm the current list on the [Azure free account](https://azure.microsoft.com/pricing/purchase-options/azure-account/) page. The portal prices win over this README.
* Those free virtual machine sizes have 1 GiB of RAM. Windows Server often runs poorly on 1 GiB. Any other size is billed for every hour it runs. I read the hourly price before I pick one.
* Windows Server images are often 127 GiB. That disk is bigger than the included 64 GiB P6 disks, so it uses credit or creates a charge. A `smalldisk` image is the better choice when the portal offers one.
* New virtual machines get a Standard public IP. Basic public IP addresses are retired, so the old free dynamic address does not apply. A Standard public IP is billed until I delete it. Stopping the virtual machine does not stop that charge.
* Microsoft Sentinel waives the first 10 GB per day for 31 days on a new workspace, for up to 20 workspaces in a tenant. That does not cover the virtual machine, the disk or the public IP. If the portal does not show a trial, I stop and read the price before I enable Sentinel.
* I set a Log Analytics daily cap of 1 GB before I open RDP to the internet. A public RDP port attracts scans. "All events" or the Minimal set (which includes process creation) can ingest far more than two event IDs.
* I create a budget alert on the resource group. A budget email does not stop spend. Deleting the resource group stops the meters.
* I do not enable Defender for Servers, Sentinel data lake, UEBA or a commitment tier in this lab.
* I leave Network Level Authentication on. I use a long unique password kept in a password manager. I never commit it.
* I open TCP 3389 to the internet only for a window I set in advance. I start with 4 hours and do not pass 24 hours on the first run. Then I delete the allow rule.
* If a successful logon appears that I did not make, I close port 3389 and delete the resource group. The steps are in the lab guide.
* I delete `rg-home-soc-lab` when I finish, even if I plan to write the report later. I copy out the screenshots first. Delete removes the logs.

## What this shows

When the evidence and the report are filled in with my own results, this lab shows that I can:

* Build a small collection path: Windows Security log, Azure Monitor Agent, data collection rule, Log Analytics, Microsoft Sentinel.
* Keep the scope small on purpose (Event ID 4624 and Event ID 4625 only) so ingestion stays predictable.
* Hunt failed logons, group them by source IP, and relate a later success to earlier failures.
* Enrich a public IP with a location without buying a feed.
* Write scheduled analytics rules and map them to MITRE ATT&CK.
* Put the same events on a map workbook.
* Run a deliberately exposed host with a time limit, a daily cap, a budget alert and a full delete.

An empty query result is a valid outcome. I write "no rows" and I never borrow numbers from somewhere else.

## What is still pending

* The lab run itself, from [docs/lab-guide.md](docs/lab-guide.md).
* The 24 screenshots listed in [docs/screenshot-checklist.md](docs/screenshot-checklist.md). I save them under `evidence/` after I redact them.
* The real results in the Results table below.
* The report from [docs/report-template.md](docs/report-template.md).

I do not add image files until they are mine. I do not commit CSV exports, `.rdp` files or passwords.

## Skills and tools

Skills I practise here:

* Microsoft Sentinel workspace setup, data connectors, scheduled analytics rules, incidents and workbooks
* KQL against the `SecurityEvent` table
* Azure Monitor Agent and data collection rules, including an XPath filter
* Windows logon auditing, Event ID 4624 and 4625, and logon type 3 versus logon type 10
* Network security groups
* MITRE ATT&CK mapping for the detections I write
* Azure cost controls: budget alerts, a daily ingestion cap and resource group teardown
* Redaction before I publish evidence

Tools, all on free tiers or already included with the Azure account:

* Azure portal
* Microsoft Sentinel and Log Analytics
* Azure Monitor Agent
* Windows Server Event Viewer and `auditpol`
* KQL, including `geo_info_from_ip_address()` (GeoLite2 data ships with the function, so there is no separate subscription)

I do not need a paid threat intelligence feed. Defender for Servers is out of scope because Plan 2 is a paid product.

## MITRE ATT&CK

These are the techniques the detections are built to observe. They are not a list of confirmed findings. My report will say which ones my own events actually matched.

| ID | Name | Tactic in the rules | What the lab looks for |
| --- | --- | --- | --- |
| T1110 | Brute Force | Credential Access | Many failed logons |
| T1110.001 | Password Guessing | Credential Access | Many failures from one public IP |
| T1110.003 | Password Spraying | Credential Access | Many public IPs failing against one account name on this single VM. This is not a spray across an organisation. |
| T1078 | Valid Accounts | Initial Access, and also other tactics in ATT&CK | A logon succeeds |
| T1078.003 | Local Accounts | Initial Access | The account is a local Windows account |
| T1133 | External Remote Services | Initial Access, Persistence | RDP is reachable from the internet on purpose |
| T1021.001 | Remote Desktop Protocol | Lateral Movement | The successful logon is RDP (logon type 10). On this one VM that is the way in, not movement through a domain |

Technique references: [T1110](https://attack.mitre.org/techniques/T1110/), [T1078](https://attack.mitre.org/techniques/T1078/), [T1133](https://attack.mitre.org/techniques/T1133/), [T1021.001](https://attack.mitre.org/techniques/T1021/001/).

## Architecture

```mermaid
flowchart LR
  scanners[Internet RDP scans and self tests]
  pip[Standard public IP]
  nsg[Network security group TCP 3389]
  vm[Windows VM]
  ama[Azure Monitor Agent]
  dcr[Data collection rule Event ID 4624 and 4625]
  law[Log Analytics workspace SecurityEvent]
  sentinel[Microsoft Sentinel]
  kql[KQL hunting queries]
  rules[Scheduled analytics rules]
  book[Attack map workbook]
  incidents[Incidents]

  scanners --> pip --> nsg --> vm --> ama --> dcr --> law --> sentinel
  sentinel --> kql
  sentinel --> rules --> incidents
  sentinel --> book
```

The network security group starts with RDP open only to my current public IP. I widen it to the internet for the collection window, then I remove that rule. The data collection rule is custom, not "All events".

Screenshot pending: the saved attack map workbook, showing the time range and the map tile (evidence/21-workbook-map.png).

## Repository structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── analytics-rules/
│   ├── rdp-brute-force-single-source.yaml
│   ├── successful-rdp-after-failures.yaml
│   ├── external-rdp-logon.yaml
│   └── many-sources-one-account.yaml
├── docs/
│   ├── lab-guide.md
│   ├── screenshot-checklist.md
│   └── report-template.md
├── evidence/
│   └── README.md
├── kql/
│   ├── failed-logons-4625.kql
│   ├── brute-force-by-source-ip.kql
│   ├── successful-logon-after-failures.kql
│   └── geolocation-enrichment.kql
└── workbook/
    └── honeypot-attack-map.json
```

The YAML files are the rule definitions I recreate in the portal. They are not deployed automatically. The workbook JSON is a starting point I paste into a Sentinel workbook.

## How I run it

1. I read the cost and safety section above, then [docs/lab-guide.md](docs/lab-guide.md) from the start. I do not skip the account check.
2. I create the resource group, budget, Log Analytics workspace, daily cap and Sentinel before the virtual machine.
3. I build the virtual machine with inbound ports set to None. I allow RDP only from my IP. I turn on logon auditing. I generate one failed logon and one success myself.
4. I create the data collection rule with the custom XPath from the lab guide. I wait until `SecurityEvent` shows those two event IDs.
5. I run the queries in `kql/`. I create the four rules in `analytics-rules/` with the portal fields from the lab guide. I import `workbook/honeypot-attack-map.json`.
6. Only then I allow TCP 3389 from Any, for the window I already planned. I check ingestion after the first hour.
7. I remove the internet rule. I take the screenshots in [docs/screenshot-checklist.md](docs/screenshot-checklist.md). I redact them using [evidence/README.md](evidence/README.md).
8. I delete the resource group. I record the cost I actually see, including zero.
9. I write the report from [docs/report-template.md](docs/report-template.md) and copy the short version into the Results table below.

Active work is about 6 to 8 hours, plus the collection window and the write up. Each part has its own estimate in the lab guide.

## Results

Status: Pending lab run.

The "What I expect" column is my plan and my reasoning. It is not an observed result. I will fill the "My result" column only with numbers from my own workspace, my budget and Cost analysis. If something returns nothing, I write "no rows" or "no incident".

| Item | What I expect | My result |
| --- | --- | --- |
| Date I built the lab, and the region | A single day, South Africa North unless a size is missing there | Pending lab run |
| Time I opened TCP 3389 to the internet, and the time I closed it (SAST and UTC) | A window of 4 hours on the first run | Pending lab run |
| Daily cap, and whether collection stopped because of it | Cap is 1 GB. Two event IDs should stay well under it, so I do not expect the cap to be hit | Pending lab run |
| Failed logon query: row count, or no rows | Rows from public IPs within the first hour, mostly logon type 3 because NLA is on | Pending lab run |
| Brute force query: threshold I used, and row count or no rows | Starter threshold is 20 failures per IP. I expect a few IPs to pass it if the window is long enough, and I may need to change it | Pending lab run |
| Success after failures: self test, unknown success, or no rows | Only my own self test, or no rows | Pending lab run |
| Geolocation approach I used, and whether locations came back | Approach A. Most public IPs get a country. A few come back empty | Pending lab run |
| Analytics rules that created incidents, or none | The one failed logons per IP rule is the most likely to fire. The success rules should only fire for my own logon | Pending lab run |
| Cost analysis figure for `rg-home-soc-lab` after delete | Zero or very small if the free credit applies. I record exactly what Azure shows | Pending lab run |

Screenshot pending: Cost analysis scoped to `rg-home-soc-lab` after the run (evidence/23-cost-analysis.png).

Screenshot pending: the analytics rules list with all four rules enabled (evidence/18-analytics-rules-list.png).

Screenshot pending: the failed logons query with its result or its empty grid (evidence/14-failed-logons-query.png).

## Lessons learned

### From planning and building the guide

These come from how I designed the lab. They are not results from a run.

* **Keep the collection small.** A custom XPath for Event ID 4624 and 4625 keeps ingestion low and the numbers easy to read. "All events" would not.
* **Set the cap first.** A daily cap and a budget alert must exist before the port is opened. A budget alert only sends an email, so the delete at the end is what really stops the cost.
* **Logon types matter.** With Network Level Authentication on, a failed RDP attempt should show as logon type 3 and a good RDP session as logon type 10. The queries filter on both.
* **My own logons make noise.** My self test and my management IP will match some rules. I plan to label them as self tests in the report.
* **Do not fix an empty result with fake data.** An empty grid is a real answer.

### What I expect to learn from the run

Pending lab run. After teardown I will write these in my own words:

* What logon type the failed RDP attempts used, and whether that matched the NLA note.
* What I changed in a threshold or a query, and why.
* What I would collect next time, and what I would leave out because of cost.
* What the later labs should reuse from this one.

## Next labs

These three labs build on this one. All of them exist as repositories:

* **KQL Detection Library.** More hunting queries, kept in a form I can reuse, starting from the four files in `kql/`. See [KQLDetectionLibrary](https://github.com/Sasa021/KQLDetectionLibrary).
* **Entra ID Identity Attack Detection.** The same Sentinel pattern, aimed at sign in logs instead of a Windows honeypot. See [EntraIDIdentityAttackDetection](https://github.com/Sasa021/EntraIDIdentityAttackDetection).
* **Sentinel Automated Incident Response.** Automation on incidents from the scheduled rules in `analytics-rules/`. See [SentinelAutomatedIncidentResponse](https://github.com/Sasa021/SentinelAutomatedIncidentResponse).

## About me

Mosa Mofokeng, Cyber Security Analyst in Cape Town. I hold the ISC2 Certified in Cybersecurity (CC) certification and a NEMISA Certificate of Completion for the Microsoft SC-200 Security Operations Analyst Associate course, and I am constantly in pursuit of skills, knowledge, and opportunities.

* LinkedIn: [linkedin.com/in/mosa-m-159919264](https://www.linkedin.com/in/mosa-m-159919264)
* GitHub: [github.com/Sasa021](https://github.com/Sasa021)

## References

* [Azure free account](https://azure.microsoft.com/pricing/purchase-options/azure-account/)
* [Microsoft Sentinel billing](https://learn.microsoft.com/azure/sentinel/billing)
* [Windows security event sets](https://learn.microsoft.com/azure/sentinel/windows-security-event-id-reference)
* [Windows Security Events via AMA](https://learn.microsoft.com/azure/sentinel/connect-services-windows-based)
* [geo_info_from_ip_address()](https://learn.microsoft.com/kusto/query/geo-info-from-ip-address-function)
* [Scheduled analytics rules](https://learn.microsoft.com/azure/sentinel/scheduled-rules-overview)
