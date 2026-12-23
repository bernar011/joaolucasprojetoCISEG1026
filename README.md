# Web server on CentOS Stream 10

A project to host a website at home, on a server running Apache, PHP and MariaDB that is installed, secured and tuned with scripts.

**Authors:** João Lourenço and Miguel Lucas. ATEC Palmela, Cybersecurity.

> **Status:** structure in place. The scripts are under development.

## Structure

```text
├── README.md               this file
├── .gitignore              what stays out of GitHub
├── .gitattributes          keeps Linux line endings
├── scripts/
│   ├── web/                Apache and PHP
│   ├── base-de-dados/      MariaDB (database)
│   ├── rede/               static IP, firewall and router (network)
│   ├── seguranca/          SELinux, Fail2ban, ModSecurity and HTTPS (security)
│   └── manutencao/         backups, updates and monitoring (maintenance)
├── site/                   website pages
└── capturas/               screenshots for the report
```

## What goes in each folder

| Folder | Topic | Purpose |
|---|---|---|
| `scripts/web/` | Web server | Install the services, publish the site and tune Apache and PHP |
| `scripts/base-de-dados/` | Database | Secure and tune MariaDB |
| `scripts/rede/` | Network | Set up the static IP, the firewall and access from the Internet |
| `scripts/seguranca/` | Security | Restrict access, block attacks and enable HTTPS |
| `scripts/manutencao/` | Maintenance | Make backups, update the system and monitor the logs |
| `site/` | Website | Store the pages served by Apache |
| `capturas/` | Report | Store the screenshots that prove each step works |

## Script plan

The **folder** shows the topic. The **number** shows the order in which the scripts run.

| Done | No. | Folder | Goal |
|:---:|:---:|---|---|
| ☐ | 01 | `web/` | Install Apache, PHP and MariaDB and publish the site |
| ☐ | 02 | `base-de-dados/` | Secure MariaDB configuration |
| ☐ | 03 | `rede/` | Static IP and firewall, with ports 22, 80 and 443 |
| ☐ | 04 | `seguranca/` | SELinux, central log and key-only SSH |
| ☐ | 05 | `seguranca/` | Fail2ban, with email alerts |
| ☐ | 06 | `seguranca/` | ModSecurity with the OWASP CRS rules |
| ☐ | 07 | `web/` | Apache tuning |
| ☐ | 08 | `base-de-dados/` | MariaDB tuning |
| ☐ | 09 | `web/` | PHP settings |
| ☐ | 10 | `manutencao/` | Daily backup and updates |
| ☐ | 11 | `manutencao/` | Accurate time, reports and alerts |

On the network with a public IP, after the scripts above: open the ports on the router (`rede/`) and enable HTTPS (`seguranca/`).

## Conventions

- **Scripts:** number, topic and extension, with no spaces or accents. Example: `03_firewall.sh`.
- **Screenshots:** same number as the script. Example: `03_firewall.png`.
- **Passwords and keys:** never stored in this repository.
- **Screenshots with personal data:** hide the public IP and email addresses before uploading.
