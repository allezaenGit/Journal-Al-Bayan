# PT. Al-Bayan Publikasi Nusantara (Al-Bayan Institute) — OJS Platform

**PT. Al-Bayan Publikasi Nusantara (Al-Bayan Institute)** is an Indonesian academic publisher based in Probolinggo, East Java, publishing peer-reviewed, open-access scholarly journals across Islamic studies, education, economics, and multidisciplinary sciences.

- **Official Portal:** [https://albaayaninstitute.org](https://albaayaninstitute.org)
- **Platform:** Open Journal Systems (OJS) `3.4.0.8`
- **Active Theme:** `defaultManuscript` (child theme of OJS `default`)

---

## Published Journals

| No | Journal Title | Focus & Scope | Journal URL |
|---:|---|---|---|
| 1 | **An-Nasyi'in: Jurnal Ilmu Pendidikan** | Educational technology, curriculum, leadership, and Islamic/higher education *(biannual: June & December; E-ISSN 3124-9272; indexed in Google Scholar, Garuda, Dimensions, BASE, ROAD)* | [`/index.php/annasyiin`](https://albaayaninstitute.org/index.php/annasyiin) |
| 2 | **Edu-Islamika: Journal of Education and Islamic Studies** | Research, conceptual studies, and critical perspectives in education and Islamic studies | [`/index.php/edu-islamika`](https://albaayaninstitute.org/index.php/edu-islamika) |
| 3 | **Dirasat al-Hadith** | Hadith Sciences | [`/index.php/dirasat`](https://albaayaninstitute.org/index.php/dirasat) |
| 4 | **Al-Mashadir** | Quranic Sciences and Tafsir | [`/index.php/al-mashadir`](https://albaayaninstitute.org/index.php/al-mashadir) |
| 5 | **Al-Furqon** | Islamic Economics, Management, and Finance | [`/index.php/al-furqon`](https://albaayaninstitute.org/index.php/al-furqon) |
| 6 | **Al-Mudabbir** | Islamic Education Management | [`/index.php/almudabbir`](https://albaayaninstitute.org/index.php/almudabbir) |
| 7 | **Ar-Raudhah** | Islamic Religious Education | [`/index.php/ar-raudhah`](https://albaayaninstitute.org/index.php/ar-raudhah) |
| 8 | **Jirer** | Islamic Religious Education Research | [`/index.php/jirer`](https://albaayaninstitute.org/index.php/jirer) |
| 9 | **Al-Kalimantan** | Kajian Keislaman | [`/index.php/alkalimantan`](https://albaayaninstitute.org/index.php/alkalimantan) |
| 10 | **Az-Zaida** | Ilmu Multidisiplin | [`/index.php/azzaida`](https://albaayaninstitute.org/index.php/azzaida) |
| 11 | **Al-Ulum** | Multidisciplinary Journal of Science | [`/index.php/alulum`](https://albaayaninstitute.org/index.php/alulum) |
| 12 | **Falsafa** | Pengabdian Kepada Masyarakat | [`/index.php/falsafa`](https://albaayaninstitute.org/index.php/falsafa) |

---

## Repository Structure

```text
.
├── api/                         # OJS REST API endpoints
├── classes/                     # Core application classes
├── controllers/                 # Request controllers & grids
├── dbscripts/                   # Database schema & version metadata
├── images/                      # Publisher & indexing badge assets
├── lib/                         # PKP shared library & vendor dependencies
├── locale/                      # Localization files
├── pages/                       # Frontend & management page handlers
├── plugins/
│   ├── generic/                 # Generic plugins (Google Scholar, OAI, etc.)
│   └── themes/
│       ├── default/             # Base OJS theme
│       └── defaultManuscript/   # Active child theme
├── public/                      # Public journal assets (logos, covers, CSS)
├── templates/                   # Smarty frontend & backend templates
├── tools/                       # CLI administration & upgrade utilities
├── config.TEMPLATE.inc.php      # Configuration template (safe for VCS)
├── .gitignore                   # Excludes secrets, private data, and caches
└── index.php                    # Application entry point
```

### Privacy & Security Exclusions (`.gitignore`)

To protect sensitive credentials, manuscript files, and server-specific settings, the following items are **never committed** to this repository:
- `config.inc.php` — Database credentials, salts, SMTP settings, API/reCAPTCHA keys, and environment paths
- `ojsdata/` — Private submission, review, and galley files
- `OLD_JOURNAL/` — Legacy backups and database dumps
- `cache/` runtime files — Compiled Smarty templates and transient caches

---

## System Requirements

- **PHP:** `8.1` or `8.2` (with extensions: `mysqli`, `mbstring`, `intl`, `xml`, `gd`, `curl`, `zip`, `fileinfo`, `openssl`)
- **Database:** MariaDB `10.4+` or MySQL `8.0+`
- **Web Server:** Apache (`mod_rewrite`, `mod_headers`) or Nginx

---

## Deployment & Configuration Guide

1. **Create Configuration File**
   Copy `config.TEMPLATE.inc.php` to `config.inc.php` and configure the environment using your own server credentials:
   ```ini
   [general]
   installed = On
   base_url = "https://albaayaninstitute.org" ; without trailing slash
   time_zone = "Asia/Jakarta"
   allowed_hosts = '["albaayaninstitute.org", "www.albaayaninstitute.org"]'

   [database]
   driver = mysqli
   host = <DB_HOST>
   username = <DB_USER>
   password = <DB_PASSWORD>
   name = <DB_NAME>

   [files]
   files_dir = "<PATH_TO_PRIVATE_FILES_DIR>" ; recommended outside webroot

   [security]
   force_ssl = On
   force_login_ssl = On
   ```
   > **Important:** Make sure `allowed_hosts` includes your active domain(s); otherwise OJS 3.4 will reject requests with `400 Bad Request`. Keep `files_dir` outside the public webroot (or protected with `Require all denied`).

2. **Verify Code & Database Version**
   ```bash
   php tools/upgrade.php check
   ```
   Confirm both `Code version` and `Database version` report `3.4.0.8`.

3. **Clear Cache (After Migration or Theme Changes)**
   Remove compiled template/data cache files inside `cache/` (preserving `.htaccess` files) or clear them from **Administration → Clear Data Caches / Clear Template Cache**.

---

## Google Scholar & Indexing Readiness

- **Google Scholar Plugin:** Enabled per journal to output standard `citation_*` meta tags (`citation_journal_title`, `citation_author`, `citation_title`, `citation_date`, `citation_volume`, `citation_issue`, `citation_pdf_url`).
- **OAI-PMH:** Enabled (`oai = On`) and accessible at `index.php/<journal_path>/oai?verb=Identify`.
- **Crawler Access:** `robots.txt` permits indexing of public journal pages and PDF galleys while excluding `/cache/`.
- **Sitemap:** Each journal exposes an XML sitemap at `index.php/<journal_path>/sitemap` for Google Search Console submission.

---

## Audit & Maintenance

This platform has been thoroughly analyzed, audited, and restored by **[www.websiteku.id](https://www.websiteku.id)** — covering clean OJS `3.4.0.8` core reconstruction, malware & backdoor verification, `.htaccess` and public asset recovery, environment hardening, and Google Scholar indexing readiness.
