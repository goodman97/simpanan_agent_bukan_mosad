# Panduan Lengkap Membuat Agent & Command OpenCode (Format `.md`)

Panduan ini dibuat sebagai **cheatsheet (buku saku)** OpenCode V2 khusus untuk pembuatan **Agent** dan **Command** menggunakan file Markdown (`.md`), lengkap dengan daftar fungsi command bawaan.

> **Info Penting:** Setiap kali kamu menyimpan perubahan pada file `.md` di folder `agents/` atau `commands/`, OpenCode **otomatis memuat ulang (live reload)** tanpa perlu di-restart. Jika ingin memaksa muat ulang manual, cukup ketik `/reload` di dalam OpenCode.

---

## 1. Cara Membuat Agent (`.md`)

Agent adalah asisten dengan instruksi (`system prompt`), pilihan model, mode kerja, dan aturan izin (`permissions`) tersendiri.

### A. Lokasi Penyimpanan File
Nama file `.md` otomatis menjadi **ID agent** (kecuali di-override dengan field `name`).

- **Khusus Project Ini Saja (Lokal):**
  ```text
  .opencode/agents/<nama-agent>.md
  ```
  *(Contoh: `.opencode/agents/pulicitypo.md` → ID agent: `pulicitypo`)*

- **Untuk Semua Project (Global):**
  ```text
  ~/.config/opencode/agents/<nama-agent>.md
  ```
  > **Catatan:** Untuk global, pastikan foldernya berada di home directory (`~/.config/opencode/agents/`), **bukan** `.config/opencode/` di dalam folder project.

- **Subfolder (Nested ID):**
  ```text
  .opencode/agents/tim/reviewer.md  →  ID agent menjadi: tim/reviewer
  ```

---

### B. Struktur Dasar File Agent `.md`
File agent terdiri dari 2 bagian:
1. **YAML Frontmatter** (diapit tanda `---` di bagian paling atas) untuk pengaturan.
2. **Isi Markdown (Body)** di bawah `---` kedua, yang otomatis menjadi **System Prompt** (instruksi utama) agent tersebut.

```markdown
---
description: Penjelasan singkat tugas agent (wajib jelas agar mudah dikenali)
mode: subagent
model: opencode-go/deepseek-v4-pro#high
color: "#4dabf7"
steps: 10
permissions:
  - action: "*"
    resource: "*"
    effect: deny
  - action: read
    resource: "*"
    effect: allow
  - action: edit
    resource: "*"
    effect: ask
---

Tuliskan instruksi lengkap (system prompt) untuk agent di sini.
Jelaskan peran agent, langkah kerja, bahasa yang digunakan, dan format hasil yang diinginkan.
```

---

### C. Fungsi Setiap Field Frontmatter Agent

| Field | Wajib? | Fungsi & Penjelasan |
| :--- | :---: | :--- |
| `description` | Sangat Disarankan | Menjelaskan fungsi agent. Sangat penting untuk `subagent` karena agent utama membaca deskripsi ini saat memilih subagent mana yang cocok dipanggil. |
| `mode` | Tidak *(default: `primary`)* | Menentukan cara agent dijalankan:<br>• `primary`: Agent utama di sesi chat (bisa dipilih lewat `/agents` atau `Shift+Tab`).<br>• `subagent`: Hanya berjalan di background sebagai asisten yang dipanggil oleh agent utama atau command.<br>• `all`: Bisa dipakai sebagai `primary` maupun `subagent`. |
| `model` | Tidak | Format: `provider/nama-model` atau `provider/nama-model#variant` (contoh: `opencode-go/deepseek-v4-pro#high`). Jika dikosongkan pada subagent, ia mengikuti model sesi utama. |
| `permissions` | Tidak | Daftar aturan izin penggunaan tool oleh agent (lihat detail di Bagian 2). |
| `steps` | Tidak | Batas maksimal langkah berpikir/eksekusi tool (angka positif, misal `8`). Di langkah terakhir, tool dimatikan dan agent diminta merangkum hasil. |
| `color` | Tidak | Warna identitas agent di tampilan UI dalam format hex 6 digit (contoh: `"#ff6b6b"`). |
| `name` | Tidak | Mengganti ID agent secara manual jika tidak ingin mengikuti nama file `.md`. |
| `hidden` | Tidak | `true` untuk menyembunyikan agent dari daftar `/agents` dan katalog subagent. |
| `disabled` | Tidak | `true` untuk menonaktifkan agent (termasuk menonaktifkan agent bawaan seperti `plan`). |

> **Hindari Field Lama (V1 Deprecated):**
> Jangan gunakan `permission` (pakai `permissions`), `bash` (pakai `shell`), `task` (pakai `subagent`), `prompt`, `tools`, `maxSteps`, atau `disable`.

---

## 2. Pengaturan Izin (`permissions`) pada Agent: Urutan & Konsekuensinya

Memahami **urutan** di `permissions` sangat krusial, karena salah menaruh urutan baris bisa membuat agent **lumpuh total** atau justru **terlalu bebas tanpa pengaman**.

---

### A. Urutan Prioritas Penggabungan Aturan (Dari Awal sampai Akhir)
OpenCode tidak langsung membaca file agent `.md` sendirian, melainkan menumpuk aturan secara berurutan dari atas ke bawah:

1. **Aturan Dasar Bawaan OpenCode (Paling Awal):**
   Secara default, setiap agent memulai hidupnya dengan aturan bawaan ini:
   - Semua aksi diizinkan (`action: "*", resource: "*", effect: "allow"`).
   - Membaca file `.env` dan `.env.*` wajib tanya dulu (`ask`), kecuali `.env.example` (`allow`).
2. **Aturan Global:** `permissions` di `~/.config/opencode/opencode.jsonc`.
3. **Aturan Project:** `permissions` di `opencode.jsonc` atau `.opencode/opencode.jsonc`.
4. **Aturan di File Agent `.md`:** Ditambahkan di **paling bawah** (tidak menghapus aturan sebelumnya, melainkan menimpanya jika cocok).

> **Catatan Tambahan:**
> - Jika kamu pernah menekan **Allow always** saat muncul prompt `ask`, persetujuan itu disimpan untuk project tersebut, **tetapi tidak pernah bisa mengalahkan aturan `deny`** yang tertulis di file konfigurasi/agent.
> - Subagent memakai `permissions` miliknya sendiri di file `.md`-nya, **bukan** mewarisi batasan `permissions` milik agent pemanggilnya.

---

### B. Cara Kerja Urutan Baris: *Aturan Terakhir yang Cocok Menang!*
OpenCode membaca daftar `permissions` dari **baris paling atas ke baris paling bawah**. Jika ada lebih dari satu aturan yang cocok, **aturan yang posisinya paling bawahlah yang menang**.

Karena itu, rumusnya selalu: **Tulis aturan umum (`*`) di ATAS, lalu aturan spesifik/pengecualian di BAWAH.**

#### Contoh Urutan yang BENAR:
```yaml
permissions:
  # 1. Umum (di atas): Tolak semua aksi terlebih dahulu
  - action: "*"
    resource: "*"
    effect: deny

  # 2. Lebih spesifik (di tengah): Izinkan baca semua file & cari file
  - action: read
    resource: "*"
    effect: allow
  - action: glob
    resource: "*"
    effect: allow
  - action: grep
    resource: "*"
    effect: allow

  # 3. Paling spesifik (di bawah): Khusus file .env tetap dilarang dibaca!
  - action: read
    resource: "*.env"
    effect: deny

  # 4. Pengecualian aksi edit: Boleh edit, tapi wajib tanya user dulu
  - action: edit
    resource: "*"
    effect: ask
```

#### Contoh Urutan yang SALAH & Konsekuensinya:

**Kesalahan 1: Menaruh `*` (`deny`) di paling bawah**
```yaml
permissions:
  - action: read
    resource: "*"
    effect: allow
  - action: edit
    resource: "*"
    effect: ask
  - action: "*"
    resource: "*"
    effect: deny   # <-- SALAH POSISI!
```
- **Konsekuensinya:** Karena `action: "*"` cocok dengan `read` maupun `edit` dan berada di **paling bawah**, aturan `read: allow` dan `edit: ask` di atasnya **tertindih dan tidak dianggap sama sekali**. Agent jadi lumpuh total tidak bisa membaca maupun mengedit apa pun.

**Kesalahan 2: Menaruh larangan spesifik di atas izin umum**
```yaml
permissions:
  - action: read
    resource: "*.env"
    effect: deny   # <-- Tertindih oleh baris di bawahnya!
  - action: read
    resource: "*"
    effect: allow
```
- **Konsekuensinya:** File `.env` **malah bebas dibaca otomatis (`allow`)**, karena baris kedua (`resource: "*"`) ikut mencocokkan `*.env` dan letaknya lebih bawah.

---

### C. Konsekuensi Berdasarkan Pola Pembuatan Permission

Saat membuat agent `.md`, ada dua gaya yang biasa dipakai beserta konsekuensi masing-masing:

#### 1. Pola Ketat / *Whitelist* (Diawali `action: "*", effect: deny` di baris pertama)
*(Contohnya seperti pada agent `pulicitypo.md` milikmu)*
- **Keuntungan:** Paling aman. Agent dijamin tidak bisa melakukan hal di luar yang kamu tulis.
- **Konsekuensi yang Sering Terlupakan:**
  - **Semua tool pendukung yang tidak ikut ditulis otomatis terblokir (`deny`)!**
  - Misalnya kamu hanya menulis `read: allow` dan `edit: ask` setelah `* = deny`:
    - Agent **tidak bisa mencari nama file** (`glob` tertolak) dan **tidak bisa mencari letak teks di banyak file** (`grep` tertolak). Jika tidak diberi nama file yang persis oleh user, agent akan kesulitan menemukan file.
    - Agent **tidak bisa memunculkan menu pilihan interaktif** (`question` tertolak).
    - Agent **tidak bisa membaca/mengedit file di luar folder project aktif** karena `external_directory` ikut tertolak oleh `* = deny`.
  - *Solusi:* Jika memakai `* = deny` di atas, biasakan juga membuka `glob: allow` dan `grep: allow` jika agent butuh mencari file sendiri.

#### 2. Pola Longgar / *Blacklist* (Langsung menulis aturan tertentu TANPA `* = deny` di awal)
*(Contohnya seperti pada agent `awawa.md` yang langsung menulis `edit: ask` dan `shell: ask`, atau `awikwok.md` tanpa blok `permissions`)*
- **Keuntungan:** Ringkas, semua fitur pencarian dan pembacaan file tetap berjalan lancar.
- **Konsekuensi yang Wajib Diwaspadai:**
  - Karena aturan dasar OpenCode adalah `* = allow`, **semua tool yang TIDAK kamu tulis akan tetap berstatus `allow` (jalan otomatis tanpa tanya)!**
  - Misalnya kamu hanya menulis `edit: ask`, maka `shell` (perintah terminal), `webfetch`, `websearch`, `subagent`, dan `external_directory` (akses folder lain di komputermu) **tetap bebas dijalankan tanpa minta izin**.
  - Ingat bahwa tool `shell` berjalan dengan hak akses user Linux-mu (bisa menghapus file atau menjalankan skrip apa saja), jadi minimal selalu pasang `action: shell, resource: "*", effect: ask` atau `deny` jika agent tidak membutuhkannya.

---

### D. Konsekuensi Lain yang Penting Diketahui

1. **Perintah Gabungan atau Multi-File (Satu Operasi Menyentuh Banyak Resource)**
   Misalnya agent menjalankan perintah shell gabungan `git status && rm halo.txt`, atau menambal (`patch`) beberapa file sekaligus. OpenCode akan mengecek setiap bagiannya:
   - Jika **ada satu saja yang terkena `deny`** → **seluruh operasi langsung diblokir total (`deny`)**.
   - Jika tidak ada `deny`, tapi **ada satu saja yang terkena `ask`** → OpenCode **tetap meminta izinmu (`ask`)**.
   - Operasi hanya jalan otomatis tanpa tanya jika **semua bagiannya berstatus `allow`**.

2. **Konsekuensi Pilihan Saat Muncul Dialog Izin (`effect: ask`)**
   - **`Allow once`**: Hanya mengizinkan 1 tindakan yang sedang tertunda saat itu.
   - **`Allow always`**: Mengizinkan dan **menyimpan polanya secara permanen di project ini** (misalnya menyetujui `git status --short` dapat menyimpan izin `git status *` jadi `allow` ke depannya).
   - **`Reject`**: Menolak tindakan tersebut **sekaligus membatalkan semua permintaan izin lain yang sedang mengantre** pada sesi itu.

3. **Konsekuensi Akses ke Luar Folder Kerja (`external_directory`)**
   - Secara default di OpenCode V2, `external_directory` bernilai `allow` (agent bisa membaca/mengedit path di luar folder project tanpa ditanya).
   - Jika ingin diproteksi agar selalu tanya saat keluar folder project, tambahkan:
     ```yaml
     - action: external_directory
       resource: "*"
       effect: ask
     ```
   - Sebaliknya, jika kamu memakai `* = deny` di paling atas namun ingin mengizinkan agent membaca folder referensi di luar project (misal `~/catatan/*`), kamu **wajib mengizinkan keduanya** (`external_directory` sekaligus `read`):
     ```yaml
     - action: external_directory
       resource: "~/catatan/*"
       effect: allow
     - action: read
       resource: "~/catatan/*"
       effect: allow
     ```

---

### E. Ringkasan Pilihan `effect` & Daftar `action` OpenCode V2

- `allow` : Langsung dijalankan otomatis tanpa bertanya.
- `ask` : Meminta persetujuan kamu terlebih dahulu (*Allow once*, *Allow always*, atau *Reject*).
- `deny` : Diblokir total (agent tidak bisa memakai aksi/resource tersebut).

| Nama `action` | Mengatur Izin Untuk | Isi `resource` yang Dicocokkan |
| :--- | :--- | :--- |
| `read` | Membaca isi file atau folder | Path file/folder (contoh: `"*"`, `"*.md"`, `"src/*"`, `"~/catatan/*"`) |
| `edit` | Mengubah, membuat, atau menambal file (`edit`, `write`, `patch`) | Path file target (contoh: `"*"`, `"*.txt"`, `"docs/*"`) |
| `glob` | Mencari nama/path file berdasarkan pola | Pola glob yang dicari (contoh: `"*"`) |
| `grep` | Mencari teks di dalam isi file | Pola teks/regex yang dicari (contoh: `"*"`) |
| `shell` | Menjalankan perintah terminal/bash | Teks perintah shell (contoh: `"*"`, `"git status *"`, `"rm *"`) |
| `subagent` | Memanggil subagent lain | ID subagent target (contoh: `"*"`, `"explore"`, `"pulicitypo"`) |
| `question` | Mengajukan form pertanyaan pilihan ke user | `"*"` |
| `skill` | Memuat instruksi skill | ID skill (contoh: `"*"`, `"opencode"`) |
| `webfetch` | Mengambil isi halaman dari URL tertentu | URL target (contoh: `"*"`, `"https://opencode.ai/*"`) |
| `websearch` | Mencari informasi terbaru di internet | Teks **search query** (kata kunci yang diketik agent, contoh: `"*"`, `"*harga emas*"`, `"berita teknologi *"`) |
| `generate_image` | Membuat/mengedit gambar dengan AI | ID model gambar (`"*"`) |
| `external_directory` | Mengakses file/folder di luar folder project aktif | Path folder luar (contoh: `"*"`, `"~/referensi/*"`) |
| `execute` | Menjalankan JavaScript Code Mode | `"*"` |

#### Detail Khusus `websearch`: Apa Isi `resource`-nya?
Karena `websearch` tidak punya path file atau ID, maka nilai `resource` adalah **teks kata kunci (query) pencarian itu sendiri** yang dibentuk oleh agent saat memanggil tool `websearch`. Pencocokannya memakai wildcard sederhana (`*` = semua karakter, termasuk spasi; `?` = satu karakter) dan harus cocok dengan **seluruh teks query**.

| Isi `resource` | Arti & Konsekuensi |
| :--- | :--- |
| `"*"` | Semua kata kunci pencarian apa pun **diizinkan** (paling umum). |
| `"*python*"` | Hanya query yang **mengandung** kata `python` yang cocok (yang tidak mengandung `python` tidak cocok dengan aturan ini). |
| `"opencode *"` | Hanya query yang **diawali** kata `opencode` (misal `opencode permission`). |
| `"belajar C++"` | Hanya cocok jika query **persis sama** dengan `belajar C++`. |

**Contoh pemakaian di agent `.md`:**
```yaml
permissions:
  # Izinkan semua pencarian web biasa
  - action: websearch
    resource: "*"
    effect: allow

  # Kecualikan query yang mengandung kata terlarang (taruh di bawah!)
  - action: websearch
    resource: "*rahasia*"
    effect: deny
```

> **Catatan Penting:** `websearch` diizinkan/diblokir berdasarkan **kata kunci query**, BUKAN berdasarkan domain website yang nanti dibuka. Untuk membatasi domain/URL situs yang diambil isinya, gunakan `action: webfetch` (resource berisi URL). Jadi biasanya orang mengatur pasangan: `websearch: allow` (mencari) + `webfetch: ask/deny` (membatasi pengambilan halaman URL).

---

## 3. Cara Membuat Custom Slash Command (`.md`)

Selain Agent, kamu juga bisa membuat **Slash Command** sendiri (misalnya `/cek-typo` atau `/rangkum`) menggunakan file `.md`!

### A. Lokasi Penyimpanan Command
Hanya file berekstensi `.md` yang akan dibaca:
- **Khusus Project Ini:** `.opencode/commands/<nama-command>.md`
- **Global (Semua Project):** `~/.config/opencode/commands/<nama-command>.md`
- **Subfolder:** `.opencode/commands/tugas/review.md` → dipanggil dengan `/tugas/review`

### B. Struktur File Command `.md`
Mirip dengan agent: bagian atas adalah YAML Frontmatter (opsional), dan bagian isi di bawahnya adalah **Template Prompt** yang akan dikirim saat command dijalankan.

```markdown
---
description: Cek dan perbaiki typo pada file tertentu menggunakan agent pulicitypo
agent: pulicitypo
subagent: true
---

Tolong periksa kesalahan penulisan (typo), penggunaan awalan, dan kata depan pada file $ARGUMENTS.
Tampilkan daftar temuan kesalahannya terlebih dahulu sebelum melakukan perbaikan.
```
Cara memakainya di OpenCode:
```text
/cek-typo halo.txt
```

### C. Field Frontmatter pada Command `.md`

| Field | Fungsi & Penjelasan |
| :--- | :--- |
| `description` | Deskripsi singkat yang muncul di menu daftar `/` saat kamu mengetik slash command. |
| `agent` | Nama/ID agent yang otomatis dipilih untuk menjalankan command ini (misal: `plan`, `build`, `pulicitypo`). |
| `model` | Mengganti model khusus saat command ini dijalankan (contoh: `opencode-go/deepseek-v4-pro#high`). |
| `subagent` | • `true`: Jalankan di background (child session) supaya sesi chat utamamu tidak terganggu.<br>• `false`: Paksa jalan di sesi chat saat ini.<br>• *(Dikosongkan)*: Otomatis di background jika agent tujuan memiliki `mode: subagent`. |

*(Jangan tulis field `template` di dalam frontmatter `.md`, karena isi/body file otomatis menjadi template-nya).*

### D. Variabel Argumen & Eksekusi Shell di Dalam Command `.md`

1. **`$ARGUMENTS` (Semua teks setelah nama command)**
   - Isi file `buat.md`: `Buatkan penjelasan singkat tentang $ARGUMENTS.`
   - Diketik: `/buat sistem operasi Linux`
   - Hasil prompt: `Buatkan penjelasan singkat tentang sistem operasi Linux.`

2. **`$1`, `$2`, dst. (Argumen berdasarkan posisi urutan kata)**
   - Gunakan tanda kutip `"..."` saat memanggil jika satu argumen terdiri dari beberapa kata.
   - Isi file `bandingkan.md`: `Bandingkan file $1 dengan $2 lalu fokus pada bagian $3.`
   - Diketik: `/bandingkan halo.txt randomtext.txt "gaya bahasa"`
   - Hasil: `$1` = `halo.txt`, `$2` = `randomtext.txt`, `$3` = `gaya bahasa`.

3. **Tanpa Variabel (`$ARGUMENTS` / `$1` tidak ditulis)**
   - Jika kamu tetap mengetik teks tambahan setelah `/nama-command`, teks tersebut otomatis ditambahkan di baris baru paling bawah prompt.

4. **`` !`perintah shell` `` (Sisipkan hasil terminal otomatis)**
   - Menjalankan perintah shell terlebih dahulu lalu menempelkan output-nya langsung ke dalam prompt:
   ```markdown
   ---
   description: Review perubahan git saat ini
   agent: plan
   ---

   Tolong review perubahan kode berikut ini:

   !`git status --short && git diff`
   ```

---

## 4. Daftar Fungsi Command Bawaan OpenCode

Berikut daftar perintah bawaan yang paling sering dipakai sehari-hari agar tidak lupa:

### A. Slash Command & Pintasan di Dalam TUI (Layar Chat OpenCode)

| Command / Pintasan | Fungsi |
| :--- | :--- |
| `/` | Membuka daftar semua slash command (bawaan maupun custom `.md`). |
| `/agents` *(atau `Ctrl+X` lalu `A`)* | Memilih atau berpindah primary agent. *(Tekan `Shift+Tab` untuk ganti cepat)*. |
| `/models` *(atau `Ctrl+X` lalu `M`)* | Memilih atau mengganti model AI. *(Tekan `F2` untuk siklus model terakhir)*. |
| `/new` *(atau `Ctrl+X` lalu `N`)* | Membuat sesi percakapan baru yang bersih. |
| `/sessions` *(atau `Ctrl+X` lalu `L`)* | Melihat daftar sesi lama dan berpindah antar sesi. |
| `/undo` *(atau `Ctrl+X` lalu `U`)* | Membatalkan pesan terakhir beserta perubahan file yang dilakukan agent. |
| `/redo` *(atau `Ctrl+X` lalu `R`)* | Mengembalikan pesan/perubahan yang baru saja di-`/undo`. |
| `/btw <pertanyaan>` *(atau `/side`)* | Bertanya cepat seputar konteks sesi saat ini di jendela samping tanpa mengotori riwayat chat utama. |
| `/editor` *(atau `Ctrl+X` lalu `E`)* | Menulis prompt panjang menggunakan text editor terminal (`$EDITOR`, misal `nvim`/`nano`). |
| `/mcps` | Melihat status MCP server dan login/autentikasi MCP. |
| `/reload` | Memuat ulang semua konfigurasi, agent, command, plugin, dan skill secara paksa. |
| `@namafile` | Mencari dan melampirkan file ke dalam prompt (bisa juga baris spesifik: `@halo.txt#1-10`). |
| `!perintah` | Ketik `!` di awal prompt kosong untuk menjalankan perintah terminal langsung di folder aktif (contoh: `!ls -la`). |
| `Ctrl+P` | Membuka **Command Palette** (daftar lengkap semua aksi & pengaturan UI). |
| `Ctrl+O` | Membuka daftar sesi & project terbaru (termasuk manajemen worktree). |

---

### B. CLI Command (Diketik di Terminal Linux di Luar TUI)

| Perintah Terminal | Fungsi |
| :--- | :--- |
| `opencode` | Membuka antarmuka utama OpenCode (TUI) di folder saat ini. |
| `opencode <path-folder>` | Membuka OpenCode langsung pada folder project tertentu. |
| `opencode mini` | Membuka tampilan interaktif minimalis (bukan layar penuh). |
| `opencode run "pesan"` | Menjalankan satu perintah langsung dari terminal lalu mencetak jawabannya (bisa tambah `--agent`, `--model`, `--file`, `--continue`). |
| `opencode models` | Menampilkan daftar seluruh model dari provider yang terhubung (berguna untuk menyalin ID `provider/model` ke file `.md`!). |
| `opencode debug agents` | Mengecek daftar semua agent yang berhasil terbaca oleh OpenCode beserta konfigurasinya. |
| `opencode debug config` | Melihat sumber file konfigurasi apa saja yang aktif di folder saat ini. |
| `opencode auth list` / `login` | Melihat atau menambah login akun/API key provider AI. |
| `opencode session list` | Melihat, mengekspor (`export`), mengimpor (`import`), atau menghapus (`delete`) sesi. |
| `opencode mcp list` / `add` | Mengelola server MCP (tambah `--global` jika ingin berlaku di semua project). |
| `opencode reload` | Memuat ulang konfigurasi server dari terminal tanpa memutus sesi yang berjalan. |
| `opencode service status` / `restart` | Mengecek status atau me-restart background service OpenCode jika macet. |
| `opencode stats` | Melihat statistik pemakaian token, model, dan estimasi biaya (`--days 7`, `--models`, `--cost`). |
| `opencode upgrade` | Memperbarui OpenCode ke versi terbaru. |

---

## 5. Contoh Template Siap Copy-Paste

### Contoh 1: Agent Pemeriksa & Pengedit Aman (`.opencode/agents/editor_bahasa.md`)
```markdown
---
description: Memeriksa ejaan, tata bahasa, dan merapikan tulisan pada file teks atau dokumen
mode: all
model: opencode-go/deepseek-v4-pro#high
color: "#20c997"
permissions:
  - action: "*"
    resource: "*"
    effect: deny
  - action: read
    resource: "*"
    effect: allow
  - action: glob
    resource: "*"
    effect: allow
  - action: grep
    resource: "*"
    effect: allow
  - action: question
    resource: "*"
    effect: allow
  - action: edit
    resource: "*"
    effect: ask
---

Kamu adalah editor bahasa Indonesia yang teliti.
Tugasmu:
1. Baca file yang diminta user.
2. Tunjukkan bagian mana saja yang memiliki kesalahan ketik (typo), imbuhan, atau tanda baca beserta alasannya.
3. Tawarkan perbaikan menggunakan tool `edit` (sistem akan meminta persetujuan user terlebih dahulu).
```

### Contoh 2: Agent Riset Read-Only / Anti Mengubah File (`.opencode/agents/peneliti.md`)
```markdown
---
description: Mencari informasi di dalam project dan internet tanpa mengubah file apa pun
mode: subagent
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
---

Lakukan riset mendalam berdasarkan permintaan yang diberikan.
Gunakan tool pembaca file dan pencarian web jika dibutuhkan, lalu sajikan ringkasan yang terstruktur dan jelas.
Jangan pernah mengubah file apa pun.
```

### Contoh 3: Custom Command Pemanggil Agent (`.opencode/commands/rapikan.md`)
```markdown
---
description: Periksa typo dan rapikan file menggunakan agent pulicitypo
agent: pulicitypo
subagent: true
---

Tolong cek dan perbaiki kesalahan penulisan pada file: $ARGUMENTS
```
*(Setelah disimpan, kamu tinggal mengetik `/rapikan halo.txt` di dalam OpenCode!)*
