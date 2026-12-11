---
name: playwright-e2e
description: Menyiapkan, menulis, menjalankan, dan melaporkan test end-to-end Playwright untuk aplikasi web apa pun. Pakai saat diminta menguji alur aplikasi lewat browser, menyiapkan Playwright di project baru, memilih data uji, atau membaca hasil test. Kalau project punya skill khusus aplikasinya, pakai bersama skill ini.
---

# Testing end-to-end dengan Playwright (umum)

Test E2E menguji alur seperti pengguna: browser → halaman → AJAX → backend → DB. Hasilnya membuktikan alur jalan, tapi test-nya lambat dan bergantung pada data serta sesi. Untuk logika murni (rumus, validasi), sarankan unit test di bahasa backend sebagai pelengkap.

## 1. Setup: pisahkan dari repo aplikasi

- Kalau user ingin repo tetap bersih, buat folder test **sejajar** dengan repo (mis. `<app>-testing/`), lalu `npm init playwright@latest` di sana. Playwright menguji lewat HTTP (`baseURL`), jadi tidak perlu berada di dalam repo. Folder itu juga tidak terekspos di web root.
- Masukkan `.env` dan `.auth/` ke `.gitignore` milik folder test, karena isinya sesi login dan identitas akun.
- Buat **`.env.example`** setiap kali menambah variabel ke `.env`. Isinya nama variabel yang sama, nilai kosong atau contoh aman (mis. `BASE_URL=http://localhost:3000`), dan komentar singkat untuk tiap variabel. Jangan isi password, token, atau data asli. File ini **tidak** di-gitignore, karena orang lain (atau Anda di komputer lain) cukup menjalankan `cp .env.example .env` lalu mengisinya. Saat mengecek variabel di config/helper, beri pesan yang menyebut nama variabelnya kalau kosong, mis. `throw new Error('BASE_URL belum diisi di .env (lihat .env.example)')`.
- Config dasar:
  ```ts
  process.loadEnvFile('.env');
  export default defineConfig({
    fullyParallel: false, workers: 1,            // wajib kalau sesi dibagi antar peran (lihat §2)
    reporter: [['list', { printSteps: true, printFailuresInline: true }],
               ['html', { outputFolder: 'bukti/report', open: 'never' }]],
    use: { baseURL: process.env.BASE_URL, trace: 'on', screenshot: 'on' },
    projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'], storageState: '.auth/user.json' } }],
  });
  ```
- Alamat aplikasi ditulis di `.env`, bukan di config: `BASE_URL=http://localhost:3000`, `http://192.168.1.20:8080`, atau `https://staging.contoh.id`. Spec cukup memakai path relatif (`page.goto('/dashboard')`), jadi pindah server hanya mengubah satu baris.
- Sesi login (`storageState`) terikat ke host. Sesi untuk `localhost` tidak berlaku di `192.168.1.20`, jadi **login ulang setiap kali `BASE_URL` diganti**. Perintah login juga harus membuka host yang sama (`playwright codegen ... $BASE_URL/login`).
- HTTPS dengan sertifikat self-signed (umum di server internal): tambahkan `ignoreHTTPSErrors: true` di `use`.
- Login OAuth/SSO sering hanya menerima redirect ke host tertentu. Kalau login gagal di IP padahal jalan di domain/localhost, pakai alamat yang terdaftar di pengaturan OAuth.
- Pastikan dengan user bahwa `BASE_URL` bukan server **production** sebelum menjalankan test yang mengubah data.
- Buat `tests/smoke.spec.ts` paling awal: halaman utama terbuka tanpa diarahkan ke login. Ini cara tercepat mengecek sesi sebelum run panjang.
- Buat **`PANDUAN.md`** di root folder test untuk orang yang menjalankan test secara manual, dan perbarui setiap kali ada script npm atau langkah baru. Panduan ini ditulis untuk pengguna, bukan agent, jadi pakai bahasa user dan hindari detail implementasi. Isinya:
  1. **Persiapan sekali saja**: `npm install`, `npx playwright install chromium`, `cp .env.example .env` lalu isi, dan aplikasi yang harus sudah jalan di `BASE_URL`.
  2. **Login**: perintahnya, apa yang dilakukan di jendela browser, kapan menutupnya, cara cek sesi (smoke), dan kapan perlu login ulang.
  3. **Menjalankan test**: perintah lengkap dan per skenario (`--grep`), perkiraan durasi, dan peringatan kalau test mengubah data.
  4. **Melihat hasil**: report, arsip, cek DB, dan arti passed/failed/skipped.
  5. **Kalau gagal**: tabel gejala → yang harus dilakukan, khusus hal yang bisa diatasi user sendiri (login ulang, pilih data ulang, ulangi satu skenario).
  6. **Daftar perintah** dalam satu tabel sebagai ringkasan.

## 2. Login

Tentukan dulu cara login aplikasi, **tanyakan ke user** kalau ragu. Jangan menebak dari form yang terlihat, karena form username/password bisa jadi hanya untuk sebagian pengguna.

| Cara login | Strategi |
|---|---|
| Form biasa, akun test tersedia | Project `setup` yang login lalu `storageState` ke `.auth/<peran>.json`, satu file per peran |
| SSO/OAuth (Google, Microsoft) | Tidak bisa diotomasi. `playwright codegen --channel=chrome --save-storage=.auth/user.json <url-login>`: user login di jendela itu lalu **menutup jendela browser** (bukan Inspector). Agent menjalankan perintahnya di background dan meminta user login |
| Ada fitur impersonate / "Login As" | Login sekali sebagai admin, pindah peran lewat fitur itu dalam helper `loginAs()` |

Hal yang perlu dicek di backend:
- **Apakah impersonate mengganti session ID?** Kalau tidak, semua peran berbagi satu cookie: test harus serial (`workers: 1`) dan setiap test memanggil `loginAs` di awal.
- **Apakah session ID dirotasi berkala?** Kalau ya, simpan ulang `storageState` setelah aksi login, supaya file sesi tidak basi di tengah run.
- **Jangan buka URL logout di test** kalau sesinya dibuat manual. Logout mematikan sesi bersama dan user harus login ulang.
- Helper login menunggu respons request login (`waitForResponse`), bukan `waitForURL` ke halaman yang mungkin sudah sedang terbuka. Tunggu juga data dropdown/pilihan dimuat sebelum mengetik.

## 3. Pahami alur dari kode, bukan dari tebakan

1. Baca controller/route, view, dan model modul yang diuji: siapa yang berhak (middleware/ACL), endpoint `load/get/save`, pesan error yang dikembalikan (itulah aturan bisnis yang bisa diuji), dan kolom status.
2. **Setiap peran bisa punya halaman sendiri** untuk tahap yang sama (mis. staf, supervisor, admin). Cari halamannya dari menu/navigasi, jangan menganggap satu halaman dipakai semua peran.
3. Tulis ringkasan alur untuk user (tahap → siapa → syarat → efek ke data) dan **minta koreksi sebelum menulis test**. Urutan alur paling sering salah ditebak.

## 4. Data uji

- Tanya user dulu kalau test akan **mengubah data**, terutama di DB bersama: data mana yang boleh dipakai, apa efek lanjutannya (notifikasi, publish, sinkron ke sistem lain).
- Test alur yang mengubah status bersifat **sekali pakai**. Jangan hardcode ID. Buat script pemilih data (mis. `scripts/pilih-data.ts`, atau bahasa backend aplikasi) yang menulis `data-uji.json`, lalu spec mengimpor file itu.
- Query pemilih **harus meniru WHERE di query backend yang mengisi tabel UI**. Kalau beda, data terpilih tidak muncul di halaman. Buang juga kasus tepi yang membuat satu kunci muncul ganda, peran yang sama dipegang satu orang, dan data yang sudah setengah diproses.
- Akses DB dari script cukup SELECT, dengan akun read-only kalau tersedia.
- **Kredensial tidak boleh masuk ke konteks agent.** Agent tidak membuka, membaca, menampilkan, atau menyalin isi file rahasia (`.env`, `.auth/*.json`, file config DB aplikasi), dan tidak menulis nilai rahasia ke kode, log, atau pesan. Script pemilih data mengambil kredensial sendiri saat berjalan, dari variabel environment yang diisi user (mis. `DB_URL` di `.env`), lalu meneruskannya ke driver/CLI DB lewat environment, bukan argumen command line. Agent cukup menulis script-nya dan menyebut nama variabel yang perlu diisi user. Kalau kredensial tidak tersedia, minta user mengisinya. Jangan mencarinya sendiri.
- Simpan hasil yang diharapkan per skenario di satu tempat, lalu buat mode `cek` yang membandingkannya dengan DB setelah test. Hasilnya ditulis ke `bukti/`.

## 5. Menulis spec

- Satu `test.describe` per skenario dengan `test.describe.configure({ mode: 'serial', timeout: ... })`, dan satu `test()` per tahap. Kegagalan menunjuk tahap yang tepat dan tahap sesudahnya di-skip, sehingga data tidak rusak setengah jalan.
- Pola tiap tahap: `loginAs(peran)` → cari baris → aksi → cek notifikasi hasil.
- **Tunggu respons jaringan, bukan spinner**: `const r = page.waitForResponse(/endpoint/); await aksi(); await r;`. Indikator loading sering tidak bisa dipercaya, apalagi dengan DB remote yang lambat.
- Tabel dengan pagination server-side: pakai kotak search atau filter, jangan berharap baris ada di halaman pertama. Pastikan barisnya **tepat satu** (`toHaveCount(1)`).
- Widget jQuery (select2, datepicker, dll.): set nilai lewat API widget di `page.evaluate`, bukan dengan klik UI.
- Dialog konfirmasi dan dialog hasil sering memakai komponen yang sama. Helper notifikasi harus menunggu judul hasil (Berhasil/Gagal/Error), bukan dialog pertama yang muncul, dan langsung gagal dengan pesan server kalau judulnya error.
- **Gagal cepat untuk data basi**: test pertama tiap skenario memastikan data masih segar (mis. baris berstatus "Belum ..."). Kalau tidak, gagal dengan pesan "ambil data baru", bukan menunggu timeout.
- Bungkus langkah penting dengan `test.step()` supaya progress terlihat di terminal. Jangan menimpa reporter dengan `--reporter=...` dari CLI, karena opsi `printSteps` di config ikut hilang.
- Tambah helper ke `helpers.ts` hanya kalau dipakai lebih dari satu spec.

## 6. Menjalankan

- Jalankan bertahap: smoke → satu skenario (`--grep "<nama>"`) → semua.
- Kalau gagal, baca `test-results/**/error-context.md` (snapshot halaman) dan trace sebelum menebak penyebab.
- Bedakan tiga jenis kegagalan: aplikasi salah, data uji salah, atau test/helper salah. Sebagian besar kegagalan di run awal biasanya bukan bug aplikasi.
- Jangan pilih data ulang untuk mengulang run kalau tahap pertama gagal sebelum ada perubahan. Data yang sama masih bisa dipakai.
- Kalau user ingin menjalankan sendiri, cukup cek `npx playwright test --list` agar spec terbaca, lalu berikan perintahnya.
- Test headless tetap jalan saat layar dikunci, tapi berhenti kalau komputer sleep/hibernate.

## 7. Bukti & laporan

- Report HTML ditimpa setiap run. Sediakan script arsip yang menyalin `bukti/report` ke `bukti/arsip/<tanggal-jam>`, dan jalankan sebelum run berikutnya. Jangan arsipkan run yang dihentikan dengan Ctrl+C, karena report-nya kosong.
- Buka report dengan `npx playwright show-report <folder>`. Dari `file://index.html` tampilannya rusak dan Trace Viewer tidak jalan. Untuk dibagikan, kirim seluruh folder (termasuk `data/`). Trace satuan bisa dibuka di https://trace.playwright.dev.
- Laporkan passed/failed/skipped persis seperti output, ditambah hasil cek DB. Kalau run tersambung (sebagian tahap diulang), katakan terus terang. Kalau semua lulus di run pertama, cek ulang bahwa datanya benar-benar berubah.

## Kegagalan umum

| Gejala | Kemungkinan penyebab |
|---|---|
| Diarahkan ke halaman login | Sesi kedaluwarsa atau dirotasi tanpa disimpan ulang, atau test membuka logout |
| Baris tidak ditemukan (0) | Query pemilih data tidak sama dengan backend, filter belum dipilih, pagination, atau peran membuka halaman yang salah |
| Baris ganda (2) | Data duplikat di DB; buang di query pemilih |
| Notifikasi yang dibaca "Konfirmasi ..." | Dialog konfirmasi belum tertutup; helper membaca dialog yang salah |
| Gagal acak saat DB lambat | Menunggu elemen/spinner, bukan respons jaringan; dropdown belum dimuat |
| Test lama lalu timeout | Data sudah terpakai; tambahkan cek data segar di tahap pertama |
| "No tests found" di report | Run belum selesai/terputus, atau membuka folder report yang salah |
