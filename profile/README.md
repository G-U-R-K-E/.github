# G.U.R.K.E

[![Python 3.11 | 3.12](https://img.shields.io/badge/Python-3.11%20%7C%203.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Ruff](https://img.shields.io/badge/Code%20Style-Ruff-261230?style=flat-square&logo=ruff&logoColor=white)](https://docs.astral.sh/ruff/)
[![Status: In Development](https://img.shields.io/badge/Status-In%20Development-475569?style=flat-square)](https://github.com/G-U-R-K-E/Gurke-Deploy)

**Gehalts- Und Rechnungs-Kalkulations-Engine.** An Austrian payroll calculation and software engineering project verified against the seven Vienna 2026 reference cases.

## Current State & Roadmap

Right now, the project runs as a local Python desktop app using CustomTkinter and SQLite. It manages fictional employee master data and previews monthly payroll calculations using `Decimal` arithmetic with `ROUND_HALF_UP` rounding.

We are refactoring this baseline into a containerized local web application with a FastAPI backend, React frontend, historized PostgreSQL database (7 tables), Docker Compose setup, role-based access control (Admin, Payroll, Employee), and PDF payroll reporting. The complete A1 project plan and all 16 technical diagrams live in [Documents](https://github.com/G-U-R-K-E/Documents).

## Repositories

| Repository | Contents |
| --- | --- |
| [Gurke-Deploy](https://github.com/G-U-R-K-E/Gurke-Deploy) | Application source code, tests, and local setup |
| [Documents](https://github.com/G-U-R-K-E/Documents) | Engineering standards, project plans, Vienna 2026 reference PDFs, and central changelogs |
| [.github](https://github.com/G-U-R-K-E/.github) | Organization profile, contribution guide, and pull request template |

## Disclaimer

This is a student engineering project using fictional personnel data only. It is not production payroll software and does not provide tax or legal advice.
