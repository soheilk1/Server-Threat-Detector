Automated Server Threat Detector 🛡️
Overview
This is a DevSecOps Python automation tool designed to continuously monitor Linux server authentication logs. It uses pattern recognition to detect unauthorized access attempts and SSH brute-force attacks in real-time. Once an IP exceeds the maximum allowed failed attempts, the script automatically triggers a mitigation response (such as simulating a firewall update to ban the IP).
Features
Continuous log monitoring without locking the system.
Regex-based pattern matching for SSH login failures.
Automatic strike-counter per IP address.
Simulates firewall integration for IP banning.
Prerequisites
Python 3.x
Linux Environment (Ubuntu/Debian uses /var/log/auth.log, RHEL/CentOS uses /var/log/secure)
Root privileges (to read system logs and modify iptables)
Usage
Clone the repository to your Linux server.
Ensure you have root/sudo privileges.
Run the script:
sudo python3 threat_detector.py


Disclaimer
This script is built for demonstration and educational purposes to showcase DevSecOps monitoring concepts. Always test automation scripts in a staging environment before deploying to production servers.
