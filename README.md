# Apple Device Inventory

![Main UI](./screenshots/main_ui.jpg)
![Details Page](./screenshots/detail_page.jpg)
![Repair Details](./screenshots/details_page_repair.jpg)

A lightweight, self-hosted web application for documenting, maintaining, and
restoring a personal collection of Apple hardware. Built with Python, Flask,
Gunicorn, and SQLite, it runs in a single Docker container on a local network.
Its original Aqua-inspired interface offers both Light Aqua and Dark Aqua
appearances.

Designed for collectors, vintage Mac enthusiasts, repair hobbyists, and
homelab operators, the application combines an offline Apple model catalog,
smart hardware defaults, restoration tracking, and a personal photo gallery.
Optional online stock images provide visual references for cataloged devices.

This README documents the **merged application**: the v1.1 foundation, Light
Aqua/Dark Aqua, smart model defaults, the GitHub project link, and the photo
gallery upgrade. A fresh installation from the complete, updated repository
does not require separate upgrade archives. If working from an older source
bundle, follow the assembly or migration steps below. No cloud account,
subscription, paid API, or external database is required for core inventory
operation.

> [!NOTE]
> All network addresses, interface names, login usernames, directory paths, and
> other example configuration values are illustrative. Replace them with values
> appropriate to your own installation. The public project repository link is
> intentionally provided; no private host details are included. This is an
> independent project, not an official Apple product or service.

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [1. Prepare the source files](#1-prepare-the-source-files)
- [2. Configure the network](#2-configure-the-network)
- [3. Build and start the container](#3-build-and-start-the-container)
- [4. Create an administrator](#4-create-an-administrator)
- [5. Verify the installation](#5-verify-the-installation)
- [Using the application](#using-the-application)
  - [Automatic model specifications and smart defaults](#automatic-model-specifications-and-smart-defaults)
  - [Device photos and stock references](#device-photos-and-stock-references)
  - [Restoration history](#record-restoration-history)
  - [Light Aqua / Dark Aqua](#switch-between-light-aqua-and-dark-aqua)
- [Persistent storage and backups](#persistent-storage-and-backups)
- [Restore from a backup](#restore-from-a-backup)
- [Updates and migration](#updates-and-migration)
- [Security and privacy](#security-and-privacy)
- [Troubleshooting](#troubleshooting)
- [Development and verification](#development-and-verification)
- [Catalog maintenance](#catalog-maintenance)
- [Preparing a public GitHub repository](#preparing-a-public-github-repository)
- [Limitations](#limitations)
- [Acknowledgments and licensing](#acknowledgments-and-licensing)

## Features

| Feature | Description |
| --- | --- |
| Device management | Add, view, edit, and delete individual devices in a browser. |
| Offline model lookup | Automatically populate known specifications from 1,445 bundled model records, with 41 curated supplemental reference configurations. |
| Smart defaults | Select the earliest known revision for an exact match; suggest editable base CPU, RAM, storage, EMC, and original shipping OS where known. |
| Stock reference images | Optional, model-based thumbnails from AppleDB; neutral fallback when unavailable. |
| Personal photo gallery | Up to 12 photos per device, optional captions, selectable cover, larger image view, and removal. |
| Photo privacy and persistence | Authenticated image access; raster validation, resizing, metadata removal, and photo-inclusive SQLite backups. |
| Vintage and modern hardware | Macs, iPhones, iPads, iPods, Apple Watch, Apple TV, displays, HomePod, AirPods, accessories, and other devices. |
| Flexible records | Store identifiers, hardware specifications, installed OS, condition, location, acquisition date, inventory tag, and notes. |
| Functional status | Color-coded Functional, In repair, For parts / not repairable, and Untested states. |
| Restoration history | Maintain a dated per-device timeline of diagnosis, repairs, cleaning, upgrades, software work, and tests. |
| Dashboard | Collection totals, functional-status counts, category filters, text search, sorting, and pagination. |
| Exports | Separate CSV exports for devices and restoration history. |
| Appearance | Built-in Light Aqua and Dark Aqua palettes; preference saved in the browser. |
| Authentication | Single administrator, password change and host-side password reset. |
| Persistence | SQLite database on a Docker named volume, including personal photos and thumbnails; online backup command. |
| LAN deployment | A dedicated static LAN IP through Docker macvlan, or an optional ordinary Docker bridge configuration. |

All hardware specifications remain editable. A model number describes a hardware
family, not the individual device's current configuration or condition.

## Architecture

```mermaid
flowchart LR
    C["Web browser on trusted LAN"] -->|"HTTP :8080 (or TLS proxy)"| A
    T["CLI / monitoring"] -->|"HTTP :6669"| A
    subgraph D["Docker host"]
        A["Flask + Gunicorn<br/>Apple Inventory container"]
        A --> B[("SQLite database<br/>Devices, restoration history, personal photos<br/>Persistent /data volume")]
        A --> M["Bundled offline model catalog<br/>models.json + base_specs.json"]
    end
    C -.-> I["AppleDB image service (optional reference images)"]
```

| Component | Implementation |
| --- | --- |
| Application | Python 3.12, Flask, Jinja2 |
| HTTP server | Gunicorn, one worker with four threads |
| Database | SQLite with WAL journaling and foreign-key enforcement |
| Frontend | HTML, CSS, vanilla JavaScript, responsive layouts |
| Model database | Bundled normalized AppleDB device JSON and curated base-specification supplement |
| Image handling | Pillow; validated JPEG/PNG/WebP uploads normalized into a JPEG image and thumbnail |
| Stock image service | Optional browser-side HTTPS requests to `img.appledb.dev` |
| Runtime | Docker, non-root UID/GID 10001, read-only root filesystem |
| Persistence | Named volume mounted at `/data` |
| Default HTTP listeners | TCP 6669 and TCP 8080 |
| Health check | `GET /health` inside the container on port 6669 |

Port 6669 is retained as the application listener, but many browsers block it
because it is associated with IRC. By default the app also listens on 8080,
which should be used for normal browser access. Both listeners serve the same
application and database; they are not separate instances.

## Requirements

- A Linux system running Docker Engine and Docker Compose v2.
- For macvlan: a wired LAN interface, a LAN that permits additional MAC
  addresses, and an unused static IP outside the DHCP allocation pool.
- Administrative access to Docker and the ability to check the router's DHCP
  configuration.
- Internet connectivity during the initial image build to download the Python
  base image and packages, including Pillow. Core inventory, model lookup,
  personal photos, and restoration history work offline. Optional stock
  images require internet access from the browsing device.
- Enough storage for the Docker image, the database (which holds photos), and
  backups. Collection databases will grow as personal photos are added.
- A modern web browser with JavaScript and local storage enabled for model
  lookup, online stock images, theme switching, and browser preferences.
- Git (if cloning the repository), `unzip` (if using release archives), and
  optionally Python 3 on the host for backup integrity checks and development.

### Install or verify Docker Compose

On the Docker host:

```bash
docker --version
docker compose version
```

If Docker is installed but `docker compose` reports an unknown command, the
Compose plugin may be missing. On Ubuntu 24.04-based distributions (including
compatible Linux Mint releases) using the distribution's `docker.io` package,
check and install the distribution-provided Compose v2 package:

```bash
sudo apt update
apt-cache policy docker.io docker-compose-v2
sudo apt install docker-compose-v2
docker compose version
```

For a fresh distribution-packaged Docker installation, install `docker.io`
and `docker-compose-v2` if both are available. If using Docker's official
package repository instead, the Compose package is typically named
`docker-compose-plugin`. Do not mix Docker package sources merely to add
Compose. Use the appropriate installation instructions for your platform.

See the [Docker Engine installation guide](https://docs.docker.com/engine/install/)
and [Compose installation guide](https://docs.docker.com/compose/install/).

Use `sudo` for Docker commands if your host requires it. Access to the Docker
daemon is effectively root-level access; grant it only to trusted operators.

## Quick start

For a **fresh installation** on a host with Docker Compose already working:

1. Clone the repository or extract the complete source archive, then enter
   the project root containing `Dockerfile` and `compose.yaml`.
2. Choose one of the three included deployment configurations:

   | Deployment | Action in the project root |
   | --- | --- |
   | New macvlan (default) | Use the supplied `compose.yaml`. |
   | Existing macvlan | Run `cp compose.external.yaml compose.yaml`. |
   | Ordinary Docker bridge | Run `cp compose.bridge.yaml compose.yaml`. |

   These copy commands are for a new deployment; they keep the remaining
   installation commands identical regardless of network choice.
3. Reserve an unused LAN address for macvlan (or use the Docker host address
   for bridge), then create and edit the local configuration:

   ```bash
   cp .env.example .env
   chmod 600 .env
   nano .env
   ```

4. Start the service and create its first administrator:

   ```bash
   docker compose config --quiet
   docker compose up -d --build
   docker compose ps
   ```

   Once the container is healthy, create the administrator:

   ```bash
   docker compose exec inventory flask --app app init-admin
   ```

5. From another LAN computer, open `http://192.168.50.50:8080` (substitute
   your configured container address, or host address for bridge networking),
   then sign in.

The rest of this guide walks through each step and covers alternatives.
**Existing installation?** See [Updates and migration](#updates-and-migration)
before replacing any files or changing network settings.

## 1. Prepare the source files

Clone the [public project repository](https://github.com/seannie-sharko/apple-web-inventory-builder),
or download and extract the repository's complete source. If using a fork,
replace the clone URL with the fork's address.

```bash
git clone https://github.com/seannie-sharko/apple-web-inventory-builder.git
cd apple-web-inventory-builder
```

For a fresh installation, check that the repository includes the latest merged
source (especially `photo_support.py`, `catalog/base_specs.json` and
`static/photos.js`). If any are missing, follow the archive assembly steps
instead of assuming that replacing this README upgrades the application.

The complete project should contain the following files. Keep them together
because the Docker image is built locally.

```text
apple-web-inventory-builder/
├── README.md
├── README-BASE-SPECS.md
├── README-PHOTOS.md
├── Dockerfile
├── compose.yaml
├── compose.external.yaml
├── compose.bridge.yaml
├── .env.example
├── .gitignore
├── .dockerignore
├── requirements.txt
├── app.py
├── gunicorn.conf.py
├── model_catalog.py
├── photo_support.py
├── catalog/
│   ├── models.json
│   ├── base_specs.json
│   ├── README.md
│   └── APPLEDB-LICENSE
├── scripts/
│   └── build_catalog.py
├── static/
│   ├── style.css
│   ├── model-lookup.js
│   ├── theme.js
│   ├── photos.css
│   └── photos.js
├── templates/
│   ├── base.html
│   ├── _photos.html
│   ├── login.html
│   ├── inventory.html
│   ├── device_detail.html
│   ├── device_form.html
│   ├── account.html
│   ├── delete.html
│   ├── restoration_form.html
│   ├── restoration_delete.html
│   └── error.html
└── tests/
    ├── test_inventory.py
    ├── test_v11.py
    ├── test_base_specs.py
    └── test_photos.py
```

### Assemble older release archives (optional)

Only use this step if the repository has not yet been updated to include the
complete source. The original GitHub-ready bundle contains the v1.1
application and Aqua selector, but predates the later smart-defaults and photo
upgrades. The incremental archives are not complete standalone applications.

For a **new staging directory only**, place the original GitHub-ready bundle
and the following three incremental archives together. Starting with the
original full source bundle:

```bash
(
    set -e
    mkdir release-staging
    unzip apple-device-inventory-install.zip -d release-staging
    cd release-staging/apple-device-inventory
    unzip -o ../../apple-device-inventory-github-link.zip
    unzip -o ../../apple-device-inventory-smart-defaults-upgrade.zip
    unzip -o ../../apple-device-inventory-photos-upgrade.zip

    test -s catalog/models.json
    test -s catalog/base_specs.json
    test -s static/theme.js
    test -s static/photos.js
    test -s photo_support.py
    grep -q 'device_photos' app.py
)
```

The smart-defaults archive supersedes the earlier base-specs-only archive.
The photo upgrade modifies the server, image build, model catalog, and
templates; apply it **after** smart defaults. The GitHub link patch must be
applied before the photo update so that the later base template is retained.

If starting with the original v1.0 `apple-device-inventory.zip` instead,
extract it into a clean staging directory, then apply these archives in order:
v1.1 upgrade, Aqua switcher, GitHub link, Smart Defaults, then Photos. Use the
parameterized Compose alternatives and generic `.env.example` from the
GitHub-ready bundle for a new public source distribution. Do not apply the
older CSS-only Aqua theme after the theme switcher.

Replace the staging directory's root README with this document and use the
publishing checklist below. Keep private deployment files and data out of the
staging directory. The archives are unnecessary for a fresh installation
from the latest already-merged repository.

## 2. Configure the network

### Choose a LAN address

This guide uses the following **example** addressing:

| Setting | Example |
| --- | --- |
| Docker host interface | `eth0` |
| LAN subnet | `192.168.50.0/24` |
| Router / gateway | `192.168.50.1` |
| Inventory container IP | `192.168.50.50` |
| Browser URL | `http://192.168.50.50:8080` |
| macvlan network name (if reusing one) | `inventory-lan` |

Discover the real interface and route:

```bash
ip -br addr
ip route show default
ip route get 192.168.50.50
docker network ls
```

Replace the last IP with the intended address. Confirm the subnet, gateway,
and interface on the router and host. The actual parent interface may be named
`eth0`, `enp2s0`, `bond0`, or something else. A failed ping alone does not
establish that an address is free: check DHCP leases, static allocations, and
existing Docker networks, and exclude the chosen IP from dynamic assignment.

### Configuration file

The included `.env.example` and three Compose files use the following portable configuration. Older source bundles hard-code a LAN IP in their Compose file; replace
that older file with the appropriate example below **for fresh deployments**.
Existing deployments should retain their working network and volume names.

The supplied `.env.example` contains:

```dotenv
# Example only — replace these with the actual LAN settings.
LAN_PARENT=eth0
LAN_SUBNET=192.168.50.0/24
LAN_GATEWAY=192.168.50.1
LAN_IP=192.168.50.50

# Used only with an existing external macvlan network.
LAN_NETWORK=inventory-lan

# Used only with ordinary Docker bridge networking.
HOST_LAN_IP=192.168.50.10

# Additional browser-compatible listener (empty = disabled).
# TCP port 6669 remains enabled.
BROWSER_PORT=8080

# 0 for HTTP; 1 only when browser access is exclusively HTTPS.
COOKIE_SECURE=0
```

Then create the local file and adjust the values:

```bash
cp .env.example .env
chmod 600 .env
nano .env
```

Do not commit the real `.env` file.

### Option A — Create a dedicated macvlan network with Compose

Use this option if there is not already a suitable macvlan network on the host.
The container has its own LAN IP and listens directly on that address.
The included default `compose.yaml` is ready for this option:

```yaml
services:
  inventory:
    build: .
    container_name: apple-inventory
    restart: unless-stopped
    environment:
      INVENTORY_DATA_DIR: /data
      BROWSER_PORT: "${BROWSER_PORT-8080}"
      COOKIE_SECURE: "${COOKIE_SECURE:-0}"
    volumes:
      - inventory_data:/data
    networks:
      inventory_lan:
        ipv4_address: "${LAN_IP:?Set LAN_IP in .env}"
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request; urllib.request.urlopen('http://127.0.0.1:6669/health', timeout=3).close()"
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s

volumes:
  inventory_data:

networks:
  inventory_lan:
    driver: macvlan
    driver_opts:
      parent: "${LAN_PARENT:?Set LAN_PARENT in .env}"
    ipam:
      config:
        - subnet: "${LAN_SUBNET:?Set LAN_SUBNET in .env}"
          gateway: "${LAN_GATEWAY:?Set LAN_GATEWAY in .env}"
```

There is intentionally no `ports:` section. Other LAN computers reach the
container directly, so host port publishing is unnecessary. The app is
reachable on the LAN without reserving those ports on the Docker host itself.

### Option B — Reuse an existing macvlan network (recommended when available)

If other containers already share a properly configured macvlan network on the
LAN, inspect that network rather than creating a second overlapping network.

```bash
docker network ls
docker network inspect inventory-lan
```

Substitute its actual name. Confirm that:

- The driver is `macvlan`.
- Its parent interface is the correct LAN interface.
- The configured subnet and gateway match your LAN.
- The desired static IP is within the subnet and unused by any LAN device or
  existing container.
- The router will not allocate that IP dynamically.

Set `LAN_NETWORK` in your local `.env` to the existing network's exact name.
For a new deployment, activate the included alternative configuration:

```bash
cp compose.external.yaml compose.yaml
```

If configuring manually, keep the service, volume, and other settings from
Option A, but replace the entire final top-level `networks:` section with:

```yaml
networks:
  inventory_lan:
    external: true
    name: "${LAN_NETWORK:?Set LAN_NETWORK in .env}"
```

Do not retain the `driver`, `driver_opts`, or `ipam` keys in this section.
Compose references the existing network but does not create or delete it.
The service-level `ipv4_address` remains configured through `LAN_IP` in
`.env`.

### Option C — Ordinary Docker bridge networking (no independent LAN IP)

Use this alternative if macvlan is not supported, or if an independent container
IP is unnecessary. The app is available on the Docker host's LAN address
instead.

For a new deployment, activate the included bridge configuration:

```bash
cp compose.bridge.yaml compose.yaml
```

If configuring manually starting from Option A, remove the service-level
`networks:` block and the entire top-level `networks:` block. Add this under
`services.inventory`:

```yaml
    ports:
      - "${HOST_LAN_IP:?Set HOST_LAN_IP in .env}:8080:8080"
      - "${HOST_LAN_IP:?Set HOST_LAN_IP in .env}:6669:6669"
```

Set `HOST_LAN_IP` in `.env` to the host's real LAN IP and keep
`BROWSER_PORT=8080`. Choose different host-side ports if already in use.
This option does **not** give the container its own LAN address. Verify host
firewall rules and avoid exposing the application publicly.

### Important macvlan behavior

A Linux Docker host generally cannot access its own macvlan child directly
through the parent interface. This is expected even when the container is
healthy. Test using another LAN computer, or the container's local health
endpoint. Host-based monitoring and reverse proxies may require a separate
bridge network, another LAN host, or a deliberately configured macvlan host
interface. Do not change host routes without planning this topology.

## 3. Build and start the container

From the project root:

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose logs --tail=50 inventory
```

The first build may take a few minutes. Wait for `apple-inventory` to become
**healthy**. The image installs the Python dependencies (including Pillow),
then copies the app, model lookup and photo support modules, offline catalog,
templates, and static files into `/app`. On first startup, the application
initializes its database and session-signing key under `/data`. No separate
host-side Python installation is needed for the container.

If using Portainer, deploy on the Docker host and monitor the service from
Portainer, or use a Git-repository Stack workflow that provides the full build
context. Pasting only the Compose YAML into a Stack is not sufficient for a
local `build: .` deployment unless the source files are also available in
its build context.

Useful commands:

```bash
docker compose logs -f inventory
docker compose restart inventory
docker compose stop inventory
docker compose start inventory
```

Press Ctrl-C to exit log-follow mode; it does not stop the container.

## 4. Create an administrator

The application has no preconfigured password. For a new database, run:

```bash
docker compose exec inventory flask --app app init-admin
```

Supply a username (or accept the generic default `admin`) and a strong,
unique password. The password is entered interactively and is not echoed.
It must be 12–256 characters long. The application stores a password hash,
not plaintext credentials.

Open the browser URL from another LAN device:

```text
http://192.168.50.50:8080
```

Substitute your configured IP (or Docker host IP with Option C). Sign in using
the newly created account.

The **Account** page allows password changes. If a password is lost, the
trusted Docker host operator may replace the credentials:

```bash
docker compose exec inventory flask --app app init-admin --reset
```

This invalidates existing authenticated sessions and clears failed-login
attempts. Only run a reset deliberately; do not repeat account initialization
after an ordinary rebuild or upgrade.

## 5. Verify the installation

Check the status and address on the Docker host:

```bash
docker compose ps
docker inspect apple-inventory \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
docker compose exec -T inventory python -c \
  "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:6669/health', timeout=3).read().decode())"
```

From **another LAN device**, test both listeners (replace the example IP):

```bash
curl -fsS http://192.168.50.50:6669/health
curl -fsS http://192.168.50.50:8080/health
```

Both should return:

```json
{"status":"ok"}
```

The second check assumes `BROWSER_PORT=8080`. Changing that setting changes
the second listener; setting it to an empty value disables that listener.

A successful health check verifies that the app is responding and can query its
database. It does not prove that a particular browser can reach the container.

### First-use verification checklist

- [ ] The container reports healthy.
- [ ] The browser displays the sign-in page.
- [ ] The administrator can sign in.
- [ ] A test device can be added, edited, and located using search.
- [ ] Looking up `A1427` returns Apple TV (3rd generation) and its known base specifications.
- [ ] Looking up `A1425` selects the Late 2012 Retina MacBook Pro and offers the Early 2013 alternative.
- [ ] Suggested specifications can be edited before saving.
- [ ] An image preview appears when stock images are available; an unavailable image falls back gracefully.
- [ ] Upload a synthetic test photo, select its cover, add another photo, and remove it.
- [ ] Disabling stock images in Account leaves personal photos accessible.
- [ ] Functional status changes appear in the dashboard.
- [ ] A restoration activity can be added to a device.
- [ ] The appearance selector changes the interface and persists after reload.
- [ ] Both CSV export buttons work.
- [ ] A test backup can be created, copied off the host, and verified.
- [ ] Records survive a container restart.

Use synthetic test records; remove them before populating a real collection.

## Using the application

### Automatic model specifications and smart defaults

1. Sign in and select **Add device**.
2. In **Apple model lookup**, enter a model number (for example, `A1425`),
   a vintage M-number, hardware identifier, model name, or supported EMC/part
   number.
3. For an exact match on a new-device form, the app automatically selects the
   earliest known matching release. Ties prefer the lowest known CPU clock
   speed. All other matching revisions remain selectable with **Fill reference
   specs**. Partial searches return suggestions but do not auto-fill.
4. Review and edit the suggested device fields, add actual unit-specific
   information, and optionally upload a photo.
5. Select **Add device** to save.

Lookup is case-insensitive. Leaving the normal Model number field after
typing a new number can also trigger a lookup.

#### How smart defaults are chosen

- A sourced base configuration and an exact known part-number configuration
  take precedence over estimates.
- When no sourced default is known, the lowest numeric listed RAM/storage
  capacity or comparable CPU clock speed is suggested. When choices cannot
  be numerically compared, the first listed option is used.
- EMC uses an exact matching EMC, a known reference EMC, or the first listed
  alternative when several are known. Alternatives are kept available in the
  form, and estimated values are marked for review.
- Shipping OS is suggested on **new devices only**, where a known value is
  available. This is not a statement of the OS actually installed.
- Unknown fields without catalog values remain blank. Regional and specific
  part numbers are not guessed. All form fields remain editable.

These are reference configurations, not a hardware scan. Verify processor
model/speed, RAM, storage, EMC, OS, and other actual specifications before
saving. A model match cannot establish a private serial number, repair
condition, installed upgrades, physical location, or ownership.

#### Example: MacBook Pro A1425

The exact number `A1425` is shared by two cataloged revisions. The new form
automatically selects the older Late 2012 reference configuration.

| Field | Suggested default |
| --- | --- |
| Device name | MacBook Pro (Retina, 13-inch, Late 2012) |
| Category | Mac |
| Model number | A1425 |
| Model identifier | MacBookPro10,2 |
| Model year | 2012 |
| Processor | Intel Core i5 (2.5 GHz) |
| Memory | 8 GB |
| Storage | 128 GB SSD |
| EMC number | 2557 |
| Original shipping OS | OS X 10.8.2 Mountain Lion |
| Finish | Silver |

Select the Early 2013 result instead, or search for `EMC 2672`, if that is
the device you own. Its reference configuration is 2.6 GHz Core i5, 8 GB RAM,
and 256 GB SSD.

Other examples include A1502 (13-inch Retina, 2013–2015) and A1398 (15-inch
Retina, 2012–2015). All their cataloged revisions have supplemental reference
configurations. Several vintage families also have supplemental data, such
as M8407 / PowerBook3,3 at 550 MHz and 667 MHz.

#### Example: Apple TV A1427

Enter `A1427` to find Apple TV (3rd generation). The catalog proposes
AppleTV3,1, model year 2012, Apple A5 (single-core, 1.0 GHz), 512 MB RAM,
8 GB flash, Black finish, and EMC 2528. A1469 is a separate revision.
Check the part number and actual installed software manually if unknown.

#### Edit an existing device

Open a device's detail page and choose **Edit device**. Existing records do
not auto-select or overwrite hardware on lookup. Use **Fill reference specs**
to preserve manually entered nonempty fields; a previously auto-filled
value in that form may be updated when another candidate is selected.
Use **Replace known specs** only deliberately: the button requires confirmation.
Neither option overwrites a private serial number, recorded installed OS,
restoration history, location, functional status, or personal photos.

Changes are persisted only when the form is saved.

### Device record fields

| Group | Fields |
| --- | --- |
| Identity | Device name, category, model number, model identifier, part number, EMC number, serial number, model year, finish/color |
| Hardware & software | Processor, memory, storage, installed operating system |
| Collection | Physical condition, collection status, functional status, location, inventory tag, acquired date, notes |
| Catalog and record metadata | Selected catalog reference, creation and modification timestamps |
| Personal photos | Up to 12 normalized images and thumbnails per device, optional captions, cover selection, upload timestamps |

Only a name and valid category/status selections are essential to create a
record; model lookup is optional. Multiple physical units of the same model
can be recorded separately. An inventory tag and serial number can help
distinguish them.

### Device photos and stock references

Reference images appear on the Add/Edit Device form, in the inventory table,
and on the device detail page. Your personal cover photo takes precedence over
the online stock thumbnail in the inventory. The gallery distinguishes
personal uploaded photographs from the model reference.

#### Add and manage personal photos

1. On **Add device** or **Edit device**, find **Device photos**, choose a
   supported image, and optionally enter a caption. Save the device to
   attach the selected image.
2. Alternatively, open a saved device's detail page and use **+ Add photo**
   in the Device photos panel. Add one image at a time.
3. Select **Use as cover** on a gallery image to make it the thumbnail
   in the inventory table. The first uploaded photo is the initial cover.
4. Click a photo to open its larger version. Use **Remove** to delete an
   image, confirming the action.
5. If the cover is removed, the oldest remaining personal photo becomes the
   cover. If no personal photos remain, the app falls back to the stock
   reference or a neutral placeholder.

Caption examples include Before restoration, After restoration, Board repair,
or Original packaging. The gallery belongs to the device; photos are not
separate attachments to individual restoration timeline events.

| Upload setting | Limit or behavior |
| --- | --- |
| Photos per device | 12 |
| Supported formats | JPEG, PNG, WebP still images |
| Maximum input size | 10 MiB per photo |
| Maximum dimensions | 25 megapixels |
| Stored larger image | JPEG, up to 1,800 px on longest side |
| Stored thumbnail | JPEG, up to 320 px on longest side |
| Caption | Optional, up to 160 characters |
| Metadata | EXIF orientation applied; original metadata, including GPS, removed |
| Storage | SQLite BLOBs on the persistent `/data` volume |
| Access | Authenticated same-origin routes; CSRF-protected photo changes |
| Backups | Included in the existing online SQLite backup |

The app decodes and normalizes uploaded images rather than storing the
original file. Keep full-resolution originals separately. Convert HEIC or
other unsupported formats to JPEG/PNG before uploading. Animated images
are unsupported. If the form returns validation errors, select the file
again before submitting.

#### Stock images and offline use

The offline catalog retains public AppleDB image keys and finish mappings.
When stock images are enabled, the browser loads a small reference image
from [AppleDB's documented image service](https://github.com/littlebyteorg/apple-device-images)
at `https://img.appledb.dev`. Requests are made only as needed by the
browser, not by the application server. A reference may depict a related
revision or finish, and image keys do not guarantee that a photo exists for
every model. Missing images or connection failures display a placeholder.
Stock-image files are neither bundled with the source nor stored in SQLite.

To use the app without any online stock-image requests:

1. Open **Account**.
2. Locate **Stock reference images**.
3. Uncheck **Show online stock images**.

This setting is saved in the current browser's local storage (not per device
or server account). Personal photos still appear. With JavaScript disabled,
online references are not loaded; manual device editing, uploading, gallery
controls, and authentication remain available.

Stock requests expose the catalog image identifier/finish and the browser's
normal network IP to the external service. The app uses a no-referrer policy
and does not include saved serials, notes, locations, or your uploaded images
in those requests. A private/offline deployment can disable this preference
on each browser. Images remain subject to the rights of their respective
owners.

### Functional status and collection status

These two fields serve different purposes.

| Color | Functional status | Meaning |
| --- | --- | --- |
| 🟢 Green | Functional | Device is working. |
| 🟡 Yellow | In repair | Repair, diagnosis, or restoration is in progress. |
| 🔴 Red | For parts / not repairable | Donor unit or unrecoverable device. |
| ⚪ Gray | Untested | Working condition has not yet been established. |

**Collection status** describes how a device is managed: In use, In storage,
For repair, For parts, For sale, Sold, or Retired. A device can be functional
while in storage, for example. Physical condition is tracked separately.

The dashboard provides total-device and functional-status counts. Use category
tabs, text search, the collection and functional status filters, and sort
options to locate records. Search covers names, identifiers, serial numbers,
locations, notes, and other selected fields. Results are paginated.

### Record restoration history

1. Open a device's detail page.
2. In **Restoration history**, select **Log activity**.
3. Enter the date, activity type, summary, work performed/findings, and any
   parts or materials used.
4. Optionally record the functional status after the activity.
5. Check **Update device's current functional status to the selected status**
   only if that activity establishes the device's current condition.
6. Save the entry.

Supported activity types: inspection/diagnosis, repair, maintenance/cleaning,
upgrade, restoration, testing, software/OS, and other.

Example (illustrative):

| Field | Value |
| --- | --- |
| Activity type | Maintenance / cleaning |
| Summary | Cleaned enclosure and inspected connectors |
| Findings | No visible damage; operational testing pending |
| Functional status after activity | Untested |

Historical entries can be edited or deleted. Editing or deleting an older entry
does not retroactively change a device's current functional status; use the
device's Edit page for that. Deleting a device also deletes its associated
restoration entries and personal photos from the live inventory. Review the
confirmation carefully; old backup copies may still contain those records.

### Switch between Light Aqua and Dark Aqua

In the main navigation bar or on the sign-in page, open **Appearance** and choose:

- **Light Aqua** — default light silver surfaces, subtle pinstripes, and glossy
  blue controls.
- **Dark Aqua** — a dedicated graphite and steel-blue palette with matching
  glossy controls and status indicators.

The change is immediate. The preference is stored in browser local storage
and persists across reloads, sign-in, and sign-out. It is specific to the
browser and website origin (scheme, host, and port), not the administrator
account. Tabs using the same origin synchronize their selection. Clearing
browser storage returns the site to the default Light Aqua.

Disable any forced dark-mode browser extension for this website so that the
native color palette is not altered. If browser storage is unavailable, the
switch still works for the current page, but the selection may not persist.

### Export collection data

From the inventory dashboard:

- **Export devices** downloads `apple-inventory.csv`.
- **Export restoration** downloads `apple-restoration-history.csv`.

Exports include the entire relevant dataset, not just the filtered rows on
screen. Restoration CSV entries include device IDs and names for reference.
The CSV output neutralizes common spreadsheet formula-injection prefixes.
CSV exports contain inventory and restoration metadata, not photo bytes.
Use a SQLite database backup to include the gallery.

CSV files are useful for reporting, spreadsheets, and data portability, but
they are not full backups or an automatic import/restore mechanism. Use the
SQLite backup procedure for complete recovery.

## Persistent storage and backups

The named volume `inventory_data` is mounted at `/data` inside the container.
Docker normally prefixes its physical volume name with the Compose project
name.

| Path inside container | Purpose |
| --- | --- |
| `/data/inventory.sqlite3` | Devices, restoration entries, personal photo and thumbnail BLOBs, admin password hash, and application tables |
| `/data/inventory.sqlite3-wal` / `-shm` | SQLite runtime sidecar files (may appear during operation) |
| `/data/session.key` | Random private session-signing key |

Rebuilds, restarts, and container recreation retain data when the existing
named volume is reused. Changing the Compose project name or source-directory
name can cause Compose to select a different volume.

> [!CAUTION]
> Never run `docker compose down -v` or remove the inventory volume unless
> you intend to permanently delete the inventory and administrator account.

### Create a consistent online SQLite backup

The application has an online backup command that includes committed changes
from SQLite's WAL. Never simply copy the live database file while the app is
running. Run from the project directory:

```bash
(
    set -e
    umask 077

    BACKUP_DIR="$HOME/apple-inventory-backups"
    STAMP="$(date +%Y%m%d-%H%M%S)"
    FILE="inventory-${STAMP}.sqlite3"

    mkdir -p "$BACKUP_DIR"
    chmod 700 "$BACKUP_DIR"

    docker compose exec -T inventory flask --app app backup "/data/$FILE"
    docker compose cp "inventory:/data/$FILE" "$BACKUP_DIR/$FILE"
    chmod 600 "$BACKUP_DIR/$FILE"
    test -s "$BACKUP_DIR/$FILE"

    docker compose exec -T inventory rm "/data/$FILE"

    printf 'Backup saved: %s\n' "$BACKUP_DIR/$FILE"
)
```

The backup is stored outside the Git repository. Copy it to protected,
independent backup storage and keep a retention policy appropriate to the
collection. The database contains sensitive device information, a password hash, and
personal photos. Protect backups accordingly and allow sufficient disk
space for both live data and backup copies. Photo removal from the live
database does not remove the image from older backups.

For a local integrity check, substitute the actual backup filename and use
host Python 3:

```bash
python3 - "$HOME/apple-inventory-backups/inventory-YYYYMMDD-HHMMSS.sqlite3" <<'PY'
import pathlib
import sqlite3
import sys

path = pathlib.Path(sys.argv[1]).resolve(strict=True)
with sqlite3.connect(path.as_uri() + "?mode=ro", uri=True) as db:
    assert db.execute("PRAGMA integrity_check").fetchall() == [("ok",)]
    assert not db.execute("PRAGMA foreign_key_check").fetchall()
    print("SQLite integrity and foreign-key checks passed.")
PY
```

A database backup includes the administrator account, all collection records,
restoration history and personal photos, but not the session key, source
files, Compose/network settings, or browser preferences (theme and stock
images). Back up deployment configuration separately and
securely. A new session key can be generated on startup, so keeping it is
not required for database recovery.

## Restore from a backup

This procedure replaces the database with a verified SQLite backup while the
application is stopped. **All changes after the selected backup will be lost.**
Create a separate current backup first if the running database is accessible.
For a migration to a new host, deploy the same compatible source version and
start the service once to create its volume, then restore the backup before
adding records.

Run commands from the existing project directory. Identify the exact volume
and image from the actual container, so the restore does not guess the
Compose-generated volume name.

```bash
BACKUP="$HOME/apple-inventory-backups/inventory-YYYYMMDD-HHMMSS.sqlite3"

test -s "$BACKUP"
docker compose ps

VOLUME="$(docker inspect apple-inventory \
  --format '{{range .Mounts}}{{if eq .Destination "/data"}}{{.Name}}{{end}}{{end}}')"
IMAGE="$(docker inspect apple-inventory --format '{{.Image}}')"

printf 'Destination volume: %s\nImage: %s\n' "$VOLUME" "$IMAGE"
```

Confirm both values and the backup path. The following procedure is for the
default **named volume** deployment, not an arbitrary host bind mount.
Ensure no other container uses the database volume. It creates a temporary
file in the volume, verifies that file, replaces the database while the app
is stopped, and removes the old signing key to invalidate sessions. The
application will generate a new key on restart.

```bash
(
    set -e
    test -s "$BACKUP"
    test -n "$VOLUME"
    test -n "$IMAGE"
    docker volume inspect "$VOLUME" >/dev/null

    docker compose stop inventory

    docker run --rm -i --network none \
      --user 10001:10001 \
      --read-only --cap-drop ALL \
      --security-opt no-new-privileges:true \
      --mount "type=volume,source=$VOLUME,target=/data" \
      --entrypoint python "$IMAGE" -c '
import os
import pathlib
import shutil
import sqlite3
import sys
import tempfile
from contextlib import closing

data = pathlib.Path("/data")
os.umask(0o077)
with tempfile.NamedTemporaryFile(dir=data, suffix=".sqlite3", delete=False) as f:
    temp = pathlib.Path(f.name)
    shutil.copyfileobj(sys.stdin.buffer, f)
try:
    with closing(sqlite3.connect(temp)) as db:
        if db.execute("PRAGMA integrity_check").fetchall() != [("ok",)]:
            raise RuntimeError("Backup failed integrity check")
        if db.execute("PRAGMA foreign_key_check").fetchall():
            raise RuntimeError("Backup failed foreign-key check")
        tables = {r[0] for r in db.execute(
            "SELECT name FROM sqlite_master WHERE type = ?", ("table",))}
        if not {"users", "devices"}.issubset(tables):
            raise RuntimeError("Not an Apple Inventory database")
        # Normalize the verified staged copy to a standalone database file.
        if db.execute("PRAGMA journal_mode=DELETE").fetchone()[0] != "delete":
            raise RuntimeError("Could not normalize the staged database")
    # No app process may be using this database at this point.
    for name in ("inventory.sqlite3-wal", "inventory.sqlite3-shm"):
        (data / name).unlink(missing_ok=True)
    os.replace(temp, data / "inventory.sqlite3")
    (data / "session.key").unlink(missing_ok=True)
    print("Database restored. Existing sessions invalidated.")
finally:
    temp.unlink(missing_ok=True)
    for suffix in ("-wal", "-shm", "-journal"):
        pathlib.Path(str(temp) + suffix).unlink(missing_ok=True)
' < "$BACKUP"

    docker compose start inventory
    docker compose ps
    docker compose logs --tail=50 inventory
)
```

Afterward, verify health, sign in with the credentials from the restored
backup, and check device records, restoration history, and personal photos. If a restore command
fails, investigate while the container is stopped instead of deleting the
volume. The one-off recovery container uses the existing local app image,
the same UID/GID, and no network access.

## Updates and migration

### Back up before an update

Create a dated SQLite backup using the online backup procedure above. Also
save a copy of the working source tree and private Compose configuration in
a protected directory outside the repository. From the project folder:

```bash
(
    set -e
    umask 077
    mkdir -p "$HOME/apple-inventory-backups"
    STAMP="$(date +%Y%m%d-%H%M%S)"
    cp -a "$PWD" "$HOME/apple-inventory-backups/source-$STAMP"
)
```

This source copy is not a substitute for a database backup.

### Update a deployed instance

1. Review the new files and any migration notes.
2. Keep the existing project location, Compose project name, `.env`, macvlan
   network and persistent volume intact.
3. Apply the updated application files, or pull the appropriate revision of a
   trusted Git repository, resolving local configuration changes first.
4. Build and recreate the service:

   ```bash
   docker compose config --quiet
   docker compose build inventory
   docker compose up -d --no-deps inventory
   docker compose ps
   docker compose logs --tail=50 inventory
   ```

5. Wait for health, sign in, and verify device records, smart lookup,
   restoration history, galleries, and appearance. Hard-refresh the browser if old assets are cached.

Do not initialize a new administrator merely because an update was installed.

### Migrate an older installation

The current merged source contains the v1.1, Aqua selector, smart defaults,
and photo updates. If upgrading from a complete source package or updated
repository, extract or clone it **into a separate staging directory**.
Back up the running database and deployment source first. Copy only the
reviewed application source and assets into the existing project:
`Dockerfile`, `app.py`, `model_catalog.py`, `photo_support.py`,
`gunicorn.conf.py`, `requirements.txt`, `catalog/`, `scripts/`,
`templates/`, `static/`, and optionally tests/documentation. Preserve the
live `compose.yaml`, `.env`, project name, and persistent volume. Do not
unzip an entire older or new source bundle over a working deployment.

For deployments originally installed using separate archives, apply only
the missing patches in this order:

| Order | Archive | Purpose |
| --- | --- | --- |
| 1 | `apple-device-inventory-v1.1-upgrade.zip` | Adds catalog lookup, functional statuses and restoration history. |
| 2 | `apple-device-inventory-aqua-switcher.zip` | Adds Light Aqua and Dark Aqua with browser preference. |
| 3 | `apple-device-inventory-github-link.zip` | Adds public GitHub project link in the templates. |
| 4 | `apple-device-inventory-smart-defaults-upgrade.zip` | Includes previous base-specs changes, improved catalog and smart default selection. |
| 5 | `apple-device-inventory-photos-upgrade.zip` | Adds galleries, online reference thumbnails, photo storage and Pillow. |

Do not reinstall an older patch over newer files. The smart-defaults package
supersedes the earlier base-specs-only archive. Apply the GitHub link patch
before the photos update, because the later base template retains the link
and adds photo CSS/JS. The Aqua switcher supersedes the older CSS-only theme.

Example: for an existing deployment that has already installed v1.1, Aqua,
and the GitHub link but not Smart Defaults or Photos, with both ZIPs stored
in the project's parent directory:

```bash
(
    set -e
    umask 077
    STAMP="$(date +%Y%m%d-%H%M%S)"
    BACKUP="$HOME/apple-inventory-backups/upgrade-$STAMP"
    mkdir -p "$BACKUP"

    docker compose exec -T inventory flask --app app backup "/data/pre-upgrade-$STAMP.sqlite3"
    docker compose cp "inventory:/data/pre-upgrade-$STAMP.sqlite3" "$BACKUP/"
    cp -a "$PWD" "$BACKUP/source"

    unzip -o ../apple-device-inventory-smart-defaults-upgrade.zip
    unzip -o ../apple-device-inventory-photos-upgrade.zip

    test -s catalog/base_specs.json
    test -s photo_support.py
    test -s static/photos.js
    grep -q 'device_photos' app.py

    docker compose config --quiet
    docker compose build inventory
    docker compose up -d --no-deps inventory
    docker compose ps
)
```

If Smart Defaults is already installed, omit its extraction step and apply
only the Photos archive. Adjust archive paths to their actual locations.
For fresh deployments from the latest merged repository, skip all of this.

#### Database migration behavior

The v1.1 migration runs automatically and preserves existing device records
and the administrator. It adds catalog reference, EMC, and functional status
fields along with restoration entries. Devices previously marked For repair
or For parts receive the corresponding functional status; other existing rows
default to Untested. The Aqua selector and Smart Defaults do not require an
additional schema change.

The Photos upgrade creates a new `device_photos` table with image/thumbnail
data and a per-device cover selection. It uses existing device IDs and
foreign-key rules; deleting a device removes its associated photos and
restoration entries. Startup creates the table if absent, leaving existing
inventory records and accounts intact. Existing devices can display stock
references without adding photos.

For more detailed patch instructions, see [Smart Defaults upgrade](README-BASE-SPECS.md)
and [Photos upgrade](README-PHOTOS.md).

### Rollback

For a frontend-only update, restore the previous source files and rebuild the
container without touching the database. For a version that migrates the
database, restore the previous source and its matching backup if necessary.
Before rolling back, preserve the current state separately so newly added
records, restoration events, and photos are not lost accidentally. Never delete the
volume to solve an update problem.

## Security and privacy

This application is designed primarily for a trusted private LAN and a single
administrator. It provides:

- Password hashing using Werkzeug's default scrypt implementation.
- Signed, HTTP-only session cookies with SameSite=Lax; 12-hour session
  lifetime and session invalidation on credential changes.
- CSRF protection for POST forms.
- Failed-login limiting (five failed attempts per client IP within a
  ten-minute rolling window).
- Authentication for inventory pages, model lookups, personal image routes,
  gallery management, and CSV downloads.
- Validated JPEG/PNG/WebP decoding, upload byte/pixel limits, normalized JPEG
  output, metadata stripping, and per-device photo limits. Original upload
  files are not served directly.
- Parameterized SQLite queries, HTML template escaping, and a restrictive
  Content Security Policy. Image requests permit same-origin images, previews,
  and the single AppleDB reference host; there is no arbitrary remote-URL
  upload or server-side stock image fetch.
- A minimal unauthenticated `/health` endpoint that returns status only.
- Non-root container execution, dropped Linux capabilities, and a read-only
  root filesystem.
- Gunicorn access logging without URL query strings.

These safeguards are not a substitute for a considered network security setup.
HTTP traffic is not encrypted, even on a private LAN. Do not forward the app's
ports directly to the internet.

### HTTPS

For remote access prefer a trusted VPN, or a properly configured HTTPS reverse
proxy on a trusted network. Use a valid certificate and standard HTTPS port
443 where possible. Set `COOKIE_SECURE=1` **only** when all browser access uses
HTTPS. Plain HTTP access with secure cookies enabled can cause a login loop.
The app itself does not terminate TLS.

When using macvlan, plan how the reverse proxy reaches the container. A proxy
on the same host may encounter macvlan isolation; one on another reachable LAN
host or an appropriately configured separate network can avoid it.

Gunicorn is configured not to trust forwarded client addresses by default.
Behind a reverse proxy, the app's per-IP rate limit may therefore apply to the
proxy address shared by its clients. Configure and validate any proxy-specific
security changes carefully.

### Private collection information

Never publish real serial numbers, asset tags, storage locations, acquisition
records, account details, personal photographs, logs, backups, or session
keys. CSV exports and SQLite backups are private even if source code is public.
Photo captions and visible photo content can still disclose information even
after the original metadata is removed. Review images and exports before
sharing. Online stock requests are optional and browser-side; see
[Stock images and offline use](#stock-images-and-offline-use) for privacy
details.

## Troubleshooting

| Symptom | Likely cause / resolution |
| --- | --- |
| `docker: unknown command: docker compose` | Install the compatible Compose v2 package; verify `docker compose version`. |
| Compose cannot find a file | Run from the folder containing `compose.yaml` and `Dockerfile`. Check exact archive extraction paths. |
| Build warns that Bake is configured but buildx is not installed | If the build completes, the warning was nonfatal. If the build fails, install compatible Buildx support or use `COMPOSE_BAKE=false docker compose build inventory`. |
| Macvlan IP is already allocated / overlapping subnet | Inspect existing Docker networks and use the existing external network when suitable. Reserve a different unused static IP if necessary. Do not delete unrelated networks. |
| Container healthy, but Docker host cannot reach its IP | Normal macvlan host isolation; test from another LAN computer. |
| Container healthy, but no other LAN client can reach it | Check parent interface, VLAN, IP conflict, gateway/subnet, firewall, Wi-Fi or switch restrictions on multiple MAC addresses. |
| Browser refuses port 6669 | Use `http://<CONTAINER-IP>:8080` or the configured browser-compatible listener. Use curl to test 6669. |
| `/favicon.ico` or Apple touch icon is 404 | The app does not ship those icons; a successful page load is unaffected. |
| Setup required / cannot sign in | Run the interactive administrator initialization for a new database; use the reset command only for credential recovery. |
| Login redirects back to sign-in | Verify `COOKIE_SECURE=0` when using HTTP, cookies are allowed, and the same host/port is used. |
| Too many failed login attempts | Wait ten minutes without further failed attempts, then use the correct credentials. |
| Application unhealthy or build fails | Review `docker compose logs --tail=100 inventory` and build output; verify `catalog/models.json` and the correct Dockerfile are present. |
| Database permission denied | Confirm the named volume is mounted at `/data` and writable by UID/GID 10001; do not make it world-writable. |
| Collection appears empty after an upgrade | Inspect volume mapping/project name; the old volume may still exist. Do not initialize or delete data until it is located. |
| Lookup returns no result or incomplete specs | The catalog is offline and varies in coverage; enter known specs manually or try other model identifiers, EMC, or part number. |
| Model lookup picks a different revision | For a new device, the oldest known exact match is chosen. Pick another result with Fill reference specs or search its exact EMC/part number. |
| Stock image shows a placeholder | The model may not have an image; verify browser internet access to `img.appledb.dev` and Account → Stock reference images. A placeholder is expected when images are disabled or unavailable. Personal photos are unaffected. |
| Photo upload is rejected | Use a still JPEG, PNG or WebP ≤ 10 MiB and ≤ 25 megapixels. Convert HEIC/animated images or resize a large file. Select the file again after validation errors. |
| Cannot add another photo | Each device supports 12 personal photos. Remove one before uploading another. |
| Photo upload receives HTTP 413 | The application has a total upload request size limit; a reverse proxy may impose a smaller limit. Resize the photo or configure the proxy for the app's bounded upload requests. |
| Gallery UI missing or image module import fails | Apply the complete photo upgrade, ensure `photo_support.py` is in the Dockerfile COPY list and Pillow is installed from requirements.txt, then rebuild. |
| Theme selector missing / old UI still shown | Ensure the upgrade was extracted into the real build context and the container rebuilt. Hard-refresh the browser. |
| Dark Aqua looks oddly inverted | Disable any external dark-mode extension for this website. |
| Theme preference resets | Browser storage may be disabled or cleared, or the app is being opened using a different origin. |
| Zip file not found | Locate the actual archive using `find` or `ls`; do not assume it is directly in the home directory. |

### Check an upgrade made it into the running container

Check the source files, followed by their counterparts in the built image:

```bash
grep -n 'FUNCTIONAL_STATUSES' app.py
grep -n 'data-theme-selector' templates/base.html
test -s static/theme.js
test -s catalog/base_specs.json
test -s photo_support.py
test -s static/photos.js

docker compose exec -T inventory sh -c '
    grep -n "FUNCTIONAL_STATUSES" /app/app.py
    grep -n "device_photos" /app/app.py
    grep -n "data-theme-selector" /app/templates/base.html
    test -s /app/static/theme.js
    test -s /app/catalog/models.json
    test -s /app/catalog/base_specs.json
    test -s /app/photo_support.py
    test -s /app/static/photos.js
    python -c "import PIL; print(PIL.__version__)"
'
```

If the files are missing locally, reapply the correct upgrade from its actual
path, then rebuild. If the local files are present but the running image still
contains older assets, rebuild explicitly:

```bash
docker compose build --no-cache inventory
docker compose up -d --no-deps --force-recreate inventory
docker compose ps
```

This recreates the service without deleting the named volume.

## Development and verification

The application can also be developed locally without Docker. Use Python 3.12,
and do not use a real inventory database for development tests.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
```

To launch a temporary local development instance:

```bash
export INVENTORY_DATA_DIR="$(mktemp -d)"
export COOKIE_SECURE=0
flask --app app init-admin
flask --app app run --host 127.0.0.1 --port 8080
```

Open `http://127.0.0.1:8080`. This starts Flask's development server, not
the production Docker/Gunicorn service. Stop with Ctrl-C. The temporary data
directory contains development credentials and records; keep it private and
remove it when no longer needed.

### Validation performed

The merged source with the photo upgrade passed **18 Python automated tests**
in the development environment. The suite includes:

- Authentication, CSRF, rate limiting, device CRUD/search and validation.
- CSV output, password change, online backup, and original database migration.
- Model lookup, smart revision selection, actual base specifications,
  estimated alternatives, exact part/EMC selection, stable catalog keys, and
  restoration/status behavior.
- Photo schema migration, upload validation, metadata removal, thumbnail/image
  sizing, login protection, cross-device access, photo limits, caption storage,
  cover selection, deletion, and photo-inclusive database backup.

Browser checks of the earlier theme implementation verified both Aqua palettes,
persistence and responsive layouts. Subsequent browser checks verified smart
defaults, manual overrides, saved-device editing, the gallery and uploads,
the stock image preference, and graceful fallback. The external stock image
renderer was tested with a simulated successful response and simulated
provider failure; live AppleDB image-service reachability was not verified
in the development environment. Availability depends on the external service
and the user's browser/network.

The database recovery script's SQLite logic was also checked against disposable
backup files, with successful restoration and rejection of corrupt or empty
inputs before overwriting the existing database. The Docker wrapper for that
recovery procedure has not been exercised on every deployment platform.

Validate the actual Docker networking, image build, backup/restore, gallery,
online references (if enabled), and firewall rules on the target host using
the first-use checklist. Tests do not establish that every host and every
external reference image will work.

## Catalog maintenance

The included offline catalog contains 1,445 normalized model records based
on an AppleDB device snapshot. Catalog entries include available model-level
hardware facts, configurable options, release dates and image-key/finish
metadata. They never contain collector-specific serial numbers, personal
images or other private inventory information.

A separate curated supplement, `catalog/base_specs.json`, supplies sourced
base/reference configurations and alternate specifications for 41 records.
The bundled snapshot currently has the following coverage; fields may overlap:

| Specification | Model records with suggested values |
| --- | ---: |
| Total catalog entries | 1,445 |
| Curated supplemental configurations | 41 |
| Processor name | 558 |
| Processor with clock speed | 57 |
| Memory | 103 |
| Storage | 103 |
| EMC default | 36 |
| Original shipping OS | 16 |
| Reference image keys | 1,445 (may be shared and not necessarily available) |

An image key does not guarantee an accessible image. The catalog is not
complete or a serial-number-level device specification database.

To extend the reference configurations without editing the application,
use the stable model `key` from `catalog/models.json` as a key in
`catalog/base_specs.json`. Add verified `base_defaults`, sourcing links, and
where available `emc_number`, `factory_os`, processor/RAM/storage/EMC
option lists, or exact `part_defaults`. Use factual, sourced values;
unknown data should remain blank. Keep multiple possible EMC numbers as
options rather than claiming a single verified number. The UI can suggest
one for review.

To update the snapshot, obtain the AppleDB hardware JSON, build a new file,
review the result, and replace the bundled catalog only after checking
compatibility with existing catalog keys. For example, on an internet-enabled
development machine:

```bash
curl --fail --location https://api.appledb.dev/device/main.json \
  --output /tmp/appledb-devices.json

python3 scripts/build_catalog.py \
  /tmp/appledb-devices.json /tmp/apple-inventory-models.json

python3 -m json.tool /tmp/apple-inventory-models.json >/dev/null
```

The new file is staged in `/tmp` for review rather than immediately replacing
the running catalog. Check model coverage, data quality, and keys before
copying it to `catalog/models.json`. Preserve existing keys referenced by
device records and `catalog/base_specs.json` when changing catalogs. The
builder retains the public image-key metadata and the supplement remains
separate; rebuilding the normal catalog does not regenerate the curated
reference configurations. Back up the source and database, rerun
tests, and rebuild the Docker image to load the new catalog. Catalog updates
do not automatically rewrite saved device specifications.

For source and licensing details, see [catalog/README.md](catalog/README.md)
and [catalog/APPLEDB-LICENSE](catalog/APPLEDB-LICENSE).

## Preparing a public GitHub repository

Use the reviewed, merged source with example configuration. The older
GitHub-ready ZIP is a starting point only: apply the later source upgrades
before publishing. Use a clean staging copy, not the live Docker project
or its backup folder. This protects credentials, private inventory data, and network
details.

1. Merge the intended application, Aqua, GitHub link, smart-defaults, and
   photo-gallery files as described in [Prepare the source files](#1-prepare-the-source-files).
   Updating only the documentation does not install the features.
2. Use this document as the root `README.md`. Replace any older
   host-specific instructions. Remove original upgrade instructions that
   contain machine-specific paths or network details, or rewrite them.
3. Include a generic `.env.example` and a parameterized `compose.yaml` from
   the examples above. Never publish the real `.env`.
4. Keep the bundled catalog attribution and license. Decide the project's own
   license before granting any reuse rights.
5. Review all files and Git history for private data before publishing.

### Recommended `.gitignore`

```gitignore
# Local configuration
.env
.env.*
!.env.example
compose.local.yaml
compose.override.yaml

# Databases, private keys, backups and exports
data/
backups/
*-backups/
private-photos/
uploads/
*.sqlite
*.sqlite-*
*.sqlite3
*.sqlite3-*
*.db
*.db-*
session.key
*.key
*.pem
*.csv
*.log

# Local Python and build files
__pycache__/
*.py[cod]
.venv/
venv/
.pytest_cache/
.DS_Store
*.zip
*.tar
*.tar.gz
```

Keep `.dockerignore` too, so local data, configuration, Git history and other
unnecessary material are excluded from the Docker build context. For example:

```dockerignore
.env
.env.*
.git
__pycache__
*.pyc
.venv
venv
data
backups
*-backups
private-photos
uploads
*.sqlite*
*.db*
session.key
*.key
*.pem
*.csv
*.log
*.zip
*.tar*
tests
README.md
```

Ignore rules do not remove files that have already been committed. Audit both
the current tree and repository history; rotate any credential or signing key
that was accidentally made public. Do not rely on a file rename or a later
commit to erase exposed history.

### Publish only reviewed source files

For a new repository initialized in a clean staging directory:

```bash
git init
git add README.md README-BASE-SPECS.md README-PHOTOS.md
git add Dockerfile compose.yaml compose.external.yaml compose.bridge.yaml
git add .env.example .gitignore .dockerignore
git add app.py gunicorn.conf.py model_catalog.py photo_support.py requirements.txt
git add catalog scripts static templates tests

git status --short
git diff --cached --stat
git diff --cached
```

Review the staged files before committing. Add the chosen project license
if one exists. Review files in the staged catalog and all assets, not just the
top-level Markdown file. Ensure directories do not contain personal screenshots
or private data.

Once reviewed, create the repository on GitHub and follow GitHub's instructions
to commit and push using the actual repository URL.

For an existing repository, work in its checked-out source directory (not the
live private deployment). Merge any missing upgrade source files, save this
updated root README, review the differences, and stage only intended files:

```bash
git status --short
git diff -- README.md
git add README.md
# Also stage intended new/changed source files if merging an application upgrade.
git diff --cached --stat
git commit -m "Update documentation for smart defaults and device photos"
git push
```

If the latest features are already in the repository, the README-only commit
is sufficient. Otherwise publish the reviewed source changes as well, using
the explicit source-file list above. Never stage private data or use a blind
`git add .` from the live deployment.

### Privacy checklist before publication

- [ ] No real hostnames, LAN IPs, public addresses, MAC addresses, personal
  usernames, absolute home paths, email addresses, or credentials.
- [ ] No `.env`, private keys, database/volume contents (including stored
  personal photos), backup archives, CSV exports, or runtime logs.
- [ ] No private photo originals, image exports, or gallery screenshots.
  Stock reference URLs and source attribution are fine; do not redistribute
  third-party image files without appropriate permission.
- [ ] No screenshots showing a real collection, signed-in username, address
  bar, device serials, physical location, or browser account information.
- [ ] Example records and screenshots contain synthetic data only.
- [ ] Old README/upgrade notes and Compose files have been checked.
- [ ] Git commit metadata is appropriate for public sharing (use an account
  name and GitHub-provided noreply email if desired).
- [ ] Git history and release assets contain no private historical files.
- [ ] Upstream catalog license and source attribution are intact.

## Limitations

- Single administrator, not a multi-user asset management or MDM service.
- Offline lookup is limited to available catalog data; no per-device
  serial-number lookup, warranty check, or device activation query.
- No automatic discovery of hardware on the network.
- No automatic detection of actual installed upgrades or operating condition.
- CSV export is available; a bulk CSV import workflow is not implemented.
- Personal photo uploads are limited to 12 per device; still JPEG, PNG, and
  WebP only. Images are resized and normalized; originals are not archived.
- No general-purpose file attachments or photos attached directly to
  individual restoration events.
- Stock reference availability and accuracy vary. The browser must be online
  and able to reach AppleDB's image service; model keys can share an image.
  Personal photos and core inventory remain available offline.
- Appearance and online stock-image preferences are stored in the browser,
  not in the server database.
- No built-in HTTPS server; use a suitable reverse proxy or VPN if needed.
- One container with SQLite rather than a multi-instance database architecture.
- macvlan support depends on the physical LAN and host networking configuration.

## Acknowledgments and licensing

The offline model catalog is derived from [AppleDB](https://github.com/littlebyteorg/appledb)
under its MIT license. Retain the supplied
[AppleDB license](catalog/APPLEDB-LICENSE) and
[catalog documentation](catalog/README.md) when redistributing the catalog.
Supplementary factual model specifications are attributed in the catalog,
including Apple's identification resources and other model-reference sources.

Optional stock reference images are loaded via
[AppleDB's device image service](https://github.com/littlebyteorg/apple-device-images).
Images are externally served rather than bundled or redistributed. Their
ownership and any applicable rights remain with the respective holders; the
catalog's MIT license does not automatically license third-party imagery.

The application uses Python, Flask, Gunicorn, Jinja2, Werkzeug, Pillow, and
other dependencies distributed under their respective licenses.

Light Aqua and Dark Aqua are original interface themes inspired by early
desktop web aesthetics. Apple and related product names are used for factual
device identification. This independent project is not affiliated with or
endorsed by Apple Inc.

The catalog's MIT license does not automatically assign that license to the
application itself. Refer to the repository's own license, if supplied, for
application reuse rights.
