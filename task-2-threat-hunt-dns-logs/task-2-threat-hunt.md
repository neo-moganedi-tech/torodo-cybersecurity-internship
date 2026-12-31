# Task 2: Threat Hunt in DNS Logs

## Step 1: Understanding DNS

DNS stands for Domain Name System. It helps computers translate website and domain names into IP addresses

When a computer wants to access a website or online service, it sends a DNS query to find the address associated with that domain

DNS logs record these requests and can help security analysts identify unusual network activity

## Step 2: Initial DNS Log Review

I used the supplied `starter/first_look.py` script to perform an initial review of the two DNS log files

The script provided an overview of the available records, the time range, damaged lines, frequently queried domains and devices

### Initial results

| Log file | Records | Damaged lines |
|---|---:|---:|
| dns-hq.jsonl.gz | 82,834 | 3 |
| dns-depots.log.gz | 37,828 | 2 |
| **Total** | **120,662** | **5** |

The logs covered the period from 16 November 2026 to 22 November 2026

### Understanding one DNS log entry

One DNS log entry represents a DNS request made by a device

The information recorded can include the event timestamp, requesting device IP address, requested domain, DNS query type and response status

For example, an A query requests an IPv4 address, while a TXT query requests text information associated with a domain

The initial review helped me understand the structure and volume of the DNS data before investigating suspicious activity

## Step 3: Top 20 Domains and Top 10 Devices

I reviewed the DNS records to identify the domains that received the most queries and the devices that generated the most DNS requests

### Top 20 queried domains

| Domain | Queries |
|---|---:|
| ghatpath.example | 24,670 |
| gcl.internal | 22,003 |
| fastcdn.example | 17,483 |
| avshield.example | 10,333 |
| officecloud.example | 8,646 |
| jobsbatmya360.example | 4,232 |
| typeface.example | 3,706 |
| gaonportal.example | 2,000 |
| osvendor.example | 1,564 |
| cdn-mirror-sync.example | 1,564 |
| browsercorp.example | 1,549 |
| camvault.example | 1,456 |
| hoteltools.example | 1,352 |
| osupdates.example | 1,115 |
| cloudsync-backup.example | 1,063 |
| lodgestore.example | 991 |
| rasoi-club.example | 782 |
| sahyapay.example | 744 |
| yogakatta.example | 661 |
| paysetu.example | 600 |

### Top 10 devices by query volume

| Device IP address | Queries |
|---|---:|
| 10.10.2.40 | 2,121 |
| 10.10.5.11 | 2,118 |
| 10.10.5.12 | 2,108 |
| 10.10.2.49 | 2,060 |
| 10.10.2.46 | 2,035 |
| 10.10.2.42 | 2,021 |
| 10.10.2.37 | 1,995 |
| 10.10.2.31 | 1,994 |
| 10.10.2.39 | 1,991 |
| 10.10.2.47 | 1,990 |

This step helped me understand which domains and devices generated the highest DNS activity during the investigation period

## Step 4: Removing Known Services

I compared the top queried domains against the supplied `network/known_services.csv` file

The purpose was to remove recognised company services before investigating unfamiliar domains

### Recognised domains removed

- ghatpath.example
- gcl.internal
- officecloud.example
- avshield.example
- osvendor.example
- osupdates.example
- fastcdn.example
- typeface.example
- browsercorp.example
- camvault.example
- paysetu.example

### Remaining domains for investigation

- jobsbatmya360.example
- gaonportal.example
- cdn-mirror-sync.example
- hoteltools.example
- cloudsync-backup.example
- lodgestore.example
- rasoi-club.example
- sahyapay.example
- yogakatta.example

These domains were not automatically treated as malicious. I reviewed their DNS behaviour to identify activity that required further investigation

## Step 5: Investigating Unusual DNS Behaviour

I reviewed the remaining domains for unusual patterns, including repeated queries, TXT record activity, long DNS query names and unusual query intervals

The domain that stood out was:

**cloudsync-backup.example**

### Observed behaviour

| Observation | Result |
|---|---:|
| Total queries | 1,063 |
| TXT queries | 1,062 |
| Unique query names | 1,041 |
| Query names longer than 60 characters | 1,061 |
| NXDOMAIN responses | 0 |
| Median query interval | 4.73 seconds |
| Average response size | 206.82 bytes |

The activity came from IP address `10.10.5.21`

Using the supplied asset information, I identified the device as `HQ-SRV-RPT01`, a reporting server at the Kolhapur Head Office

The activity occurred on 21 November 2026 between 01:11:41 and 02:35:17 IST

The domain was not listed in the company's known services file

The high number of TXT queries, long query names and repeated requests made this activity suspicious and consistent with possible DNS tunnelling

## Step 6: Security Finding and Next Actions

### Finding: Possible DNS Tunnelling

During the DNS threat hunt, I identified unusual DNS activity from `HQ-SRV-RPT01`, a reporting server at the Kolhapur Head Office. The device generated 1,063 queries to `cloudsync-backup.example` between 21 November 2026 at 01:11:41 and 02:35:17 IST. Out of these queries, 1,062 used TXT records, and 1,041 different query names were observed. A total of 1,061 query names were longer than 60 characters. The median time between queries was 4.73 seconds. The domain was also not found in the company's known services list. These patterns are consistent with possible DNS tunnelling, but they do not prove that data was successfully exfiltrated. I would next investigate the reporting server by checking its running processes, scheduled tasks, installed applications and endpoint security logs, and confirm with the server administrator whether the activity was authorised

### Device information

| Field | Details |
|---|---|
| Device | HQ-SRV-RPT01 |
| IP address | 10.10.5.21 |
| MAC address | 02:47:43:10:a4:e8 |
| Location | Head Office, Kolhapur |
| Device purpose | Reporting server |
| Suspicious domain | cloudsync-backup.example |
| Finding status | Needs follow-up investigation |
