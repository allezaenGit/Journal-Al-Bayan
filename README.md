# PT. Al-Bayan Publikasi Nusantara (Al-Bayan Institute) — OJS Platform

**PT. Al-Bayan Publikasi Nusantara (Al-Bayan Institute)** is an Indonesian academic publisher based in Probolinggo, East Java, offering peer-reviewed, open-access journals across Islamic studies, education, and multidisciplinary fields.

- **Official Portal:** [https://albaayaninstitute.org/](https://albaayaninstitute.org/)
- **Platform:** Open Journal Systems (OJS) `3.4.0.8`
- **Theme:** `defaultManuscript` (child theme of OJS `default`)

---

## Published Journals

| No | Journal Title | Focus / Scope | Link |
|---:|---|---|---|
| 1 | **An-Nasyi'in: Jurnal Ilmu Pendidikan** | Educational technology, curriculum, leadership, and Islamic/higher education (biannual: June & December; E-ISSN 3124-9272; indexed in Google Scholar, Garuda, Dimensions, BASE, ROAD) | [annasyiin](https://albaayaninstitute.org/index.php/annasyiin) |
| 2 | **Edu-Islamika: Journal of Education and Islamic Studies** | Research, conceptual studies, and critical perspectives in education and Islamic studies | [edu-islamika](https://albaayaninstitute.org/index.php/edu-islamika) |
| 3 | **Dirasat al-Hadith** | Hadith Sciences | [dirasat](https://albaayaninstitute.org/index.php/dirasat) |
| 4 | **Al-Mashadir** | Quranic Sciences and Tafsir | [al-mashadir](https://albaayaninstitute.org/index.php/al-mashadir) |
| 5 | **Al-Furqon** | Islamic Economics, Management, and Finance | [al-furqon](https://albaayaninstitute.org/index.php/al-furqon) |
| 6 | **Al-Mudabbir** | Islamic Education Management | [almudabbir](https://albaayaninstitute.org/index.php/almudabbir) |
| 7 | **Ar-Raudhah** | Islamic Religious Education | [ar-raudhah](https://albaayaninstitute.org/index.php/ar-raudhah) |
| 8 | **Jirer** | Islamic Religious Education Research | [jirer](https://albaayaninstitute.org/index.php/jirer) |
| 9 | **Al-Kalimantan** | Kajian Keislaman | [alkalimantan](https://albaayaninstitute.org/index.php/alkalimantan) |
| 10 | **Az-Zaida** | Ilmu Multidisiplin | [azzaida](https://albaayaninstitute.org/index.php/azzaida) |
| 11 | **Al-Ulum** | Multidisciplinary Journal of Science | [alulum](https://albaayaninstitute.org/index.php/alulum) |
| 12 | **Falsafa** | Pengabdian Kepada Masyarakat | [falsafa](https://albaayaninstitute.org/index.php/falsafa) |

---

## Repository Structure

- `plugins/themes/defaultManuscript/` — Active journal child theme
- `public/` — Public journal assets (headers, logos, issue covers, custom stylesheets)
- `images/` — Shared publisher & indexing badge images
- `config.TEMPLATE.inc.php` — Base configuration template (copy to `config.inc.php` for deployment)

> **Note:** `config.inc.php`, `ojsdata/`, `OLD_JOURNAL/`, and runtime `cache/` files are excluded via `.gitignore` for security and repository size.

---

## Local Development & Deployment Setup

1. Copy `config.TEMPLATE.inc.php` to `config.inc.php` and configure:
   - `[general]`: `installed = On`, `base_url`, `allowed_hosts`, `time_zone = "Asia/Jakarta"`
   - `[database]`: `driver = mysqli`, `host`, `username`, `password`, `name`
   - `[files]`: `files_dir` pointing to the OJS data directory (`ojsdata` — keep outside webroot or protected with `.htaccess` `Require all denied` in production)
   - `[security]`: `force_ssl = On` and `force_login_ssl = On` for HTTPS production environments
   - `[oai]`: `oai = On`
2. Import the database dump and verify schema compatibility:
   ```bash
   php tools/upgrade.php check
   ```
3. Ensure the `googleScholar` generic plugin is enabled and test article pages for `citation_*` meta tags as well as `index.php/<journal>/oai?verb=Identify`.

---

## Audit & Maintenance

This platform has been thoroughly analyzed, audited, and restored by **[www.websiteku.id](https://www.websiteku.id)** — including clean OJS `3.4.0.8` core reconstruction, security & malware verification, broken `.htaccess` & asset recovery, and Google Scholar indexing readiness.

