# Task 2: Threat Hunt in DNS Logs

## Overview

This task focuses on analysing DNS logs to identify unusual network activity that could indicate a cybersecurity threat

The investigation is based on a fictional transport company, Ghatpath Coach Lines Pvt Ltd. The company wants to understand whether any devices on its network are communicating with suspicious domains

The main objective is to review DNS activity, identify unusual patterns and document one security finding

## What Is Expected of Me?

I am expected to:

1. Understand what DNS is and how DNS logs work
2. Review the supplied DNS logs using the provided `first_look.py` script
3. Identify the top 20 most queried domains.
4. Identify the top 10 devices generating DNS queries.
5. Compare the domains against the company's `known_services.csv` file
6. Remove recognised services from the investigation
7. Investigate the remaining domains for unusual DNS behaviour
8. Identify one suspicious device and domain
9. Write a finding of 6–8 sentences explaining the device, domain, time of activity, why it is suspicious and what I would do next

## What I Need to Do

### Step 1: Understand DNS

- Learn what DNS means
- Understand how computers use DNS to access websites and services
- Read the first page of `HUNT-BRIEF.md`

### Step 2: Review the DNS Logs

- Run `starter/first_look.py`
- Review the two supplied DNS log files
- Understand what information is contained in one DNS log entry

### Step 3: Identify the Most Active Domains and Devices

- Find the top 20 queried domains
- Find the top 10 devices by DNS query volume
- Record the results for documentation

### Step 4: Remove Known Services

- Open `network/known_services.csv`.
- Compare the known services with the top 20 domains
- Remove recognised company services
- Record the domains that remain for investigation

### Step 5: Investigate Unusual Activity

Look for suspicious DNS behaviour, such as:

- Repeated requests to an unfamiliar domain
- Requests happening at regular time intervals
- Very long DNS query names
- Unusual TXT record activity
- Possible signs of DNS tunnelling

Use `network/assets.csv` and `network/dhcp_leases.csv` to identify the device responsible for suspicious activity

### Step 6: Write the Security Finding

Write one finding containing 6–8 sentences

The finding must explain:

- Which device was involved
- Which domain was contacted
- When the activity happened
- Why the activity is unusual
- What further investigation or action you recommend
