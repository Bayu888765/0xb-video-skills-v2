# 0xb Video Skills v2

Skill untuk agent AI yang membuat prompt dan QC video anime, supaya hasil
generate lebih konsisten: karakter tidak berubah-ubah, kamera terkunci,
gerakan menyambung, dan kredit generate tidak terbuang untuk klip yang
belum dicek.

Repo ini ditulis ulang dari nol sebagai teks baru (v2), merangkum SOP hasil
diskusi dan latihan: hierarki anti-tabrakan, gerbang generate, character
lock, storyboard 3x3, layout, kamera duel, dialog, QC empat buku, dan
label status bukti.

## Isi

- `skills/reference-locked-anime-video/SKILL.md` — skill utama, satu file
  mandiri.
- `skills/reference-locked-anime-video/skill.yaml` — metadata skill.

## Cara pakai

1. Salin folder `skills/reference-locked-anime-video/` ke folder skills
   agent kamu, atau tempel isi `SKILL.md` sebagai instruksi.
2. Skill ini memandu prompt dan QC. Skill ini tidak generate video sendiri;
   agent tetap butuh tool video dan kredit.
3. Aturan terpenting: storyboard dicek dulu, generate hanya setelah
   pengguna bilang jalan, dan setiap bahan diskusi wajib ada sumbernya.

## Aturan sumber (wajib)

Diskusi juga harus ada sumbernya, jangan asal. Setiap klaim, contoh, atau
aturan baru yang mau masuk SOP wajib menyebut sumbernya (link, dokumen,
atau hasil uji yang bisa ditunjuk). Bahan tanpa sumber tidak masuk SOP;
statusnya paling tinggi "Contoh" atau "Belum terbukti", bukan "Terbukti".

## Status bukti

Dokumen ini jujur soal bukti: sebagian aturan sudah terbukti dari kegagalan
nyata, sebagian baru contoh, dan sebagian belum terbukti sampai ada satu
klip bersih hasil generate yang lulus QC penuh. Label status ada di dalam
`SKILL.md`.
