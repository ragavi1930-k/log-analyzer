# 🚨 SOC Log Analyzer

A simple Flask-based dashboard that parses server log files, detects failed login attempts, and flags suspicious IPs by severity.

## Features
- Parses raw log files for `FAILED` login entries
- Counts failed attempts per IP address
- Flags severity: 🔴 High (3+ attempts), 🟡 Medium (2), 🟢 Low (1)
- Clean one-page dashboard with summary cards + table
- Shows last-checked timestamp

## Tech Stack
- Python 3
- Flask
- Jinja2 (templating)

## Project Structure
```
log-analyzer-project/
├── dashboard/
│   └── index.html      # Dashboard UI template
├── logs/
│   └── sample.log       # Sample log file to analyze
├── src/
│   ├── analyzer.py      # Log parsing + threat detection logic
│   └── app.py           # Flask app entry point
├── requirements.txt
└── README.md
```

## How to Run
```bash
pip install -r requirements.txt
python src/app.py
```
Then open **http://127.0.0.1:5000/** in your browser.

## Demo

![Dashboard Screenshot](dashboard_screenshot.png)

Total Failed Logins: 8 | Unique Suspicious IPs: 3 | Top Offender: 192.168.1.15

## Notes
- Replace `logs/sample.log` with your own log file to analyze real data.
- Severity thresholds can be adjusted in `src/analyzer.py` (`severity()` function).
