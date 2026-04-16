Linux Server Setup & Hardening

📌 Project Overview

This project demonstrates how to provision and secure a Linux server, configure a web server using Nginx, and implement HTTPS using Let's Encrypt via Certbot.

The goal is to build a production-ready, secure and minimal attack surface server without automation tools making it purely manual DevOps execution.

🎯 Objectives
Provision a Linux server (e.g., Amazon EC2)
Enforce strict security (SSH hardening, firewall rules)
Configure Nginx to serve:
Static content (/)
JSON API (/api)
Enable HTTPS with a valid SSL certificate
Ensure compliance with strict validation requirements

🛠️ Technologies Used
Linux (Ubuntu)
Nginx
UFW Firewall
OpenSSH
Certbot (Let's Encrypt)

⚙️ 1. Server Provisioning

Steps:
Launch Ubuntu server on cloud provider
Open ports: 22, 80, 443
Connect via SSH using key pair authentication

📌Why this matters:

Provides isolated compute environment
Forms the base for scalable infrastructure
Enables secure remote administration

👤 2. User & Access Management

Steps:
✅Create non-root user:

sudo adduser hngdevops
sudo usermod -aG sudo hngdevops

✅Configure limited passwordless sudo:
hngdevops ALL=(root) NOPASSWD:/usr/sbin/sshd,/usr/sbin/ufw

📌Security Benefits:

Prevents direct root access 
Enforces principle of least privilege
Limits misuse of administrative commands

🔑 3. SSH Hardening 

Steps:
Disable root login 'PermitRootLogin no'
Disable password authentication 'PasswordAuthentication no'
Enforce key-based authentication only 'PubkeyAuthentication yes'

📌Security Problems Solved:
 Brute-force password attacks
 Credential stuffing attacks
 Unauthorized root access

📌Organizational Impact:

Protects critical infrastructure from external compromise
Aligns with compliance standards (ISO 27001, CIS benchmarks)

🔥 4. Firewall Configuration

Using UFW

Steps:
sudo ufw default deny incoming
sudo ufw allow 22
sudo ufw allow 80
sudo ufw allow 443
sudo ufw enable

📌Security Benefits:

Blocks all unnecessary ports
Reduces attack surface
Prevents lateral movement within systems

📌Problems Solved:

Exposure of unused services
Port scanning vulnerabilities
Unauthorized access to internal services

🌐 5. Web Server Configuration (Nginx)

Setup:
Install Nginx
✅Configure endpoints:
/ → Static HTML
<h1>your-username</h1>
/api → JSON Response
location /api {
    default_type application/json;
    return 200 '{"message":"HNGI14 Stage 0","track":"DevOps","username":"your-hng-username"}';
}

📌Requirements:

HTTP Status: 200 OK
Content-Type: application/json
Username matches registered username exactly
📌Benefits:
Lightweight, high-performance server
Handles both static and API responses
Production-grade reverse proxy capabilities

📌Problems Solved:

Inconsistent API responses
Misconfigured content types
Poor web server performance

🔒 6. SSL/TLS Implementation using Certbot Let's Encrypt

Steps:
sudo certbot --nginx -d yourdomain.com
Enforce HTTP → HTTPS (301 redirect)

📌Security Benefits:

Encrypts data in transit
Prevents man-in-the-middle (MITM) attacks
Ensures data integrity and confidentiality

📌Problems Solved:
Plain-text credential exposure
Session hijacking
Browser trust warnings

🔁 7. HTTP → HTTPS Redirection

Requirement:
Must be 301 (permanent redirect)

📌Why it matters:

Ensures all traffic is secure
Improves SEO and browser trust
Prevents accidental insecure access

🧪 8. Validation & Testing
Key Checks:
/ returns visible username
/api returns exact JSON
HTTPS works without warnings
Firewall is active
SSH access works with keys only

📌Commands for validation & testing:

sudo -l
sudo sshd -T
sudo ufw status
curl http://your-domain
curl https://your-domain/api

📷 Screenshots

Include:

Running instance.png
User creation.png
SSH configuration.png
UFW status.png
Web server configuration.png
TLS implementation.png
HTTPS padloc verification.png
Api response(browser).png
Api response(curl).png

SSH configuration
Nginx running
/ endpoint in browser
/api response (browser or curl)
HTTPS padlock verification


🏢 Real-World Organizational Impact
Improved Security Posture: it hepls reduces risk of breaches through hardened access controls and protects sensitive infrastructure endpoints
Operational Efficiency: Standardized server setup reduces deployment errors and through predictable configurations, troubleshooting is improved.
Compliance Readiness: it aligns with CIS Benchmarks, ISO 27001 and SOC 2 security controls
Production Readiness: it mirrors real-world DevOps workflows and prepares infrastructure for scaling and automation


✅ Conclusion

This project demonstrates a complete DevOps lifecycle, covering infrastructure provisioning, system hardening, service configuration, and security enforcement. By implementing these practices, organizations can reduce vulnerabilities, improve system reliability, and ensure secure service delivery.

Overall, it reflects real-world DevOps responsibilities, including securing systems against threats, ensuring high availability and uptime and delivering reliable, production-ready services.

📖 Author

Temitope Ilori
