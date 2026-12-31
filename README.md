# VirusTotal-Downloads-Scanner

An n8n workflow that watches a downloads folder, hashes each file, checks the hash on VirusTotal, and posts a Slack alert when the file is flagged. Built as Project 2 for my cybersecurity course at Teks Academy, on Kali Linux with n8n in Docker.

## How it works

1. Schedule Trigger fires every 1 minute
2. Read/Write Files from Disk reads every file matching /downloads/*
3. Crypto hashes each file with SHA-256 into a field named hash
4. HTTP Request calls https://www.virustotal.com/api/v3/files/{{ $json.hash }} using the virusTotalApi credential
5. If checks whether last_analysis_stats.malicious is greater than 8
6. Slack posts to #all-soc-alert-bot when it is

The API key is held in an n8n credential, not in the node, so the exported workflow is safe to publish.

## Test result

EICAR test file, 62 detections on VirusTotal, above the threshold of 8, alert delivered to #all-soc-alert-bot.

## Limitations

- No deduplication: every run re-hashes and re-queries every file, so a flagged file alerts every minute until it is removed
- VirusTotal's public API allows 4 requests per minute and 500 per day, so a folder with several files exceeds it
- The If node fires only at 9 or more detections, and a report with no stats falls back to 4, which reads as clean
- The HTTP node continues on error, so a failed lookup also reads as clean
- Reports only: no quarantine, delete or block
- Watches one folder only

## Next

- Deduplication, so each file is looked up once
- Quarantine flagged files
- Treat "no information available" as its own outcome
- Review the threshold

## Setup

1. Start n8n with docker_n8n_data at /home/node/.n8n and /home/kali/Downloads at /downloads
2. Open http://localhost:5678
3. Import VirusTotal Downloads Scanner.json
4. Add the VirusTotal API key as a virusTotalApi credential, and the Slack OAuth2 credential
5. Activate, then drop the EICAR test file into /home/kali/Downloads
6. Take it back out afterwards

## Files

- VirusTotal Downloads Scanner.json
- Teks_Project2_VirusTotal_Downloads_Scanner_Documentation.pdf
- screenshots/
