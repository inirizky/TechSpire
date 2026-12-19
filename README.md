# Dashboard Operasional — Kopi Kawi

## Persona dan tujuan

**Persona:** Operasional.

**Pertanyaan bisnis:** Jam dan hari apa yang paling ramai, dan cabang mana yang perlu diprioritaskan saat meninjau jadwal staf?

Dashboard memakai `checkpoints/clean_data.csv` untuk periode Januari–November 2026. Tersedia KPI transaksi/jam/hari tersibuk, grafik transaksi per jam dan per hari menurut cabang, tabel beban cabang, serta filter bulan. Pilih satu bulan untuk membandingkan cabang pada periode yang sama; Araya baru mulai beroperasi pada Juni 2026.

## Keputusan: What → So What → Now What

### What — apa yang terjadi?

Selama Januari–November 2026, puncak semua cabang terjadi pukul 19.00 (241 transaksi) dan pada Sabtu (354); rata-rata transaksi per bulan aktif Dinoyo 61,55 (677 ÷ 11), dibanding Araya 42,33 (254 ÷ 6). Sebanyak 25 transaksi tanpa catatan jam tidak masuk agregat per jam; validator membuang 27 baris tanpa qty, sehingga transaksi resmi 2.295 dengan rentang ketidakpastian 2.295–2.300.

### So What — kenapa penting?

Di Dinoyo, puncak per jam adalah 19.00 (71 transaksi) dan puncak per hari adalah Senin (106 transaksi); kedua puncak itu merupakan agregat terpisah, bukan bukti puncak bersamaan. Dinoyo layak menjadi prioritas pertama untuk tinjauan jadwal karena rata-rata transaksi per bulan aktifnya tertinggi, bukan karena total kumulatifnya.

### Now What — apa tindakannya?

Uji peninjauan cakupan shift Dinoyo pukul 19.00 dan pada hari Senin secara terpisah, lalu ukur antrean dan durasi layanan sebelum menetapkan roster tetap. Studi kasus menyebut sampel ini tidak dapat digunakan untuk mengukur jumlah staf, dan data tidak mencatat antrean atau durasi layanan.

## Bukti validasi angka

| Klaim | Bukti dan cara hitung | Status |
|---|---|---|
| 2.295 transaksi resmi | `py .agents/skills/kpi-validator/cek_kpi.py --klaim transaksi=2295` cocok dengan angka resmi. | ✅ Cocok |
| Ketidakpastian transaksi 2.295–2.300; 27 baris tanpa qty | Bagian “Ketidakpastian” pada output `cek_kpi.py`; aturan resmi membuang baris dengan qty kosong. | ✅ Sesuai aturan |
| Jam 19.00: 241 transaksi; Sabtu: 354 transaksi; 25 transaksi tanpa catatan jam | `checkpoints/metrics.md`, bagian Operasional; metrik dibentuk dari data bersih dengan jumlah transaksi unik. | ✅ Cocok |
| Dinoyo: 677 transaksi / 11 bulan aktif = 61,55 per bulan | Output validator `--cabang Dinoyo` dan jumlah bulan aktif; hasil dibagi jumlah bulan aktif. | ✅ Hitung ulang |
| Araya: 254 transaksi / 6 bulan aktif = 42,33 per bulan | Output validator `--cabang Araya` dan cakupan aktif Juni–November; hasil dibagi jumlah bulan aktif. | ✅ Hitung ulang |
| Dinoyo: puncak jam 19.00 = 71; puncak hari Senin = 106 | Agregasi grafik cabang pada dashboard memakai jumlah `id_transaksi` unik per `jam_ke`/`hari`; puncak jam dan hari dihitung terpisah. | ✅ Cocok dengan grafik |

> `cek_kpi.py` memvalidasi KPI standar dan menyediakan agregat cabang; angka puncak per cabang pada grafik berasal dari pengelompokan dashboard atas `clean_data.csv` dengan definisi transaksi unik yang sama. Data adalah sampel, bukan dasar untuk menetapkan jumlah staf. Untuk memastikan ketidakpastian qty, validator menyarankan rekonsiliasi dengan sumber independen.
