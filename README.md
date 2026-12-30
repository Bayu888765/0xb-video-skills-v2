# 0xb Video Skills v2

Skill untuk agent AI yang membuat prompt dan QC video, supaya hasil
generate lebih konsisten: karakter tidak berubah-ubah, kamera terkunci,
gerakan menyambung, dan kredit generate tidak terbuang untuk klip yang
belum dicek.

Repo ini ditulis ulang dari nol sebagai teks baru (v2), merangkum SOP hasil
diskusi dan latihan: hierarki anti-tabrakan, gerbang generate, character
lock, storyboard 3x3, layout, kamera duel, dialog, QC empat buku, dan
label status bukti.

## Isi

- `skills/reference-locked-anime-video/SKILL.md` — skill prompt dan QC
  video anime, satu file mandiri.
- `skills/reference-locked-anime-video/skill.yaml` — metadata skill.
- `skills/video-prompt-universal/SKILL.md` — skill prompt video semua
  jenis (anime, realistis, sinematik, produk, alam, manusia): template
  lock/scene/action/camera/light/style/avoid, anti pengulangan, anti
  kontradiksi, emosi bertahap, gerakan ringan ke berat, character lock,
  dialog, dan audit 1 menit sebelum generate.
- `skills/video-prompt-universal/skill.yaml` — metadata skill.

## Cara pakai

1. Salin folder skill yang kamu butuhkan dari `skills/` ke folder skills
   agent kamu, atau tempel isi `SKILL.md`-nya sebagai instruksi.
2. Skill ini memandu prompt dan QC. Skill ini tidak generate video sendiri;
   agent tetap butuh tool video dan kredit.
3. Aturan terpenting: storyboard dicek dulu, generate hanya setelah
   pengguna bilang jalan.

## Status bukti

Dokumen ini jujur soal bukti: sebagian aturan sudah terbukti dari kegagalan
nyata, sebagian baru contoh, dan sebagian belum terbukti sampai ada satu
klip bersih hasil generate yang lulus QC penuh. Label status ada di dalam
`SKILL.md`.
