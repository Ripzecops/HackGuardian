# HackGuardian

**A bug bounty management platform that takes a finding from submitted target to payout.**

![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

Customers submit a target, hackers report on it, pentesters verify the report, QA rates it, and an admin manages payment. Each role has its own dashboard.

## Workflow

```mermaid
flowchart LR
    A[Customer<br/>submits target] --> B[Hacker<br/>uploads PDF report]
    B --> C[Pentester<br/>verifies and reports]
    C --> D[QA<br/>sets severity and CVE]
    D --> E[Admin<br/>tracks payout]
```

| Severity | Default bounty value |
|---|---:|
| Low | 100 |
| Medium | 500 |
| High | 5,000 |
| Critical | 25,000 |

Customers and admins can also message each other inside the platform.

## Security controls

- Passwords hashed with bcrypt, and the session ID regenerated at login
- Prepared statements for database queries
- Role check on each dashboard, and public registration limited to customers
- PDF uploads checked by extension, MIME type and size (10 MB limit), then saved under a randomised name

**Planned:** CSRF tokens on forms, a stronger password policy, and access-controlled report downloads.

## Run locally

You need PHP with the `mysqli` extension, and MySQL or MariaDB (XAMPP works).

```bash
git clone https://github.com/Ripzecops/HackGuardian.git
```

1. Put the folder in your web root, for example `htdocs`.
2. Create a database named `hackguardian`. The SQL schema is not in this repository yet.
3. Set your connection details in `config/database.php`.
4. Open `http://localhost/HackGuardian/`.

## Structure

```
app/views/    Pages for each role
config/       App settings, helpers and database connection
core/         Session and database classes
public/       CSS, JavaScript and form actions
index.php     Login
```

## Author

Rifnas IM · [GitHub](https://github.com/Ripzecops) · [LinkedIn](https://www.linkedin.com/in/rifnas-mohd-924990352/)
