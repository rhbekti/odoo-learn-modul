# Bab 22: Repo & Module Gaya OCA dengan Copier

> **Tahap:** 5 Profesional | **Prasyarat:** Bab 1, 3, 10, 17 | **Estimasi:** ± 2,5 jam | **Versi:** Odoo 18 (catatan Odoo 19)

## Tujuan Belajar

Setelah bab ini kamu bisa:
- Menjelaskan apa yang dibuat oleh `copier copy` dari `oca-addons-repo-template` (sebuah repo addons, bukan module).
- Menjalankan template itu untuk Odoo 18.0 dan menjawab pertanyaannya dengan sadar.
- Membaca struktur repo hasil generate: pre-commit, ruff, pylint-odoo, CI GitHub Actions.
- Membuat module `library_management` di dalam repo itu dengan manifest, folder `readme/`, dan test gaya OCA.
- Menjalankan `pre-commit` sampai bersih, lalu memahami apa yang dilakukan CI.
- Memperbarui repo ketika template berubah (`copier update`).

## 1. Gambaran Besar

Bab 3 membuat module dengan tangan: satu folder, `__manifest__.py`, `__init__.py`. Itu cukup untuk belajar. Di tim atau proyek open source, ada hal lain yang ikut dibutuhkan: format kode seragam, pengecekan manifest otomatis, README yang konsisten, CI, dan terjemahan.

OCA (Odoo Community Association) menyediakan semuanya dalam satu template, [oca-addons-repo-template](https://github.com/OCA/oca-addons-repo-template), yang dipakai lewat [Copier](https://copier.readthedocs.io/).

> **Penting:** template ini membuat **repositori addons** (folder kosong berisi konfigurasi), **bukan module**. Module kamu buat sendiri di dalam repo itu, lalu diperiksa oleh konfigurasi yang dihasilkan template.

Alurnya:

```
copier copy  →  repo addons (konfigurasi)  →  tambah module  →  pre-commit  →  commit/push  →  CI
```

Nama `oca-` di template tidak membatasi pemakaian. Isi `org_slug` dengan organisasimu sendiri dan template tetap bisa dipakai, tetapi README bilang template ini terikat erat dengan aturan OCA. Beberapa bagian (misalnya badge Runboat dan Weblate) hanya aktif untuk `org_slug` bernilai `OCA`.

## 2. Menyiapkan Alat

Kebutuhan di mesin host (bukan di dalam container Odoo):

| Alat | Fungsi |
|------|--------|
| Python 3.10+ | Menjalankan Copier dan pre-commit |
| `pipx` | Memasang alat Python secara terisolasi |
| `git` | Copier dan pre-commit bekerja di atas repo git |
| `copier` ≥ 9 | Template menetapkan `_min_copier_version: "9"` |
| `pre-commit` | Menjalankan semua pengecekan kualitas kode |

```bash
pipx install copier
pipx install pre-commit
pipx ensurepath
copier --version
```

Di macOS, `pipx` bisa dipasang dengan `brew install pipx`.

## 3. Menjalankan Template

```bash
copier copy --UNSAFE https://github.com/OCA/oca-addons-repo-template library-addons
```

- Argumen terakhir (`library-addons`) adalah folder tujuan. Copier membuatnya kalau belum ada.
- `--UNSAFE` (alias `--trust`) mengizinkan template menjalankan perintah di mesinmu (`_tasks`, `_migrations`). Pada `copier.yml` template yang dibaca saat bab ini ditulis, tidak ada blok tersebut, jadi flag ini mungkin tidak diperlukan. Tetapi template bisa berubah, dan perintah ini tetap aman dipakai selama kamu mempercayai sumbernya. Untuk template pihak lain, baca dulu `copier.yml`-nya sebelum memakai flag ini.
- Secara default Copier memakai tag rilis terbaru dari repo template. Untuk memakai isi branch utama, tambahkan `--vcs-ref=HEAD`.
- Untuk menjalankan tanpa pertanyaan interaktif, beri jawaban lewat `-d`, misalnya `-d odoo_version=18.0 -d repo_slug=library-addons`.

### Pertanyaan yang Diajukan

Pertanyaan berikut diambil dari `copier.yml` template. Kolom "Jawaban untuk bab ini" mengikuti studi kasus kita.

| Pertanyaan | Default | Jawaban untuk bab ini | Catatan |
|------------|---------|------------------------|---------|
| `odoo_version` | `20.0` | `18.0` | **Ganti!** Default-nya bukan 18.0. Pilihan: 10.0 sampai 20.0. |
| `org_slug` | `OCA` | `myorg` | Slug organisasi GitHub. Kalau repo bukan milik OCA, jangan biarkan `OCA`. |
| `org_name` | `Odoo Community Association (OCA)` | `My Org` | Nama manusiawi; dipakai di key `author` pada manifest. |
| `repo_slug` | (kosong) | `library-addons` | Nama repo di GitHub. |
| `repo_name` | (kosong) | `Library Addons` | Judul di README. |
| `repo_website` | `https://github.com/<org_slug>/<repo_slug>` | default | Dipakai di key `website` manifest. |
| `repo_description` | (kosong) | `Module untuk manajemen perpustakaan` | Masuk ke README repo. |
| `odoo_test_flavor` | `Both` (versi ≥ 13) | `Both` | CI diuji dengan Odoo dan OCB. Pilih `Odoo` kalau tidak butuh OCB. |
| `use_pyproject_toml` | `yes` (versi ≥ 17) | `yes` | Module memakai `pyproject.toml` (whool), bukan `setup/` + `setup.py`. |
| `generate_requirements_txt` | `yes` | `yes` | `requirements.txt` dibuat dari `external_dependencies` di manifest. |
| `postgres_image` | (kosong) | kosong | Isi hanya kalau CI butuh image khusus (mis. pgvector). |
| `use_ruff` | `yes` (versi ≥ 17) | `yes` | Ruff menggantikan flake8, autoflake, pyupgrade, isort, dan black. |
| `additional_ruff_rules` | `[]` | `[]` | Aturan ruff tambahan. |
| `rebel_module_groups` | `[]` | `[]` | Module yang tidak boleh di-test bersamaan; diuji di job terpisah. |
| `include_wkhtmltopdf` | `no` | `no` | Ubah ke `yes` kalau test mencetak PDF (Bab 11). |
| `enable_checklog_odoo` | `yes` (versi ≥ 18) | `yes` | Test gagal kalau log Odoo berisi warning. |
| `github_enforce_dev_status_compatibility` | `yes` | `yes` | CI mengecek `development_status` antar-dependency. |
| `github_check_license` | `yes` | `yes` | CI mengecek lisensi di manifest. |
| `github_enable_codecov` | `yes` | `no` untuk latihan | Butuh token Codecov (`CODECOV_TOKEN`). |
| `github_enable_makepot` | `yes` | `no` untuk latihan | Job yang meng-push file `.pot`; butuh `GIT_PUSH_TOKEN`. |
| `github_enable_stale_action` | `yes` | `yes` | Menutup PR/issue yang lama tidak aktif. |
| `github_ci_extra_env` | `{}` | `{}` | Variabel lingkungan tambahan untuk CI. |
| `convert_readme_fragments_to_markdown` | `yes` (versi ≥ 17) | `yes` | Fragmen README ditulis sebagai `.md`. |

Jawabanmu disimpan di `.copier-answers.yml`. Berkas ini yang dipakai `copier update` nanti, jadi jangan dihapus dan jangan lupa di-commit.

## 4. Struktur Repo Hasil Generate

Untuk `odoo_version=18.0` dengan jawaban di atas, repo berisi kira-kira:

```
library-addons/
├── .copier-answers.yml          # jawaban pertanyaan, dipakai copier update
├── .editorconfig
├── .gitattributes
├── .github/
│   └── workflows/
│       ├── pre-commit.yml       # lint di setiap PR
│       ├── test.yml             # install addons + jalankan test Odoo
│       └── stale.yml            # bila github_enable_stale_action = yes
├── .gitignore
├── .pre-commit-config.yaml      # daftar hook kualitas kode
├── .pylintrc                    # pylint-odoo: pengecekan opsional
├── .pylintrc-mandatory          # pylint-odoo: pengecekan wajib
├── .ruff.toml                   # bila use_ruff = yes
├── checklog-odoo.cfg            # bila enable_checklog_odoo = yes
├── eslint.config.cjs            # versi ≥ 18
├── prettier.config.cjs          # versi ≥ 18
├── LICENSE                      # AGPL-3 untuk repo
├── README.md                    # badge + tabel addons
└── renovate.json
```

Beberapa hal yang perlu dipahami:

- **Isi bergantung versi.** Nama file di template memakai kondisi Jinja, misalnya `eslint.config.cjs` hanya muncul untuk versi ≥ 18, dan `.ruff.toml` hanya kalau `use_ruff` aktif. Hasil untuk 16.0 akan berbeda dari 18.0.
- **Belum ada module.** Folder module (mis. `library_management/`) belum ada. Kamu yang membuatnya di tahap berikutnya.
- **Bagian README yang otomatis.** Di `README.md` ada penanda `[//]: # (addons)` ... `[//]: # (end addons)`. Isi di antaranya ditulis ulang oleh skrip `oca-gen-addons-table`, jadi jangan edit di sana. Tulis deskripsi repo di antara penanda "do not modify above/below this line".
- **Lisensi.** Repo berlisensi AGPL-3, tetapi tiap module boleh punya lisensi sendiri lewat key `license` di manifest.

## 5. Inisialisasi Git dan Pre-commit

Copier tidak menjalankan `git init`. Lakukan sendiri. Branch dinamai sesuai versi Odoo, seperti konvensi OCA (workflow CI juga hanya memantau branch `18.0*`).

```bash
cd library-addons
git init -b 18.0
git add .
pre-commit install
pre-commit run -a
git commit -m "Initial commit dari oca-addons-repo-template"
```

Run pertama mengunduh semua hook (Node, ruff, pylint-odoo, dan lainnya) sehingga bisa memakan beberapa menit. Hook yang mengubah file akan membuat `pre-commit` melapor "Failed" di run pertama; jalankan sekali lagi sampai bersih (`Passed`/`Skipped`).

## 6. Memasang Repo ke Docker

Bab 1 memetakan `./addons` ke `/mnt/extra-addons`. Ada dua cara memakai repo baru:

**Opsi A: ganti sumber mount** di `docker-compose.yml`:

```yaml
    volumes:
      - ./library-addons:/mnt/extra-addons
```

**Opsi B: clone repo sebagai `./addons`** dan tidak mengubah compose.

Module harus berada **langsung** di dalam folder yang dipetakan (`library-addons/library_management/`), karena Odoo mencari `__manifest__.py` satu tingkat di bawah `addons_path`.

Setelah mengubah mount: `docker compose up -d`, lalu Update Apps List seperti di Bab 3.

## 7. Membuat Module di Dalam Repo

Struktur module gaya OCA:

```
library-addons/
└── library_management/
    ├── __init__.py
    ├── __manifest__.py
    ├── pyproject.toml           # dibuat otomatis oleh hook whool-init
    ├── README.rst               # dibuat otomatis, jangan diedit
    ├── models/
    │   ├── __init__.py
    │   └── book.py
    ├── security/
    │   └── ir.model.access.csv
    ├── views/
    │   └── library_book_views.xml
    ├── readme/                  # sumber README (ditulis manual)
    │   ├── DESCRIPTION.md
    │   ├── CONTRIBUTORS.md
    │   ├── CONFIGURE.md
    │   └── USAGE.md
    ├── i18n/
    │   └── library_management.pot   # dibuat otomatis oleh CI
    ├── static/
    │   └── description/
    │       ├── icon.png
    │       └── index.html       # dibuat otomatis dari readme/, jangan diedit
    └── tests/
        ├── __init__.py
        └── test_library_book.py
```

Kode model, security, dan view sama dengan yang sudah kamu tulis di Bab 3 sampai Bab 5. Yang berbeda adalah manifest, folder `readme/`, dan konvensi format.

### 7.1 Manifest Gaya OCA

```python
{
    "name": "Library Management",
    "summary": "Kelola buku perpustakaan",
    "version": "18.0.1.0.0",
    "category": "Library",
    "website": "https://github.com/myorg/library-addons",
    "author": "My Org",
    "maintainers": ["github-username"],
    "license": "AGPL-3",
    "depends": ["base"],
    "data": [
        "security/ir.model.access.csv",
        "views/library_book_views.xml",
    ],
    "installable": True,
    "application": True,
}
```

Perbedaan dengan manifest di Bab 3:

| Hal | Bab 3 | Gaya OCA |
|-----|-------|----------|
| Kutip | `'...'` | `"..."` (hasil `ruff-format`) |
| `version` | `1.0.0` | Tulis lengkap `18.0.1.0.0`; prefix harus sama dengan branch |
| `author` | opsional | Wajib. Untuk repo OCA ditulis `"Nama Perusahaan, Odoo Community Association (OCA)"` |
| `website` | opsional | Diisi dengan URL repo; hook `oca-fix-manifest-website` menyeragamkannya dari jawaban `repo_website` |
| `license` | `LGPL-3` | Repo OCA umumnya `AGPL-3` atau `LGPL-3`; CI mengecek dengan `manifestoo check-licenses` |
| `maintainers` | tidak ada | Daftar username GitHub yang bertanggung jawab atas module |
| `development_status` | tidak ada | Opsional: `Alpha`, `Beta`, `Production/Stable`, `Mature`. Dicek `manifestoo check-dev-status` (default `Beta`) |

Aturan kecil lain yang dicek hook `oca-checks-odoo-module` dan pylint-odoo: hindari key manifest yang usang, file di `data` harus ada, dan nama file view mengikuti pola `<model>_views.xml`.

### 7.2 Folder `readme/`

README module **tidak ditulis langsung**. Kamu menulis fragmen kecil di `readme/`, lalu hook `oca-gen-addon-readme` menyusunnya menjadi `README.rst` dan `static/description/index.html` (halaman yang tampil di Apps).

| Fragmen | Isi |
|---------|-----|
| `DESCRIPTION.md` | Apa fungsi module (wajib terisi) |
| `CONTEXT.md` | Latar belakang bisnis |
| `INSTALL.md` | Langkah instalasi khusus |
| `CONFIGURE.md` | Pengaturan setelah install |
| `USAGE.md` | Cara memakai |
| `ROADMAP.md` | Rencana dan keterbatasan |
| `CONTRIBUTORS.md` | Daftar kontributor |
| `CREDITS.md` | Sponsor dan pihak yang berjasa |
| `HISTORY.md` | Catatan perubahan per versi |

Contoh `readme/DESCRIPTION.md`:

```markdown
Module ini mengelola buku perpustakaan: judul, penulis, ISBN, dan status
ketersediaan.
```

Contoh `readme/CONTRIBUTORS.md`:

```markdown
- Nama Kamu \<email@contoh.com\>
```

`convert_readme_fragments_to_markdown=yes` berarti fragmen ditulis dalam Markdown (`.md`). Pada repo yang dibuat dengan `no`, fragmen berupa `.rst`.

### 7.3 Test

OCA menjalankan test di CI, jadi tiap module sebaiknya punya `tests/`. Isi dan cara menulisnya sama dengan Bab 17.

`tests/__init__.py`:

```python
from . import test_library_book
```

`tests/test_library_book.py`:

```python
from odoo.tests import TransactionCase


class TestLibraryBook(TransactionCase):
    @classmethod
    def setUpClass(cls):
        super().setUpClass()
        cls.book = cls.env["library.book"].create({"name": "Odoo untuk Pemula"})

    def test_default_state(self):
        self.assertEqual(self.book.state, "available")
```

Jalankan lokal:

```bash
docker compose exec odoo odoo --test-tags /library_management -d odoo_test -i library_management --stop-after-init
```

Karena `enable_checklog_odoo=yes`, CI juga gagal bila log berisi warning. Contoh yang sering terjadi: model tanpa baris di `ir.model.access.csv` (Bab 6). Periksa log lokal sebelum push.

### 7.4 Jalankan Pre-commit pada Module Baru

```bash
git add library_management
pre-commit run -a
```

Hook akan:

1. Membuat `library_management/pyproject.toml` (`whool-init`).
2. Menulis `README.rst` dan `static/description/index.html` dari `readme/` (`oca-gen-addon-readme`).
3. Memperbarui tabel addons di `README.md` root.
4. Membuat/memperbarui `requirements.txt` dari `external_dependencies` (`oca-gen-external-dependencies`), bila module memakainya.
5. Memformat Python (`ruff`, `ruff-format`), XML/JS/YAML/Markdown (`prettier`), dan JS (`eslint`).
6. Menjalankan `pylint_odoo` (satu run opsional dengan `--exit-zero`, satu run wajib).

Kalau ada hook yang mengubah file, jalankan lagi sampai semua lulus, lalu commit:

```bash
git add -A
git commit -m "[ADD] library_management: module awal"
```

Pesan commit OCA memakai prefix tag seperti `[ADD]`, `[IMP]`, `[FIX]`, `[REF]`, `[MIG]`, lalu nama module.

## 8. CI di GitHub Actions

Template membuat dua workflow utama (dan satu opsional):

| Workflow | Isinya |
|----------|--------|
| `pre-commit.yml` | Menjalankan `pre-commit` di PR. Kalau gagal, perbaiki lokal dengan `pre-commit run -a`. |
| `test.yml` | Job `unreleased-deps` (menolak URL/path di `requirements.txt`), lalu job test di container `ghcr.io/oca/oca-ci/...`. |
| `stale.yml` | Menandai/menutup PR dan issue lama (opsional). |

Alur job test, sesuai `test.yml` template:

1. `oca_install_addons`: memasang addons repo ini dan dependensinya.
2. `manifestoo check-licenses` dan `check-dev-status`.
3. `oca_init_test_database`: membuat database test.
4. `oca_run_tests`: menjalankan test.
5. Upload Codecov (kalau aktif).
6. `oca_export_and_push_pot`: memperbarui file `.pot` (hanya saat `push` ke repo milik `org_slug`, dan butuh secret `GIT_PUSH_TOKEN`).

Untuk Odoo 18.0, image CI-nya `ghcr.io/oca/oca-ci/py3.10-odoo18.0` (dan varian `ocb18.0`), dengan PostgreSQL 12.

Kalau modulmu bergantung pada module dari repo OCA lain, daftarkan repo itu di berkas `oca_dependencies.txt` di root repo agar `oca_install_addons` bisa mengambilnya. Dependensi Python dicatat di `external_dependencies` pada manifest.

## 9. Memperbarui Repo dari Template

Template terus berubah (versi hook, aturan lint, image CI). Untuk menarik perubahan:

```bash
cd library-addons
git status                 # harus bersih
copier update --UNSAFE
pre-commit run             # format ulang file yang berubah
git commit -am "[IMP] update dotfiles dari template"
pre-commit run -a || git commit -am "Reformat setelah update template"
```

Hal yang perlu diperhatikan:
- Copier membaca `.copier-answers.yml`. Tanpa file itu, update tidak bisa dilakukan.
- Kalau ada konflik, Copier menulis berkas `.rej`. Hook `forbidden-files` di pre-commit sengaja menggagalkan commit selama berkas itu ada. Selesaikan manual, lalu hapus `.rej`.
- Jangan edit file hasil template (mis. `.pre-commit-config.yaml`) kecuali perlu. Perubahan lokal akan berbenturan saat update berikutnya. Gunakan jawaban template (mis. `additional_ruff_rules`) bila memungkinkan.

> **Beda di Odoo 19:** template juga mendukung 19.0. Pilih `odoo_version=19.0`; prefix manifest menjadi `19.0.x.y.z`, branch `19.0`, image CI `py3.10-odoo19.0`, dan PostgreSQL CI 13. Hook `fix-encoding-pragma` hanya dipasang untuk versi di bawah 19. Seluruh isi bab selain itu berlaku sama. Daftar versi yang didukung bisa berubah; template pada saat bab ini ditulis menawarkan 10.0 sampai 20.0 di `copier.yml`, sedangkan README-nya mendaftar 11.0 sampai 19.0.

## 10. Troubleshooting

| Masalah | Penyebab dan solusi |
|---------|---------------------|
| `copier: command not found` | Jalankan `pipx ensurepath`, lalu buka terminal baru. |
| Copier minta `--trust`/`--UNSAFE` | Template memakai `_tasks` atau `_migrations`. Baca `copier.yml`, lalu tambahkan flag kalau sumbernya kamu percaya. |
| `odoo_version` tidak sesuai | Default adalah `20.0`. Ulangi `copier copy` atau perbaiki `.copier-answers.yml`, lalu `copier update`. |
| `pre-commit` gagal lalu lulus di run kedua | Wajar: hook memformat file. Pastikan run akhir bersih sebelum commit. |
| Hook gagal mengunduh dependensi | Cek koneksi internet; jalankan `pre-commit clean` lalu ulangi. |
| `README.rst` terus berubah | Jangan edit manual; ubah fragmen di `readme/`. |
| Module tidak muncul di Apps | Pastikan folder module langsung berada di dalam folder yang dipetakan ke `addons_path` (Bab 3). |
| CI gagal "Unreleased dependencies" | `requirements.txt`/`test-requirements.txt` berisi URL atau path. Pakai paket yang sudah rilis di PyPI. |
| CI test gagal karena warning di log | Perbaiki warning-nya (mis. akses model belum didefinisikan); `checklog-odoo.cfg` mengatur pengecualian. |
| `copier update` meninggalkan `.rej` | Selesaikan konflik manual, hapus `.rej`. |

## Ringkasan

- `copier copy` dari `oca-addons-repo-template` membuat **repo addons** lengkap dengan lint, format, dan CI. Module dibuat sendiri di dalamnya.
- Default `odoo_version` template adalah 20.0; pilih `18.0` untuk panduan ini. Jawaban tersimpan di `.copier-answers.yml`.
- Untuk 18.0, template mengaktifkan whool (`pyproject.toml`), ruff, dan checklog-odoo secara default.
- Branch dinamai sesuai versi (`18.0`); `git init` harus dijalankan sendiri, lalu `pre-commit install`.
- Manifest gaya OCA: versi lengkap `18.0.1.0.0`, `author`, `website`, `license`, dan opsional `maintainers`/`development_status`.
- README module dihasilkan dari fragmen di `readme/`; jangan edit `README.rst` atau `static/description/index.html`.
- `pre-commit run -a` harus bersih sebelum push; CI menjalankan pengecekan yang sama plus test Odoo.
- `copier update` menarik pembaruan template; bersihkan `.rej` yang muncul.

## Latihan

1. Install `copier` dan `pre-commit` dengan `pipx`, lalu jalankan `copier copy --UNSAFE https://github.com/OCA/oca-addons-repo-template library-addons` dengan `odoo_version=18.0`. Buka `.copier-answers.yml` dan cocokkan isinya dengan jawabanmu.
2. Jalankan `git init -b 18.0`, `pre-commit install`, dan `pre-commit run -a`. Catat hook mana yang membuat file berubah di run pertama.
3. Buat `library_management` di dalam repo dengan struktur bagian 7 (model `library.book` dari Bab 3, satu view, satu test). Lengkapi `readme/DESCRIPTION.md` dan `readme/CONTRIBUTORS.md`, lalu jalankan `pre-commit run -a` sampai bersih. Perhatikan file apa saja yang dibuat otomatis.
4. Sengaja ubah `version` di manifest menjadi `1.0.0`, jalankan `pre-commit run -a`, dan catat pesan kesalahannya. Kembalikan ke `18.0.1.0.0`.
5. Pasang repo ke Docker (bagian 6), install module, lalu jalankan test dengan `--test-tags /library_management`.
6. (Tantangan) Ulangi langkah 1 dengan `odoo_version=19.0` di folder lain dan bandingkan dua hasil generate dengan `diff -r`. Daftarkan tiga perbedaan.

## Langkah Selanjutnya

Kamu sudah melewati seluruh jalur kursus. Pakai bab ini sebagai titik awal untuk module yang akan dibagikan ke tim atau komunitas, dan rujuk [Bab 21](21-tips-best-practices.md) untuk checklist kualitas module serta [Bab 17](17-testing.md) untuk menulis test yang akan dijalankan CI.
