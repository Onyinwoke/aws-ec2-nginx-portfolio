# Personal Portfolio Deployment on AWS EC2 & Nginx

A static HTML/CSS personal portfolio deployed on an Ubuntu Linux server on **AWS EC2** and served via **Nginx**, completed as part of the **JS Digital Academy** Linux Practical Assignment.

**Live Deployment:** http://3.82.46.192

## Tech Stack & Tools
* **Cloud & Compute:** AWS EC2 (Ubuntu Linux), Security Groups (SSH/22, HTTP/80)
* **Web Server:** Nginx (`systemd` service management, `/var/www/html` web root)
* **Linux Administration:** SSH, SCP, `hostnamectl`, `chmod`/`chown`, `find`, `grep`, `sed`, `ss`, `journalctl`
* **Frontend:** Semantic HTML5 & responsive CSS3

## Deployment & Hardening Highlights
* **Environment Baseline:** Verified disk (`df -h`) and memory (`free -h`) capacity and configured a custom server hostname (`Onyinwoke`).
* **Least-Privilege Security:** Standardized web root ownership to `root:root` with `755` permissions on directories (allowing `www-data` traversal) and `644` permissions on static files (read-only for the web server).
* **Troubleshooting & Log Analysis:** Simulated and resolved a `403 Forbidden` permission error (`chmod 000` -> `644`) and missing index file (`404 Not Found`), performed safe in-place edits using `sed -i.bak`, and traced HTTP/service events across `/var/log/nginx/access.log`, `error.log`, and `journalctl`.

## Credits & License
* Initial project workspace started from the [Folio](https://themewagon.com/themes/folio-html/) template by Laurent Begey (distributed by ThemeWagon under the MIT License) and customized into a standalone static HTML/CSS DevOps portfolio by **Onyinye Nwoke**.

