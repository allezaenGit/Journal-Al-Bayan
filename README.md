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

## System Requirements

- **PHP:** `8.1` or `8.2` (with extensions: `mysqli`, `mbstring`, `intl`, `xml`, `gd`, `curl`, `zip`, `fileinfo`, `openssl`)
- **Database:** MariaDB `10.4+` or MySQL `8.0+`
- **Web Server:** Apache (`mod_rewrite`, `mod_headers`) or Nginx

---

## Google Scholar & Indexing Readiness

- **Google Scholar Plugin:** Enabled per journal to output standard `citation_*` meta tags (`citation_journal_title`, `citation_author`, `citation_title`, `citation_date`, `citation_volume`, `citation_issue`, `citation_pdf_url`).
- **OAI-PMH:** Enabled (`oai = On`) and accessible at `index.php/<journal_path>/oai?verb=Identify`.
- **Crawler Access:** `robots.txt` permits indexing of public journal pages and PDF galleys while excluding `/cache/`.
- **Sitemap:** Each journal exposes an XML sitemap at `index.php/<journal_path>/sitemap` for Google Search Console submission.

---

## Audit & Maintenance

This platform has been thoroughly analyzed, audited, and restored by **[www.websiteku.id](https://www.websiteku.id)** — covering clean OJS `3.4.0.8` core reconstruction, malware & backdoor verification, `.htaccess` and public asset recovery, environment hardening, and Google Scholar indexing readiness.
