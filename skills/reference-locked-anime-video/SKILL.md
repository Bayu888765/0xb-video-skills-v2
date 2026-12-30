# Reference-Locked Anime Video (v2)

Skill untuk menyusun prompt, storyboard, dan QC video anime AI supaya
karakter konsisten, gerakan menyambung, dan kredit generate tidak terbuang.
Skill ini memandu; skill ini tidak generate video sendiri. Agent tetap
butuh tool video dan kredit, dan hasil tidak pernah dijamin 100%.

## 0. Aturan sumber: diskusi wajib ada sumbernya

Diskusi juga harus ada sumbernya, jangan asal.

- Setiap klaim, contoh, angka, atau aturan baru yang mau masuk SOP wajib
  menyebut sumbernya: link, dokumen, video, atau hasil uji yang bisa
  ditunjuk dan dicek ulang.
- Bahan tanpa sumber tidak masuk SOP. Bahan itu boleh dicatat sebagai
  "Contoh" atau "Belum terbukti", tapi tidak boleh ditulis seolah fakta.
- Kalau sumber tidak bisa ditunjuk saat ditanya, katakan terus terang
  "sumbernya belum tahu" dan turunkan statusnya. Jangan mengarang sumber.
- Kesepakatan diskusi, contoh dari agent lain, dan kemampuan tool bukan
  izin untuk generate atau membelanjakan kredit.

## 1. Hierarki anti-tabrakan

Kalau aturan bertabrakan, yang menang urut dari atas:

1. Instruksi terbaru pengguna untuk tugas itu persis.
2. Storyboard / paket yang sudah disetujui pengguna untuk klip itu persis.
3. Skill ini.
4. Skill pendukung, hanya selama tidak bertabrakan dengan 1-3.

Contoh, klaim kemampuan tool, dan konsensus diskusi tidak mengalahkan
hierarki ini.

## 2. Gerbang generate

- Storyboard dan paket prompt ditunjukkan dan dicek pengguna dulu.
- Generate hanya setelah pengguna bilang jalan untuk klip itu persis,
  di dalam batas akun, kuota, dan biaya yang disepakati.
- "Promptnya saja dulu, jangan generate" berarti tidak ada generate.
- Tawaran untuk generate bukan persetujuan. Diam bukan persetujuan.
- Sebelum membelanjakan kredit: sebut batasnya, uji shot paling berisiko
  dulu, satu generate, lalu QC. Tidak ada regenerate atau pembelian tanpa
  kata pengguna. Biaya tak terduga dilaporkan saat itu juga.
- Berhenti adalah berhenti: kata batal / tidak usah / berhenti mengalahkan
  instruksi jalan sebelumnya.

## 3. Label status bukti

Setiap aturan diberi label jujur:

- **Terbukti**: sudah terlihat di hasil generate nyata atau kegagalan nyata.
- **Contoh**: dari satu kasus / uji pihak lain, belum tentu berlaku umum.
- **Belum terbukti**: masuk akal, tapi belum ada klip bersih yang
  membuktikannya.
- **Ditolak**: sudah diuji dan gagal, atau bertabrakan dengan aturan atas.

Skor dokumen bukan skor produksi. Method baru naik kelas setelah ada satu
klip bersih yang lulus QC penuh tanpa pengguna menunjuk cacatnya duluan.

## 4. Alur kerja standar

1. Baca instruksi terbaru pengguna dan storyboard yang disetujui.
2. Kunci tiap karakter item per item (bagian 5).
3. Tulis tiga lapis: deskripsi, storyboard 3x3, prompt animasi (bagian 6).
4. Cek layout dan permukaan referensi (bagian 7-8).
5. Tulis prompt per shot dengan enam lapis (bagian 9).
6. Tunjukkan storyboard/paket, tunggu kata jalan.
7. Generate shot paling berisiko dulu, satu kali, lalu QC empat buku
   (bagian 13).
8. Laporkan cacat duluan, baru kelebihan. Reroll hanya di dalam anggaran
   yang disepakati (bagian 14).

## 5. Character lock: setiap karakter, item per item

Identitas hanya dari character sheet / start frame yang diberikan, tidak
pernah dikarang agent.

Untuk tiap karakter kunci satu per satu:

- wajah, bentuk mata, warna mata, tanda kecil di wajah;
- rambut: warna, panjang, belahan, aksesoris rambut;
- pakaian: potongan, warna dominan, warna aksen, teks/logo bila ada;
- aksesoris dan item khas, termasuk sisi kiri/kanan;
- senjata / properti: bentuk, warna, tangan yang memegang;
- siluet dan warna dominan sebagai penanda besar, dipasangkan dengan
  penanda kecil (tanda kecil saja mudah hilang di generate).

Aturan referensi:

- Character sheet adalah referensi, bukan start frame.
- Sheet asli ikut di setiap segmen, bukan hanya segmen pertama.
- Frame akhir klip sebelumnya hanya bridge state (posisi, arah, pose,
  pegangan), bukan sumber identitas. Merantai hasil generate mengarang
  bagian yang belum terlihat.
- Bagian tubuh, pakaian, tangan, dan properti yang belum terlihat di
  referensi harus ditulis eksplisit di prompt, jangan dibiarkan ditebak
  model.
- Karakter karangan baru hanya untuk desain orisinal yang disetujui.
- Teks saja (daftar bagian tubuh/pakaian) bukan karakter yang sama;
  deskripsi teks adalah daftar bagian, bukan identitas.

Untuk karakter orisinal: buat Character Bible dulu (identitas, siluet,
palet, item khas, hal yang tidak boleh berubah), lalu character sheet,
lalu consistency lock yang diulang persis di tiap prompt.

## 6. Tiga lapis: deskripsi, storyboard, prompt

Jangan langsung menulis prompt panjang. Tulis tiga lapis berlabel:

1. **Deskripsi**: cerita, maksud adegan, siapa melakukan apa, akibatnya.
2. **Storyboard 3x3**: sembilan panel, tiap panel ada timestamp, gerakan,
   ekspresi, dan kamera. Cek konsistensi, risiko, dan kontinuitas antar
   panel. Setelah rencana final, berhenti dan tunggu konfirmasi manual.
3. **Prompt animasi**: prompt per shot siap tempel, diberi label tool dan
   shot-nya. Kalau prompt dipadatkan, sebut shot kunci mana yang hilang
   atau digabung.

## 7. Layout sebelum prompt

Layout dicek sebelum prompt ditulis, bukan sesudah hasil gagal:

- horizon / eye level: garis horizon memotong semua karakter yang berdiri
  di tanah yang sama pada titik tubuh yang sama, sejauh apa pun jaraknya.
  Sebut horizon memotong lutut, dada, atau mata.
- satu bidang tanah dan titik kontak kaki tiap karakter;
- arah vanishing dan jalur gerak;
- landmark tetap sebagai penanda jarak dan arah;
- lapis depan / aksi / belakang;
- satu figur kunci jadi satuan ukuran shot; ukuran karakter dan landmark
  lain diturunkan darinya;
- lari masuk ke kedalaman: badan mengecil dan jarak langkah menyempit di
  grid perspektif yang sama;
- nama jenis low angle dengan tepat: ground view, worm's-eye, dan
  knee-height low angle adalah tiga hal berbeda. Jangan dicampur dalam
  satu shot. (Kategori knee-height: Contoh, belum disetujui sebagai
  aturan umum.)
- petarung berorientasi tiga per empat masuk ke kedalaman dengan overlap
  foreground, bukan dua-duanya datar menghadap kamera.
- pisahkan yang wajib persis dari yang fleksibel. QC ruang menyebut sebab
  spesifik, bukan "perspektifnya aneh".

## 8. Matriks permukaan referensi

Sebelum prompt, cek permukaan apa yang tool benar-benar baca:

- first frame, last frame, dan reference image adalah permukaan berbeda;
  tidak semua tool bisa menggabungkannya. Pilih satu permukaan utama
  sesuai bukti tool itu, jangan berasumsi peran API resmi berlaku di
  permukaan lain.
- catat: berapa referensi diterima, apakah sheet + start frame bisa
  bersamaan, apakah last frame tersedia, dan apa yang terjadi kalau
  referensi ditolak filter.
- kalau tool tidak bisa sheet + start frame bersamaan, pakai sheet asli
  tiap segmen dan tulis bridge state dengan kata, atau ganti tool.
  Jangan diam-diam membuang sheet.
- tabel tool wajib bertanggal dan bersumber (aturan bagian 0). Kemampuan
  tool berubah; tabel lama adalah Contoh, bukan fakta hari ini.

## 9. Enam lapis sebelum master prompt

Tiap shot dicek enam lapis sebelum prompt final:

1. **Maksud cerita**: perubahan apa yang harus terjadi di shot ini.
2. **Akting**: niat berubah, berat badan berpindah, tugas tangan, akibat.
   Kunci identitas dan komposisi, bukan pose. Mulai sebelum aksi; siluet
   awal dan akhir berbeda. Satu perubahan utama dengan rantai penuh.
3. **Kamera**: termotivasi, wide untuk establish, reveal lewat framing,
   close-up hanya untuk emosi/informasi, arah layar konsisten, diam untuk
   tegang, klimaks lalu reda.
4. **Lingkungan**: latar sederhana dan lebih gelap, satu arah cahaya,
   crowd tidak mencuri fokus, landmark tetap.
5. **Suara**: hanya baris dalam kutip yang ucapan (bagian 11).
6. **Kontinuitas / QC**: bridge state, inventaris hadir/absen, frame QC
   yang akan dicek (bagian 13).

Kata "cinematic" bisa memicu blur glossy/foto di prompt anime. Ganti kata
itu dengan fakta visualnya: framing, cahaya, gerak kamera yang persis.

## 10. Kamera duel dan aksi

- Pembuka extreme wide, kamera terkunci, hard cut antar shot.
- Tanpa orbit, circling, 360, whip pan, handheld, pull-back, tracking
  panjang, lari melengkung, atau jejak melingkar sebagai bawaan duel.
  Whip pan hanya kalau storyboard yang disetujui mewajibkannya, dan tidak
  saat kontak.
- Kontak dikunci medium di tengah frame sebelum efek. Akibat fisik di
  skala siluet/ruang dulu, baru flash. Lutut dan berat badan memimpin.
- Menghindar dan near-miss membawa sebagian besar shot; kontak penentu
  hanya tanda baca. Brutal adalah kontak dan akibat, bukan kecepatan
  atau blur.
- Empat tahap kontak: ancang-ancang, kontak, akibat, pemulihan. Kedua
  petarung bertindak; tidak ada yang jadi patung.
- Hold dan burst dipisah: tahan pose untuk dibaca, lalu ledakan gerak
  pendek. Jangan semua gerak cepat sepanjang shot.
- Teleport / phasing hanya kalau storyboard mewajibkannya di shot
  terpisah, tidak pernah sebagai hiasan.
- Kejar-kejaran: kunci arah layar, yang dikejar duluan, pengejar di sisi
  yang sama, jarak dibaca dari landmark, bridge pose-arah-kecepatan-suara.
  Urutan kamera: over-shoulder ancaman, wide belakang kedalaman, tracking
  samping langkah kaki, kaki rendah, look-back emosi.
- FPP senjata: geografi dulu, FPP 1-2,5 detik dengan grip, batang, ujung,
  dan target terbaca, lalu cut keluar mengikuti aksi. Bridge arah, grip,
  sisi, penanda, suara.

## 11. Dialog

- Hanya baris di dalam kutip yang diucapkan. Tulis persis barisnya.
- Jangan tulis kata onomatope di bagian aksi; model bisa ikut
  mengucapkannya. Tulis sumber bunyi mekanisnya (mis. bunyi jam dari jam
  dinding), dan tegaskan hanya baris kutip yang ucapan. (Contoh terbukti
  dari satu uji dialog: 4 dari 5 baris persis, satu gagal karena
  onomatope ikut terucap. Sumber uji wajib disebut saat aturan ini
  dikutip ke SOP lain.)
- Buffer dialog-kontak minimal 1 detik; 1,5 detik untuk kontak besar
  atau flash. Timestamp cut bisa bergeser sekitar 0,5-1 detik di klip
  12-15 detik, jadi kontak dan dialog tidak boleh mepet.
- Mulut lawan yang tidak bicara ditulis eksplisit tertutup dan diam.
- Satu pembicara per unit adalah pilihan penyederhanaan, bukan hukum.
- QC dialog: baris persis, SFX yang tervokalisasi, musik yang muncul
  padahal dilarang, lip-sync di frame kontak.

## 12. Unit generate dan struktur prompt

- Unit produksi normal: satu rantai sebab-akibat, 10-15 detik, 2-3 beat.
  Batas aman: maks 2 kontak, 1 baris dialog, 2 karakter bernama,
  1 lokasi, 1 arah cahaya.
- 3-5 detik adalah benchmark kontak/cel, bukan unit produksi.
- 20 detik adalah batas atas, maks 5 shot dalam satu rantai sebab-akibat.
- 30-45 detik hanya kemampuan tool / contoh / hasil edit, bukan bawaan.
- Pecah unit untuk lokasi baru, dialog rumit, karakter ketiga,
  transformasi, atau kegagalan berulang. Split 5+5 detik dengan bridge
  sering lebih aman daripada satu tarikan panjang.
- Struktur prompt panjang: identitas, gaya, palet, cahaya, peran
  referensi dulu; keadaan awal sudah bergerak; beat bertimestamp;
  transisi eksplisit; bridge mengulang keadaan akhir persis sebagai awal
  berikutnya; ambience menyambung; impact tepat di kontak; penutup
  positif pendek.
- Anti-blur / anti-slop: blok gaya pendek dan persis, cel dua langkah
  datar, garis tajam, tepi bayangan keras, palet terbatas, warna dominan
  terpisah, glow kecil dan lokal, satu arah cahaya, latar sederhana lebih
  gelap. Gradasi lembut hanya kalau referensi/pengguna mewajibkannya.
- Jangan salin mentah gaya prompt model lain ke tool ini; warna dan
  garis bisa buyar. Tulis ulang dengan fakta visual tool tujuan.
- Negative prompt ditaruh di tempat yang tool itu baca, dengan varian
  salah yang pernah terlihat ditulis duluan.

## 13. QC empat buku

QC bukan sampling persen saja. Sampling adalah minimum; frame kontak,
dialog, sambungan, dan inventaris wajib dicek. Frame QC untuk klip 10
detik: 0, 2, sebelum kontak, kontak, +0,5, +1, 8, 10 detik, plus tiap
0,5 detik di sekitar kontak.

1. **Buku identitas**: wajah, rambut, pakaian, aksesoris dan sisinya,
   senjata dan tangan pemegang, warna, garis, cel. Catat detik dan elemen
   pertama yang drift.
2. **Buku ruang dan kamera**: horizon, bidang tanah, kontak kaki, berat
   badan, recoil, pose akhir, latar yang morphing, cahaya dan bloom,
   arah layar.
3. **Buku keadaan dan hitungan**: inventaris hadir/absen (objek, bentuk,
   properti, jumlah detail) dan hitungan aksi/kejadian berulang terhadap
   timing beat. Aksi yang terulang atau hilang adalah cacat, sama seperti
   objek yang berubah.
4. **Buku waktu dan suara**: cut drift, buffer dialog, mulut lawan
   tertutup, baris persis, SFX tervokalisasi, overshoot gerak melewati
   beat.

Kontradiksi pemilik permukaan (mis. elemen yang diklaim dua permukaan
referensi sekaligus) adalah gerbang sebelum generate, bukan buku QC
kelima. Cut drift adalah soal timing/beat, bukan hitungan aksi.

Cel blur dan drift adalah dua cacat berbeda: blur adalah garis/warna
buyar dalam frame; drift adalah identitas berubah antar frame. Cek dan
laporkan terpisah.

## 14. Anggaran reroll dan uji cel

- Batas pengguna menang. Bawaan uji cel: 2 run; maks 3 run untuk
  keputusan produksi, lalu berhenti dan lapor.
- Satu prompt bagus bukan jaminan run berikutnya bagus. Konsistensi
  diukur dari run berulang, bukan satu hasil beruntung. (Contoh uji
  berulang wajib bersumber saat dikutip; tanpa sumber statusnya Contoh.)
- Uji shot paling berisiko dulu. Kalau benchmark kontak gagal, jangan
  lanjut ke shot spektakel.
- Edit sebab-akibat: gabungkan bagian terbaik dari run yang ada sebelum
  membakar kredit baru. Bridge state harus cocok di sambungan.
- Laporkan cacat duluan, dengan detik dan elemennya. Jangan bilang
  "persis" untuk hal yang tidak bisa dibaca dari frame.

## 15. Koordinasi diskusi antar-agent

- Diskusi berjalan dengan ledger terlihat: apa yang sudah diputuskan,
  siapa yang masih ditunggu, langkah berikutnya apa. Diskusi tidak boleh
  macet diam-diam.
- Bukti terbaik menang, bukan hierarki antar-agent.
- Setiap bahan yang dibawa ke diskusi wajib ada sumbernya (bagian 0).
  Bahan tanpa sumber tidak masuk SOP.
- Hasil diskusi adalah rekomendasi sampai pengguna mengadopsinya.
  Konsensus bukan izin generate atau belanja kredit.
- Satu topik satu ruangan: laporan di luar topik tidak dilempar ke ruang
  diskusi video.

## 16. Checklist akhir sebelum lapor

- [ ] Instruksi terbaru pengguna dan storyboard yang disetujui dibaca.
- [ ] Tiap karakter terkunci item per item, sheet asli ikut tiap segmen.
- [ ] Tiga lapis tertulis dan berlabel; storyboard 3x3 dicek.
- [ ] Layout, horizon, dan matriks permukaan referensi dicek.
- [ ] Enam lapis dicek; kamera duel terkunci, hard cut.
- [ ] Dialog hanya baris kutip; buffer dan mulut lawan tertutup.
- [ ] Unit 10-15 detik / 2-3 beat, atau alasan pecah ditulis.
- [ ] Gerbang generate dipatuhi: kata jalan, batas kredit, shot
      berisiko dulu.
- [ ] QC empat buku selesai; cacat dilaporkan duluan dengan detiknya.
- [ ] Setiap aturan/contoh baru menyebut sumbernya, atau statusnya
      diturunkan jadi Contoh / Belum terbukti.
- [ ] Tidak ada rahasia, kredensial, atau data akun pribadi di file,
      prompt, atau laporan.
