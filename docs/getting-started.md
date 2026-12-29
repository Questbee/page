# Getting Started with Questbee

---

## Prerequisites

- Docker and Docker Compose v2 installed
- At least 2 CPU cores, 4 GB RAM, 50 GB disk

---

## Quick Start

### 1. Install

**Windows 10 or 11**

1. Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and open it once.
2. [Download the ZIP](https://github.com/Questbee/community/archive/refs/heads/main.zip), right-click it, choose **Extract All**, and put the folder where it can stay.
3. Double-click **install.bat** and answer its questions. If Windows says it protected your PC, click **More info**, then **Run anyway**.

**Mac**

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/) and open it once. Then in Terminal:

```bash
curl -fsSL https://github.com/Questbee/community/archive/main.tar.gz | tar xz && cd community-main && ./questbee install
```

**Linux**

```bash
git clone https://github.com/Questbee/community.git
cd community
./questbee install
```

The wizard handles everything in one step:

1. Checks that Docker is installed and running (offers to install it on Linux)
2. Prompts for your admin email and password
3. Generates strong random secrets for the database and JWT signing key
4. Writes your `.env` file automatically
5. Starts all containers
6. Prints the dashboard URL and your login email

> **Python and Git are optional.** Without Python, the installer gets its own private copy. Without Git, `questbee update` downloads the new version by itself. On Windows, type `questbee` where this guide says `./questbee`.

**After that, on Windows:** open the folder, click its address bar, type `cmd` and press Enter. In the window that opens, type `questbee start` (it prints the address to open), `questbee stop` or `questbee update`. After restarting the computer, just open Docker Desktop: the server comes back by itself, unless you had stopped it.

### 3. First Login

1. Open **http://localhost:3000**
2. Log in with the admin email and password you entered during setup
3. You will be redirected to a **Change Password** screen — this is mandatory on first login
4. After changing your password, you land on the dashboard

| Service | URL | Purpose |
|---|---|---|
| Web dashboard | http://localhost:3000 | Next.js admin interface |
| API | http://localhost:8000 | FastAPI backend |
| API docs (Swagger) | http://localhost:8000/docs | Interactive endpoint explorer |

> **See all CLI commands:** [CLI Reference](cli-reference.md) — start, stop, update, logs, and more without typing Docker commands.

---

## First Steps in the Dashboard

### Create a Project


A project holds one study.

1. Go to **Forms** and click **New Project**
2. Enter a name, for example "Upper river water watch"
3. Open **Studies** to add the title, summary, methods, authors, ethics approval and licence. You can do this later, but it goes into every dataset you export

### Create and Build a Form


Click **New form**. You can start in three ways:

- **From a template**: species counts, vegetation plots, water quality, soil, households, interviews, finds, outcrops, sightings or litter
- **From a file**: an XLSForm from KoboToolbox or ODK, or a Questbee JSON file. You see a list of anything that could not be carried over before saving
- **From scratch**

In the builder, add questions from the left and set them up on the right:

- **Lowest, highest and unit** stop impossible values while the person is still there
- **Show when** asks a question only if it applies, for example `consent = 'yes'`
- **Personal data** marks answers that must never leave your team. They stay out of packages made to publish
- The **Languages** tab adds translations. People choose theirs when they fill in the form

Click **Try it** to fill in the form without saving anything, then **Publish**.

| Kind | Questions |
|---|---|
| Text and numbers | Text, long text, number, email, phone |
| Date and time | Date, time, date and time, timestamp |
| Choices | One, several, one with "other" |
| Places | GPS point, GPS trace, route |
| Media | Photo, audio, signature, file |
| Scanning | Barcode or QR code |
| Worked out | Calculated, hidden |
| Layout | Note, divider, group, repeating group |

> Each published version is kept. Editing a published form starts a new draft, and exports put every version together.

---

## Pairing the Mobile App

The mobile app connects to your server via a QR code generated in the dashboard. The QR code embeds both the server URL and a short-lived pairing token linked to your user account — no separate login is required on the device.

### Generate a Pairing Code

1. In the dashboard open **Mobile App**
2. Click **Generate QR Code**

### Connect the App

1. Open the Questbee app on your device
2. Tap **Scan QR Code**
3. Point the camera at the QR code shown in the dashboard

The app connects, stores your credentials securely, and downloads your assigned forms automatically. You are ready to collect data.

### Manage Connected Devices

Open **Mobile App** to see all paired devices. You can revoke access for any device from there.

---

## Collecting Data

### Via Mobile App (Offline-First)

1. Open the app → select a form
2. Fill in all fields — no internet required
3. Tap **Submit** — data is saved locally if offline
4. When the device reconnects, pending submissions are uploaded automatically

### In the browser


Open **Forms** and click **Fill in**. It has every question type, so a computer is enough to copy paper forms.

---

## Inviting the public

Anyone can answer from a link or a QR code, with no app and no account.

1. Publish the form
2. In **Studies**, open the study and click **Public link** beside the form
3. Write the consent text. People must agree before they see the questions
4. Open the link, and share it or print the QR code

To reach people outside your network, the server needs a web address with HTTPS. Phone browsers only share their position on secure pages. See the [deployment guide](deployment.md).

The study can also have its own **public page**, with its summary, authors, number of records and open forms. It never shows the answers.

---

## Checking what came in


- **Submissions** lists every record. Filter by form or status, and click one to read it, correct it or approve it
- **Results**, on each form, shows a chart per question, a map, and the records worth checking

The guide [From records to a dataset](research-data.md) goes through it step by step.

---

## Exporting Data


Open **Results** on a form and go to **Export**.

| Export | What it is for |
|---|---|
| **Research package** | Your own analysis: tables, codebook, scripts for R and Python, corrections, photos |
| **Package to publish** | A journal or repository: the same, without personal questions, photos or rejected records, and with rounded positions |
| CSV | A quick look in a spreadsheet, with the question texts as column names |
| GeoJSON, GPX | Maps, QGIS and GPS tools |
| Photos and files | A ZIP with an index |

Both dates of a range are included.

---

## Environment Variables


| Variable | Required | Description |
|---|:---:|---|
| `DB_PASSWORD` | Yes | Password of the database |
| `SECRET_KEY` | Yes | Signs the sessions. 32 or more random characters |
| `ADMIN_EMAIL` | Yes | Email of the first account |
| `ADMIN_PASSWORD` | Yes | Its first password. You change it when you sign in |
| `ALLOWED_ORIGINS` | No | Address of the dashboard, when it has its own domain |
| `MAX_UPLOAD_MB` | No | Largest photo or file accepted (default: 50) |
| `NEXT_PUBLIC_API_URL` | No | Only if the API has an address of its own |

---

## Troubleshooting

**Dashboard not loading**
```bash
docker compose logs web
```

**API errors**
```bash
docker compose logs api
```

**Database issues**
```bash
docker compose ps           # check all containers are Up
docker compose restart db   # restart database if needed
```

**Mobile app not syncing**
- Confirm the server URL is reachable from the device network
- Check: `docker compose logs api` for 4xx/5xx errors

**Full reset (delete all data)**
```bash
docker compose down -v
```

---

## Next Steps

- [CLI Reference](cli-reference.md) — Start, stop, update, and monitor without Docker commands
- [Deployment Guide](deployment.md) — Production setup with HTTPS and backups
- [From records to a dataset](research-data.md) — Check, correct and publish
- [Mobile App Guide](mobile-app.md) — Full field worker reference
- [Architecture](architecture.md) — System design overview
- [API Reference](api-reference.md) — Headless API and IoT ingestion
