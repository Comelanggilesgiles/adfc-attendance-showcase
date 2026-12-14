<p align="center">
  <img src="docs/screenshots/logo.jpg" alt="ADFC Attendance logo" width="360">
</p>

<h1 align="center">ADFC Attendance System</h1>

<p align="center">
  <strong>Face-recognition attendance for Asian Development Foundation College, with instant SMS and email alerts to parents.</strong>
</p>

<p align="center">
  PHP 8 &middot; MySQL / MariaDB &middot; Vanilla JavaScript &middot; face-api.js &middot; Runs on the school LAN
</p>

---

> **Source code is private.** This repository is the public overview of the project: features, screenshots and the
> technology used. To see the code or a live demo, contact [@Comelanggilesgiles](https://github.com/Comelanggilesgiles).

## About

ADFC Attendance System replaces paper roll calls with a camera. A student looks at the camera, the system recognizes
the face, records time in or time out against the correct class meeting, and can notify the parent by SMS or email
within seconds.

It is built as a module of **ADFC OneCampus**, the college's student information system. It reads the master data that
already exists there (programs, blocks, subjects, schedules, instructors, students, load slips) and writes only its own
attendance records. Accounts and passwords stay in OneCampus, so there is one sign-in for everyone.

The whole system runs on one computer in the school and is used by phones and laptops over the school Wi-Fi.
It does not need a cloud server, and face scanning works without an internet connection.

## Screenshots

<!-- Replace or add images in docs/screenshots/ to update this section. -->

| Sign in | Administrator dashboard |
|---|---|
| ![Sign-in page](docs/screenshots/login.png) | ![Administrator dashboard](docs/screenshots/dashboard.png) |

| Dark mode | More screenshots |
|---|---|
| ![Dashboard in dark mode](docs/screenshots/dashboard-dark.png) | _Placeholder: add a screenshot of the full-screen face scan here (`docs/screenshots/face-scan.png`)._ |

## Key features

- **Face-recognition attendance.** Register a student's face once; after that, attendance takes one look at the camera.
  Several faces in view are tracked at the same time, and a face already registered to another student is refused.
- **Full-screen instructor scan.** A distraction-free scan mode for the classroom, with per-instructor rules for
  Late, Absent and cooldown times.
- **Parent notifications.** Time-in and time-out alerts by SMS (local Android phone gateway, textbee or PhilSMS) and by
  email (Gmail or any SMTP server), with daily limits and a retry queue.
- **Four roles, one sign-in.** Super Administrator, Administrator, Instructor and Student, all taken from OneCampus.
  Every API endpoint checks the role on the server.
- **Live dashboard.** Classes happening now, today's attendance rate, a 7-day scan chart, a calendar and quick actions.
- **Reports and exports.** Time logs, attendance sheets per class and date range, and Excel (.xlsx) export.
- **Student portal.** Students see their own load slip and attendance (time in, time out, status) for every class.
- **Works offline on the LAN.** Local copy of the face models, offline page cache, and an outbox that sends attendance
  to the server when the connection returns.
- **Security built in.** Session timeouts, CSRF protection, sign-in rate limits, a Content-Security-Policy, an
  activity log, and settings kept outside the web folder.
- **Backups.** Scheduled backups of the attendance tables, with restore and rollback tools.
- **Light and dark themes** with a responsive layout for phones, tablets and desktops.

## Tech stack

| Layer | Technology |
|---|---|
| Server | PHP 8.0+ with PDO (`pdo_mysql`, `openssl`, `mbstring`) |
| Web server | Apache 2.4 with `mod_rewrite` (XAMPP on Windows, or any Linux LAMP server) |
| Database | MySQL 5.7+ or MariaDB 10.3+ (the shared ADFC OneCampus database) |
| Front end | HTML, CSS and vanilla JavaScript, no build step |
| Face recognition | [face-api.js](https://github.com/justadudewhohacks/face-api.js) (runs in the browser, models served locally) |
| Email | [PHPMailer](https://github.com/PHPMailer/PHPMailer) over Gmail or SMTP |
| SMS | Android SMS gateway on the LAN, textbee or PhilSMS |
| Fonts | Inter, Plus Jakarta Sans |
| Tests | PHP test scripts and Playwright browser tests |

## Quick start (about 5 minutes, Windows + XAMPP)

These steps are for collaborators who have been given access to the private code repository. They set the system up on your own computer with a **demo database**, so you can try it without access to the real
OneCampus server.

**1. Install XAMPP**

Download XAMPP with PHP 8.0 or newer from <https://www.apachefriends.org>. Open the XAMPP Control Panel and start
**Apache** and **MySQL**.

**2. Get the code**

```powershell
cd C:\xampp\htdocs
git clone https://github.com/Comelanggilesgiles/adfc-attendance.git
```

The app will be at `C:\xampp\htdocs\adfc-attendance`.

**3. Create the demo database**

Open PowerShell in the project folder and choose passwords for the four demo accounts:

```powershell
cd C:\xampp\htdocs\adfc-attendance
$env:ADFC_SEED_SUPER_PASSWORD      = "DemoSuper#2026"
$env:ADFC_SEED_ADMIN_PASSWORD      = "DemoAdmin#2026"
$env:ADFC_SEED_INSTRUCTOR_PASSWORD = "DemoTeach#2026"
$env:ADFC_SEED_STUDENT_PASSWORD    = "DemoStudent#2026"
C:\xampp\php\php.exe tests\onecampus\load_fixture.php 127.0.0.1 3306 root adfc_onecampus_test
```

This builds a small sample copy of OneCampus named `adfc_onecampus_test` with classes, students and the demo accounts.
It only works on database names that contain `test`, `staging` or `fixture`, so it can never touch a real database.

**4. Create the settings file**

The settings live **outside** the web folder, in `C:\xampp\adfc-private\.env`:

```powershell
New-Item -ItemType Directory -Force C:\xampp\adfc-private
Copy-Item .env.example C:\xampp\adfc-private\.env
C:\xampp\php\php.exe -r "echo bin2hex(random_bytes(32));"
```

Open `C:\xampp\adfc-private\.env` in a text editor and set:

```ini
ADFC_SECRET=<paste the 64-character value printed above>
ADFC_DB_HOST=127.0.0.1
ADFC_DB_PORT=3306
ADFC_DB_NAME=adfc_onecampus_test
ADFC_DB_USER=root
ADFC_DB_PASS=
```

Email and SMS settings can stay empty for the demo.

**5. Check and open**

```powershell
C:\xampp\php\php.exe Backend\tools\db_test.php
```

Then open <http://localhost/adfc-attendance/> in Chrome or Edge and sign in with one of the demo accounts:

| Role | Username | Password |
|---|---|---|
| Super Administrator | `att_super` | the value of `ADFC_SEED_SUPER_PASSWORD` |
| Administrator | `att_admin` | the value of `ADFC_SEED_ADMIN_PASSWORD` |
| Instructor | `grace` | the value of `ADFC_SEED_INSTRUCTOR_PASSWORD` |
| Student | `2026-0014` | the value of `ADFC_SEED_STUDENT_PASSWORD` |

**Optional: face scanning without internet.** Run this once while the computer is online. It downloads face-api.js and
its models into the project:

```powershell
C:\xampp\php\php.exe Backend\tools\get_face_api.php
```

## Usage

1. **Administrator:** open **Facial Registration**, pick a student, press **Start camera**, capture the face and save it.
2. **Instructor:** open today's class and press **Scan** to take attendance in full-screen mode. Students who are not
   recognized can be marked by hand.
3. **Parents** receive an SMS or email when their child is recorded (once SMS or email is set up in **SMS & System Config**
   and **Email Notifications**).
4. **Administrator:** follow the day on the **Dashboard**, review **Time Logs**, and export attendance sheets from
   **Reports & Analytics**.
5. **Student:** sign in with the student number to see the load slip and **My Attendance**.

**Phones on the school Wi-Fi** open the system with the server's LAN address, for example
`http://192.168.1.13/adfc-attendance/`. Browsers allow the camera only over HTTPS or on `localhost`, so face scanning on
phones needs LAN HTTPS (see `docs/DEPLOYMENT.md`).

## Connecting to the real OneCampus database

For production, point the system at the college's OneCampus database instead of the demo one:

1. Back up `adfc_onecampus`, then apply the attendance changes once: `C:\xampp\php\php.exe Backend\tools\migrate.php`.
2. Create a MySQL account for the module with the rights listed in `docs/ONECAMPUS.md`.
3. On the server computer open `http://localhost/adfc-attendance/Frontend/connect`, enter the database address and
   account, then press **Test connection** and **Test and save**.
4. Run `C:\xampp\php\php.exe Backend\tools\check.php` to confirm settings, roles, mail and SMS.

The full guide, including scheduled tasks for notifications and backups, is in `docs/DEPLOYMENT.md`.

## Project structure

```
adfc-attendance/
|-- index.php            opens the app
|-- .env.example         every setting, documented (copy it OUTSIDE the web folder as .env)
|-- Frontend/            web pages, styles, scripts, images, local face-api copy
|   |-- index.php        router: who may open which page
|   |-- pages/           loading, login, admin, superadmin, instructor, student, error
|   `-- assets/          css/, js/{core,components,pages}/, img/
|-- Backend/             PHP + PDO API (each endpoint checks the signed-in role)
|   |-- database/        attendance changes for the OneCampus database
|   `-- tools/           command-line tools: migrate, db_test, check, backup, restore
|-- docs/                deployment, OneCampus, security, backups, rollback, front-end notes
`-- tests/               smoke test, demo database, API tests, browser tests
```

## Documentation

The guides below are included in the private code repository.

| Document | What it covers |
|---|---|
| `docs/DEPLOYMENT.md` | Installing on the school LAN, phones, HTTPS, scheduled tasks |
| `docs/ONECAMPUS.md` | How the module uses the OneCampus database |
| `docs/SECURITY.md` | Security model and hardening |
| `docs/BACKUPS.md` and `docs/ROLLBACK.md` | Backups, restore and rollback |
| `docs/FRONTEND.md` | Front-end structure and rules for changes |
| `docs/ADMIN-GUIDE.md` | Addresses, roles and command-line checks |
| `tests/README.md` | Running the tests |
| `CHANGELOG.md` | Release history |

## Security

- Never commit a `.env` file. Settings belong in `C:\xampp\adfc-private\.env`, outside the web folder.
- The system is meant for the school network only. Do not forward a router port to it.
- Report a security problem privately to the maintainer instead of opening a public issue.

## Author

Developed by [@Comelanggilesgiles](https://github.com/Comelanggilesgiles) for Asian Development Foundation College,
Tacloban City.

## License

Copyright (c) 2026 Comelanggilesgiles. All rights reserved. This code may not be copied, modified or distributed without
written permission.
