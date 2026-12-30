# Video Prompt Universal

Skill untuk menyusun prompt video AI semua jenis — anime, realistis,
sinematik, produk, alam, manusia — supaya sekali susun rapi: tidak
bertabrakan, tidak berulang, gerakan menyambung, dan tidak perlu revisi
berkali-kali. Skill ini memandu penyusunan prompt dan QC; skill ini tidak
generate video sendiri. Agent tetap butuh tool video dan kredit, dan hasil
generate tidak pernah dijamin 100%.

## 1. Prinsip inti

Setiap prompt menjawab empat hal, tanpa mengulang dan tanpa meminta dua
hal mustahil terjadi bersamaan:

1. Apa yang bergerak / berubah.
2. Kenapa ia bergerak (pemicu / sebab).
3. Bagaimana urutannya (timing per fase).
4. Bagaimana kondisinya setelah bergerak (pose / keadaan akhir).

Satu aksi utama per shot. Satu gerakan kamera per shot (atau diam).
Satu emosi dominan per beat. Kalau ragu, pecah jadi shot / klip terpisah
daripada menumpuk instruksi.

## 2. Template universal

Susun prompt dalam urutan ini. Buang baris yang tidak diperlukan; jangan
mengisi baris kosong dengan kata pujian.

```text
LOCK:    identitas subjek / objek yang tidak boleh berubah + referensi
SCENE:   tempat, waktu, cuaca, posisi awal, jarak, arah hadap
ACTION:  aksi per rentang detik, sebab-akibat, emosi, dialog
CAMERA:  ukuran shot + satu gerakan kamera per shot
LIGHT:   satu sumber cahaya utama, arah, warna
SOUND:   ambience, SFX mekanis, musik (atau tanpa musik)
STYLE:   gaya visual, rasio layar, durasi, fps bila relevan
AVOID:   larangan spesifik (negative prompt)
```

Penempatan fakta — satu fakta, satu tempat:

- Wajah, rambut, pakaian, senjata, bentuk produk → LOCK.
- Posisi, jarak, arah awal → SCENE.
- Gerak, ekspresi, dialog, perubahan emosi → ACTION (per rentang detik).
- Ukuran shot dan gerak kamera → CAMERA, di shot terkait.
- Rendering / gaya → STYLE.
- Larangan → AVOID. AVOID tidak boleh melarang hal yang diminta di atasnya.

## 3. Anti pengulangan

- Satu informasi ditulis sekali, dalam bentuk paling spesifik.
- Hapus sinonim beruntun dan tumpukan kata sifat:
  "fierce, intense, furious, raging" → pilih tanda visualnya.
  "photorealistic, hyperrealistic, ultra realistic, 8K" → satu saja,
  lalu buktikan lewat material, cahaya, dan fisika.
  "cinematic, epic, movie-like, masterpiece" → ganti dengan keputusan
  visual: lensa, framing, palet, cahaya.
  "premium, luxury, elegant" → sebut bahannya.
  "beautiful, stunning, majestic" → sebut detail yang terlihat.
- Kata sifat yang sama jangan diulang di tiap shot.
- Instruksi kamera jangan ditulis lagi di bagian style.
- Untuk emosi cukup 2–3 tanda visual (alis turun, rahang mengatup),
  bukan nama emosi plus enam tandanya.
- Pengulangan yang wajib hanya dua: kalimat LOCK yang sama persis antar
  klip, dan kontinuitas penting antar shot (posisi akhir = posisi awal
  shot berikutnya).

## 4. Anti kontradiksi

Tiap fase hanya punya satu instruksi dominan untuk kamera, emosi, arah
gerak, posisi, cahaya, dan perlakuan waktu. Keadaan berlawanan dipisahkan
dengan timing atau shot berbeda, tidak pernah dalam detik yang sama.

Kontradiksi yang sering lolos — pilih satu versi per shot:

- Kamera: locked ATAU slow push-in. Bukan "locked close-up" lalu push-in.
- Waktu: slow motion vs gerak cepat → generate cepat, perlambat saat edit.
  Bedakan real-time, slow motion, dan time-lapse; jangan campur.
- Framing: close-up untuk wajah, wide untuk kuda-kuda / posisi. Satu shot
  tidak bisa dua-duanya.
- Emosi: tersenyum vs kesakitan → pisahkan per beat dengan pemicu.
- Gerak: diam vs berlari → urutkan waktunya.
- Musik: tentukan per rentang waktu, atau tambahkan saat edit.
- Posisi: kiri layar berarti menghadap kanan (dan sebaliknya). Jaga
  konsisten; karakter tidak bertukar sisi tanpa gerak yang terlihat.
- Pegangan: satu tangan vs dua tangan → tulis pergantiannya, atau pakai
  satu saja sepanjang shot.
- Cahaya & waktu: satu waktu (pagi / senja / malam) dan satu sumber
  cahaya utama. Hujan vs langit cerah, salju vs daun musim panas,
  low-key gelap vs terang merata — pilih satu.
- Lensa: wide vs latar sangat buram; handheld vs stabil sempurna;
  kulit alami vs flawless skin; video ponsel mentah vs cahaya studio.
- Produk: diam vs berputar; kaca mengilap vs doff; logo terbaca vs
  motion blur kuat; orbit 360° vs label selalu menghadap kamera.
- Manusia: lip-sync vs kepala menoleh jauh; selfie vs kedua tangan bebas;
  bicara santai vs naskah terlalu panjang untuk durasinya.

## 5. Emosi bertahap

Tulis tanda visualnya, bukan hanya nama emosi. Satu emosi dominan per
beat (2–3 detik), dan tiap perubahan wajib punya pemicu yang terlihat:
lawan melangkah → mata terangkat → alis turun. Jangan menumpuk shocked,
crying, angry, smiling dalam satu detik; beri waktu transisi. Wajah,
tubuh, dan napas harus mendukung emosi yang sama. Emosi campuran ditulis
berlapis: tekad dominan dengan sisa nyeri.

Urutan emosi habis terkena serangan (pilih 3–4 tahap untuk klip 10 detik):

1. Kaget — mata melebar, pupil mengecil, napas terhenti, mulut terbuka.
2. Sakit — satu mata menyipit, alis menekan, rahang / gigi mengatup,
   bahu menegang.
3. Goyah — lutut menekuk, berat tubuh ke belakang, bahu jatuh,
   senjata / tangan turun menahan luka atau tanah.
4. Sadar — kedip pelan, pandangan kembali ke lawan / sumber ancaman.
5. Bertekad — alis turun, tatapan mengunci lawan, genggaman mengencang,
   punggung tegak.
6. Fokus — napas keluar pelan, mata diam, kuda-kuda terkunci.

Beri jeda pemulihan yang terlihat; jangan langsung bangkit penuh. Bekas
cedera / lelah tetap terasa setelah bangkit: napas berat, lutut sedikit
goyah, keringat, debu, robekan. Pose akhir tidak tiba-tiba segar/netral.

## 6. Gerakan ringan ke berat

Rumusnya: ringan → sedang → anticipation → acceleration → impact →
follow-through → recovery. Ancang-ancang lambat, aksi utama cepat,
akhir melambat dan ditahan supaya terbaca.

- Ringan (isyarat mikro): mata bergerak, jari gemetar / mengepal,
  napas berubah, kepala menoleh / terangkat.
- Sedang: perpindahan berat badan, lutut menekuk, kaki menapak / geser,
  pinggul dan bahu berputar, tangan menumpu, senjata diangkat.
- Anticipation: tarik mundur / ancang-ancang ±0,5 detik sebelum aksi berat.
- Berat: berdiri, dash, lompat, pukulan / tebasan, benturan.
- Follow-through: rambut dan kain menyusul, lawan terdorong, debu naik.
- Recovery: pose ditahan, napas diatur, bekas akibat tetap terlihat.

Tenaga dirantai dari bawah: kaki → pinggul → torso → bahu → lengan →
tangan / alat, senjata menyusul terakhir. Tulis perpindahan berat badan
secara eksplisit (mis. dari lutut belakang ke kaki depan) dan sebab-akibat
yang jelas (benturan → lawan terdorong → debu naik).

Timing contoh, satu serangan utama:

- 5 detik: reaksi 0–0,7 · ringan 0,7–1,5 · anticipation 1,5–2,4 ·
  aksi berat + impact 2,4–3,1 · follow-through 3,1–4,0 · recovery 4,0–5,0.
- 10 detik: beri ruang lebih pada reaksi, pemulihan terkontrol, dan
  persiapan sebelum serangan balasan. Tetap satu serangan utama.

Posisi akhir shot harus menyambung ke shot berikutnya (bridge state):
pose, arah, sisi pegangan, dan suara diteruskan apa adanya.

## 7. Character lock

- Lampirkan referensi asli di tiap klip: seluruh badan, close-up wajah,
  dan senjata / prop khas bila ada. Frame terakhir klip sebelumnya hanya
  jembatan posisi, bukan pengganti referensi asli.
- Tulis item per item: wajah, bentuk mata, rambut (bentuk + warna),
  tanda khas, proporsi, pakaian, warna, aksesori beserta sisinya
  (kiri / kanan), senjata (jumlah, bentuk, tangan pemegang).
- Salin kalimat LOCK yang sama persis di setiap klip. Jangan parafrase;
  parafrase adalah sumber drift.
- Pisahkan ciri tetap dari kondisi berubah (luka, debu, robekan, keringat,
  emosi). Kondisi berubah dinyatakan dipertahankan bila kontinuitas
  memerlukannya.
- Bagian tubuh / pakaian / prop yang tidak terlihat di referensi ditulis
  eksplisit; jangan biarkan model mengarangnya.
- AVOID diarahkan pada perubahan wajah / rambut / pakaian, karakter
  tambahan, jari ekstra / genggaman menyatu, senjata ekstra / bengkok,
  dan karakter bertukar sisi.
- Wajah dan suara orang nyata hanya dipakai dengan izinnya.

## 8. Dialog

- Hanya baris di dalam kutip yang diucapkan. Tulis barisnya persis,
  satu pembicara jelas per baris.
- Dialog pendek. Satu baris per klip aksi; kalimat panjang tidak muat di
  shot aksi cepat. Hitung durasi bicara sebelum menulis timeline.
- Sertakan bahasa, nada, volume, jeda, dan napas. Untuk dialog Jepang,
  sertakan kana / kanji bila tool mendukung, plus romaji untuk pelafalan.
- Letakkan dialog di close-up / medium dengan wajah stabil dan mulut
  terlihat. Selesaikan minimal 1 detik sebelum kontak / impact
  (1,5 detik untuk kontak besar / flash). Mulut karakter lain tertutup
  dan diam.
- Gerak mulut hanya saat berbicara, berhenti saat diam. Setelah baris
  selesai, mulut menutup.
- Jangan tulis kata onomatope di bagian aksi; model bisa ikut
  mengucapkannya. Tulis sumber bunyi mekanisnya (besi beradu, kaca retak,
  langkah di tanah) di SOUND.
- Alur yang aman: teriakan nyeri singkat saat impact → napas berat saat
  pemulihan → satu kalimat tekad pendek sebelum membalas.
- Kalau lip-sync tool lemah, buat suara terpisah lalu gabungkan saat edit.

## 9. Kamera

- Wide untuk ruang, jarak, posisi, dan akibat serangan.
- Medium untuk bahasa tubuh, bangkit, dan kontak senjata / objek.
- Close-up hanya untuk emosi dan dialog.
- Low angle untuk dominasi / kebangkitan / ancaman.
- High angle untuk kerentanan.
- Over-the-shoulder untuk konfrontasi.
- Static / locked untuk ketegangan dan duel; hard cut untuk pindah shot.
- Push-in pelan untuk emosi / tekad; pull-back untuk skala; tracking
  mengikuti dash; pan / tilt mengikuti arah aksi; shake singkat hanya
  saat impact.
- Hindari orbit, circling, 360, zoom cepat, whip pan, dan handheld
  sebagai bawaan: risiko karakter berubah dan arah gerak terbalik naik.
  Whip pan hanya kalau storyboard yang disetujui mewajibkannya, dan
  tidak saat kontak.
- Jangan gabungkan banyak gerakan kamera dalam satu fase. Tentukan
  framing awal, gerakan, dan framing akhir.
- Kontak dikunci medium di tengah frame sebelum efek. Akibat fisik di
  skala siluet / ruang dulu, baru flash. Lutut dan berat badan memimpin.
- Menghindar dan near-miss membawa sebagian besar shot; kontak penentu
  hanya tanda baca. Brutal adalah kontak dan akibat, bukan kecepatan
  atau blur.
- Kejar-kejaran: kunci arah layar, yang dikejar duluan, pengejar di sisi
  yang sama, jarak dibaca dari landmark, bridge pose-arah-kecepatan-suara.
  Urutan kamera: over-shoulder ancaman, wide belakang kedalaman, tracking
  samping langkah kaki, kaki rendah, look-back emosi.
- FPP senjata / alat: geografi dulu, FPP 1–2,5 detik dengan grip, batang,
  ujung, dan target terbaca, lalu cut keluar mengikuti aksi.

## 10. Cabang per jenis video

Prinsipnya sama; yang berubah hanyalah hal yang di-lock.

### Anime

- LOCK: karakter item per item (bagian 7), gaya cel, palet.
- Flat two-tone cel shading, clean sharp line art, hard shadow edges,
  latar sederhana lebih gelap, satu arah cahaya.
- Kamera duel terkunci + hard cut (bagian 9), emosi bertahap (bagian 5),
  gerakan ringan ke berat (bagian 6), dialog Jepang (bagian 8).
- Unit produksi 10–15 detik / 2–3 beat; kontak / cel benchmark 3–5 detik.
  Pecah klip untuk lokasi baru, dialog rumit, karakter ketiga, atau
  transformasi.

### Realistis / fotorealistik

- LOCK: ciri subjek, tekstur, lokasi, arah cahaya.
- Wajib: sumber cahaya, jenis kamera (ponsel vs profesional),
  ketidaksempurnaan wajar, gerak sesuai fisika.
- Prioritaskan sebab-akibat, anatomi, kontak objek, cahaya alami,
  kontinuitas ruang / waktu. Buktikan realistis lewat material, bayangan,
  gerakan, dan reaksi lingkungan — bukan kata "realistis" berulang.

### Sinematik / film

- LOCK: karakter, kostum, palet warna, rasio layar, arah layar.
- Wajib: ukuran shot, lensa, cahaya, satu gerak kamera, niat emosi.
- Realistis ditambah pilihan visual yang disengaja: komposisi,
  lensa / framing, warna, cahaya, ritme shot. Jangan gabungkan banyak
  gerakan kamera atau gaya warna yang bertabrakan dalam satu fase.
- Contoh bersih: medium close-up 85mm, wanita berjaket merah di jendela
  kereta saat hujan malam, cahaya lampu peron hangat, slow push-in,
  palet teal redup, 2.39:1, 8 detik.

### Produk / iklan

- LOCK: bentuk, proporsi, ukuran relatif, bahan, warna, posisi label
  dan logo, tutup dan komponen. Pakai foto produk asli sebagai referensi.
  Kamera dan cahaya boleh berubah; produk tidak.
- Wajib: alas, pantulan, latar, shot utama. Jelaskan material dan
  perilaku refleksinya, posisi jari saat interaksi, label terbaca pada
  shot yang memerlukannya.
- Urutan efektif: reveal → fitur / demo → hero shot.
- Teks / logo lebih aman ditambahkan saat edit. Klaim iklan harus benar.
- Contoh: botol persis dari referensi diam di batu hitam basah, cahaya
  lembut menyapu kiri ke kanan, kamera terkunci, bentuk / warna / label
  tidak berubah, 1:1, 6 detik.

### Alam / hewan / landscape

- LOCK: spesies, corak, jumlah hewan, bentang alam, musim.
- Wajib: cuaca, waktu, arah angin, perilaku hewan yang wajar, skala.
  Fenomena utama dulu, lalu gerak tiap elemen menurut fisikanya: air
  mengikuti gravitasi, tumbuhan / hewan merespons angin sesuai massa
  dan anatomi.
- Jaga arah angin / aliran, posisi matahari, dan kondisi permukaan.
  Hewan liar tidak berperilaku seperti aktor.
- Rumus: fenomena → skala → cuaca → gerak alami → kamera → timing →
  kontinuitas.
- Contoh: wide aerial lembah pinus berkabut saat matahari terbit, sungai
  berkelok, drone meluncur maju perlahan, kabut bergerak ke kanan,
  kicau burung dan air jauh, tanpa musik, 16:9, 10 detik.

### Manusia (bicara / vlog / aktivitas)

- LOCK: wajah, rambut, pakaian, suara, ruangan, posisi benda. Pisahkan
  identitas dari kondisi berubah (ekspresi, lelah, basah, luka).
- Wajib: arah pandang, tugas tiap tangan, kalimat persis, bahasa, nada,
  titik kontak dengan objek.
- Emosi ditulis lewat perilaku terlihat; gerakan ringan ke berat berlaku
  sama. Rumus: identitas → niat → emosi → gerak tubuh → interaksi →
  dialog → kamera → kontinuitas.

## 11. Contoh prompt bersih (anime, 8 detik)

```text
LOCK: Use the exact characters from the reference images. Rin: short
black bob, amber eyes, small scar on left cheek, dark blue haori, white
shirt, black hakama, one katana. Enemy: tall man, plain white mask, long
dark gray coat, one straight sword. Faces, hair, outfits, proportions
and weapons unchanged.
SCENE: Night courtyard, moonlight from screen right. Rin kneels on
screen left facing right, both hands on her katana, tip touching the
ground. Enemy stands on screen right, three meters away, same flat ground.
ACTION: 0-3s Enemy takes one step. Rin exhales, lifts her eyes, brows
lowering. 3-5.5s Her front foot plants, weight shifts forward, she
rises, brief pause, blade drawn back. 5.5-8s Hips, shoulders, then
blade: one fast diagonal slash. Enemy blocks and slides back, dust
rises. Hold the blade lock.
CAMERA: 0-3s locked medium side view. Hard cut. 3-8s locked
medium-wide side view.
LIGHT: Moonlight from screen right, hard cel shadows.
SOUND: Wind, one footstep, one sharp steel clash. No music.
STYLE: Flat two-tone cel anime, clean line art, simple darker
background, 16:9, 8 seconds.
AVOID: extra fingers, fused grip, extra or bent blade, characters
swapping sides, camera orbit.
```

## 12. Audit 1 menit sebelum generate

Baca prompt sekali dari atas, jawab ya / tidak. Satu "tidak" = perbaiki
dulu, jangan generate.

- [ ] Yang harus konsisten sudah di-LOCK, dengan referensi bila ada?
- [ ] Tiap fakta ditulis sekali, di tempatnya (bagian 2)?
- [ ] Kata pujian kosong sudah diganti detail yang terlihat?
- [ ] Tiap shot satu aksi utama dan satu gerakan kamera?
- [ ] Waktu, cuaca, dan cahaya cocok satu sama lain?
- [ ] Posisi, arah hadap, sisi pegangan, dan tugas tangan konsisten?
- [ ] Tiap emosi punya pemicu, dan satu emosi dominan per beat?
- [ ] Gerak berat didahului gerakan ringan, tumpuan, dan anticipation?
- [ ] Timeline muat dalam durasi tool, termasuk buffer dialog sebelum kontak?
- [ ] Dialog muat, mulut terlihat, hanya baris kutip yang diucapkan?
- [ ] Bingkai cukup menampilkan aksi yang diminta?
- [ ] AVOID tidak melarang sesuatu yang diminta di atasnya?
- [ ] Kalimat LOCK sama persis dengan klip sebelumnya?
- [ ] Pose akhir menyambung ke shot / klip berikutnya?

## 13. QC sesudah generate

- Tonton normal, putar lambat, lalu periksa frame: awal, anticipation,
  sebelum kontak, kontak, sesudah kontak (+0,5 dan +1 detik), akhir.
- Cek: wajah / rambut / pakaian / proporsi sama; jari, genggaman, jumlah
  senjata / objek benar; arah gerak dan posisi kiri / kanan tidak
  terbalik; kontak terlihat tanpa tembus / meleleh; pose tidak tiba-tiba
  segar; dialog tepat, bibir sinkron, bunyi benturan pas; cahaya dan
  latar tidak berubah sendiri.
- Prioritas perbaikan: kejelasan cerita / aksi → identitas & anatomi →
  gerakan / fisika → blocking / kamera / kontinuitas → emosi → dialog /
  lip-sync → gaya / cahaya.
- Revisi prompt bila instruksi / timing / blocking kurang jelas.
  Generate ulang bila prompt sudah jelas tetapi wajah / tangan / kontak
  gagal. Pickup shot bila hanya sebagian rusak.
- Ubah satu variabel utama per iterasi supaya penyebab perbaikan terukur.
  Laporkan cacat duluan, baru kelebihan.

## 14. Gerbang generate

- Storyboard / paket prompt ditunjukkan dan dicek pengguna dulu.
- Generate hanya setelah pengguna bilang jalan untuk klip itu persis,
  di dalam batas akun, kuota, dan biaya yang disepakati.
- "Promptnya saja dulu, jangan generate" berarti tidak ada generate.
  Tawaran generate bukan persetujuan; diam bukan persetujuan.
- Sebelum membelanjakan kredit: sebut batasnya, uji shot paling berisiko
  dulu, satu generate, lalu QC. Tidak ada regenerate atau pembelian
  tanpa kata pengguna. Biaya tak terduga dilaporkan saat itu juga.
- Berhenti adalah berhenti: kata batal / tidak usah / berhenti
  mengalahkan instruksi jalan sebelumnya.
