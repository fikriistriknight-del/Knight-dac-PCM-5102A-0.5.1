# Changelog

## 0.5.1
- Volume melayang di OLED dihapus (volume/mute host tetap bekerja).
- Tampilan bit mengikuti isi audio (16/24); jalur audio tetap 24-bit.
- Laju PCM (kbps) dan transfer USB (KB/s) di OLED dan web.
- Perkalian DSP di pre-amp, limiter, balance, fade, crossfeed di-inline (hemat CPU).

## 0.5.0
- Hang: kiriman WebUSB tidak lagi bisa memblokir Core 0; OLED I2C 400 kHz, dikirim per halaman, auto init ulang.
- OLED hidup (mode NORMAL) setelah flash firmware baru.
- Bypass: beban di bawah angka slider -> DSP aktif lagi (~0,5-1 dtk); juga lepas saat musik berhenti.
- Panel beban Core 0/1, diagnosa sistem (perintah DIAG), HardFault -> reset otomatis. Watchdog tetap 5 dtk.

## 0.4.6-dev
- Bangun dari tidur/OFF: bus I2C dipulihkan dulu (`i2cUnstick`); tahap baru 61–64 di dalam siklus layar.
- Watchdog 5 s: bila Core 0/1 macet, Pico reset sendiri. `STATUS` menampilkan "Reset terakhir" beserta tahap yang sedang berjalan
  (1 USB, 2 serial/web, 3 proteksi, 4 daya layar, 5 flash, 6 gambar layar, 99 Core 1 macet, 101–105 perintah OLED).

## 0.4.5
- **Auto-kembali dari bypass**: menu ON/OFF dan slider 10–90 % beban DSP (web + perintah `PROTAUTO`, `PROTREC`).
  OFF = perilaku manual seperti sebelumnya (tombol COBA SEKARANG / `PROT RECOVER`).
  Ambang efektif dibatasi 85 % (5 % di bawah ambang trip 90 %) agar tidak langsung trip lagi.
- **Auto Clock CPU (eksperimental, default OFF)**: clock mengikuti sample rate 44,1 / 48 / 96 kHz, masing-masing bisa diatur
  100–266 MHz (slider web atau `CLK 441|48|96 <MHz>`, `CLK ON/OFF`). OFF = clock normal dari build (240 MHz).
  Clock hanya diganti saat sample rate berganti / musik berhenti. Tegangan inti hanya dinaikkan, tidak pernah diturunkan.
- **OLED**: mode OFF tidak lagi mematikan charge pump (penyebab dugaan hang saat bangun); tanpa tunggu 100 ms di Core 0;
  kecerahan naik bertahap (soft-start ~300 ms); refresh layar lebih jarang (120 / 150 ms).
- Format Flash naik ke v5 dengan migrasi otomatis dari v4 dan v3 (preset tidak hilang).
- Versi firmware tampil di `STATUS` dan di web.

## 0.4.x
- Versi sebelumnya (EQ 10 band, Automatic Performance Protection, WebUSB PWA).
