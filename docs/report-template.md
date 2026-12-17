# Lab report: Home SOC in Microsoft Sentinel

Status: Pending lab run. Every cell below says "Pending lab run" until I have run the lab. I replace each one with my own result, and I delete this paragraph when I start. I do not paste example counts, sample log lines, or someone else's screenshots.

If a query returned no rows, write "No rows". If a rule created no incident, write "No incident". Those are complete answers.

Copy the short version of my numbers into the Results table in [README.md](../README.md) so the README and this report match.

## 1. Cover

| Field | My answer |
| --- | --- |
| Name | Mosa Mofokeng |
| Report date | Pending lab run. |
| Lab dates | Pending lab run. |
| Subscription offer | Pending lab run. I write free account or pay as you go, and the credit left when I started if the page showed it. |
| Region | Pending lab run. |
| Time zone used in this write up | South Africa Standard Time (UTC+2) for my narrative. Say when a timestamp is still UTC. |

## 2. Summary

Pending lab run. I write this after the rest of the report is done. Four to eight sentences.

* What I built.
* How long TCP 3389 was open to the internet.
* Whether failed logons arrived, in one sentence, with my count or "no rows".
* Whether any analytics rule created an incident.
* What Cost analysis showed after I deleted the resource group.
* One thing I would change.

## 3. Scope and rules

This lab used my own Azure subscription and a virtual machine I created for this purpose. I did not connect it to an employer network, a domain, or another person's data.

| Rule | What I did |
| --- | --- |
| Password storage | Pending lab run. I name the password manager and never write the password. |
| Network Level Authentication | Left on, or explain why I changed it. |
| Inbound ports besides TCP 3389 | Should be none. Pending lab run. I write what the NSG showed. |
| Exposure window | Open time, close time, both in SAST. |
| Data collected | Event ID 4624 and 4625 only, unless I widened the XPath. If I widened it, say why. |

## 4. Environment

| Setting | Value I used |
| --- | --- |
| Resource group | Pending lab run |
| Log Analytics workspace | Pending lab run |
| Retention and daily cap | Pending lab run |
| Sentinel trial shown, yes or no | Pending lab run |
| Virtual machine name and size | Pending lab run |
| Image | Pending lab run |
| OS disk size and disk type | Pending lab run |
| Public IP SKU | Pending lab run |
| NSG name | Pending lab run |
| Data collection rule name | Pending lab run |
| Local admin account name | labadmin, or the name I used. Not the password. |
| Decoy local account | None, or the name. Not the password. |

## 5. Changes from the lab guide

Portal labels move. Record anything I did differently, including a size change because 1 GiB of RAM was not usable.

| Guide step | What I did instead | Why |
| --- | --- | --- |
| Pending lab run. If nothing changed, write "No changes" | Pending lab run | Pending lab run |

## 6. Collection

Describe the path in my own words: Windows Security log, Azure Monitor Agent, data collection rule, `SecurityEvent`, Sentinel.

| Check | Result |
| --- | --- |
| `auditpol` Logon setting | Pending lab run |
| Self test Event ID 4625 seen on the VM | Pending lab run. Yes or no, and the logon type |
| Self test Event ID 4624 seen on the VM | Pending lab run. Yes or no, and the logon type |
| Minutes from the self test until `SecurityEvent` showed the events | Pending lab run |
| Count of 4625 events in the workspace for the whole lab | Pending lab run |
| Count of 4624 events in the workspace for the whole lab | Pending lab run |
| Of the 4624 events, how many were my self test | Pending lab run |

Failed RDP with Network Level Authentication left on is usually logon type 3. A successful RDP session is logon type 10. Say whether my events matched that.

## 7. Hunting queries

Run the files in `kql/`. Put my numbers here.

| Query file | Time range I used | Threshold, if any | Rows returned | Note |
| --- | --- | --- | --- | --- |
| `failed-logons-4625.kql` | Pending lab run | Pending lab run | Pending lab run | Pending lab run |
| `brute-force-by-source-ip.kql` | Pending lab run | Pending lab run | Pending lab run | Pending lab run |
| `successful-logon-after-failures.kql` | Pending lab run | Pending lab run | Pending lab run | Pending lab run. I mark self tests |
| `geolocation-enrichment.kql` | Pending lab run | Approach A, B, or C | Pending lab run | If I saw countries, name the count of distinct countries only. Do not paste the IP list. |

What a row meant, in my own words: Pending lab run.

What I would tune next time: Pending lab run.

## 8. Analytics rules and incidents

| Rule name | Severity | Schedule | ATT&CK techniques | Incidents created |
| --- | --- | --- | --- | --- |
| Lab many failed RDP logons from one public IP | Medium | Every 1 hour, last 1 hour | T1110, T1110.001 | Pending lab run |
| Lab successful RDP logon after failed logons | High | Every 15 minutes, last 2 hours | T1078, T1078.003, T1110 | Pending lab run |
| Lab successful RDP logon from a public IP | High | Every 15 minutes, last 15 minutes | T1133, T1078, T1021.001 | Pending lab run |
| Lab failed logons for one account from many public IPs | Medium | Every 1 hour, last 1 hour | T1110, T1110.003 | Pending lab run |

If I changed a threshold, record the old value and the new value.

For each incident, or for "No incident":

| Incident title | Time (UTC) | Self test, internet noise, or unknown success | What I did |
| --- | --- | --- | --- |
| Pending lab run | Pending lab run | Pending lab run | Pending lab run |

Unknown success means a 4624 I did not cause. The lab guide says to close port 3389 and delete the resource group. Write the time I did that.

## 9. Workbook

| Question | Answer |
| --- | --- |
| Workbook name and resource group | Pending lab run |
| Did the map show points, or the empty message? | Pending lab run |
| Did the top sources table agree with the hunting query? | Pending lab run |
| What is a limit of the geolocation function I noticed? | Pending lab run |

## 10. Exposure window and teardown

| Item | My record |
| --- | --- |
| Planned window length | Pending lab run |
| Actual open time (SAST) | Pending lab run |
| Actual close time (SAST) | Pending lab run |
| Ingestion used while the port was open | Pending lab run. I read this on Usage and estimated costs and write the number the page showed. |
| Daily cap hit, yes or no | Pending lab run |
| Time the resource group delete finished | Pending lab run |
| Resources left with these names after delete | Should be none. Pending lab run. I write what I searched. |

## 11. Cost

A budget alert does not stop charges. Record what Azure actually showed.

| Item | Amount and currency |
| --- | --- |
| Budget I set | Pending lab run |
| Review + create estimate, before I built the VM | Pending lab run |
| Cost analysis for the resource group, on the delete day | Pending lab run |
| Cost analysis the next day, if I checked | Pending lab run |
| Any charge I did not expect | Pending lab run |

## 12. Lessons learned

Pending lab run. I write at least five sentences.

* What worked in the collection path.
* What failed or arrived late.
* How logon type 3 and logon type 10 changed the queries.
* What I would do differently to keep the cost down.
* What this lab hands to the KQL Detection Library, the Entra ID Identity Attack Detection lab, and the Sentinel Automated Incident Response lab.

## 13. Evidence index

| File | One sentence on what it shows | Taken, or not taken and why |
| --- | --- | --- |
| `evidence/01-account-offer.png` | Pending lab run | Screenshot pending |
| `evidence/02-resource-group.png` | Pending lab run | Screenshot pending |
| `evidence/03-budget.png` | Pending lab run | Screenshot pending |
| `evidence/04-workspace-retention-cap.png` | Pending lab run | Screenshot pending |
| `evidence/05-sentinel-enabled.png` | Pending lab run | Screenshot pending |
| `evidence/06-vm-cost-estimate.png` | Pending lab run | Screenshot pending |
| `evidence/07-vm-overview.png` | Pending lab run | Screenshot pending |
| `evidence/08-nsg-my-ip.png` | Pending lab run | Screenshot pending |
| `evidence/09-auditpol-logon.png` | Pending lab run | Screenshot pending |
| `evidence/10-self-test-4625.png` | Pending lab run | Screenshot pending |
| `evidence/11-dcr-xpath.png` | Pending lab run | Screenshot pending |
| `evidence/12-ama-extension.png` | Pending lab run | Screenshot pending |
| `evidence/13-securityevent-arrived.png` | Pending lab run | Screenshot pending |
| `evidence/14-failed-logons-query.png` | Pending lab run | Screenshot pending |
| `evidence/15-brute-force-query.png` | Pending lab run | Screenshot pending |
| `evidence/16-success-after-failures.png` | Pending lab run | Screenshot pending |
| `evidence/17-geo-enrichment.png` | Pending lab run | Screenshot pending |
| `evidence/18-analytics-rules-list.png` | Pending lab run | Screenshot pending |
| `evidence/19-rule-attack-mapping.png` | Pending lab run | Screenshot pending |
| `evidence/20-incident.png` | Pending lab run | Optional. Screenshot pending |
| `evidence/21-workbook-map.png` | Pending lab run | Screenshot pending |
| `evidence/22-nsg-exposure.png` | Pending lab run | Screenshot pending |
| `evidence/23-cost-analysis.png` | Pending lab run | Screenshot pending |
| `evidence/24-resource-group-deleted.png` | Pending lab run | Screenshot pending |

## 14. Redaction check

Tick these myself before I commit. Replace the brackets with yes or no.

* [ ] I blurred IP addresses, subscription IDs, tenant IDs, and email addresses in every screenshot I added.
* [ ] I did not commit a password, an `.rdp` file, a CSV export, or a raw event log.
* [ ] Every count in this report came from my workspace or from Cost analysis.
* [ ] I deleted `rg-home-soc-lab`, or I have written why it is still up and when I will delete it.
