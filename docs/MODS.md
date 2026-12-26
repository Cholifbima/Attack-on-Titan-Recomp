# Making mods

*[Bahasa Indonesia ada di bawah](#cara-bikin-mod)*

Open the Recomp settings in the main menu, then the row Mods.

## 1. Take the pictures out

In the Models tab, pick a character or Titan and press Export, then Pictures. You get a zip with its pictures, this guide, and contoh_3d.png that shows how the model looks.

## 2. Edit them

Open the pictures in any drawing app, or give them to an AI. They are laid out flat like an unfolded paper model, so eyes, mouth and seams must stay where they are.

The file names may change, for example after a download from an AI. A picture that still has its name goes to its place at once; for any other the part is guessed and you only confirm. The size may be up to 2x the original, in the same shape (square stays square).

## Text for your AI

> This is a 3D game texture (UV map). Repaint it as [your idea]. Keep the layout exactly the same: every part, eye, mouth and edge stays in the same position and size. Fill the whole picture, no background, no text, no shadow, same aspect ratio.

For a face, send contoh_3d.png too, plus a photo or drawing of the face you want. Only use photos of people who agreed to it.

If the result has moved, put it over the original in a drawing app, shift it until the eyes and mouth match, then save.

## 3. Put them back

Press Import and pick the edited pictures (several at once is fine) or the zip. The model shows the result right away. Drag to turn it, pinch to zoom, press Compare to see old and new side by side.

Another way: pick the part on the right, then press Replace picture. Any file name will do.

## 4. Share it

Under My mods, press the pencil to give your mod a name, then the arrow to save it as a zip. Your friend only needs to press Import.

## Change the shape (Blender or AI)

Press Export, then 3D model. You get a GLB with the body, bones and pictures. In Blender: File, Import, glTF 2.0.

Every piece is an object of its own, for example in a soldier's uniform (seragam): atas1 is the jacket, bawah1 the trousers, kaki1 and kaki2 the boots. Delete an object and it is gone in the game. Change it and the new shape shows. Add an object, for example a hat, and it moves along with the nearest part of the body. Keep the names of the objects that were there, do not move the bones, and leave the arms stretched out.

The game has nothing under the clothes. If you delete the jacket, make a T-shirt or arms for the empty place.

Then File, Export, glTF 2.0, format GLB, without compression. Press Import here.

A whole new body from an AI works too: ask for a T-pose, GLB format, and few triangles (20 thousand is plenty, 150 thousand is the most). Bones are not needed, the game's own are used. Fingers and faces may then move a little stiffly.

## Good to know

Uniforms, badges and gear are used by many characters. A new picture for a uniform only shows on the character you had open. To put it on everyone, pick the part and press For everyone. It works for all four corps, so it stays when the story changes the uniform.

Holes in hair and cloaks come back by themselves, also when your app or AI saved the picture without transparency.

Mods never touch your save.

---

# Cara bikin mod

Buka Pengaturan Recomp di main menu, lalu baris Mod.

## 1. Ambil gambarnya

Di tab Model, pilih karakter atau Titan, lalu tekan Ekspor dan pilih Gambar. Hasilnya satu zip berisi gambarnya, panduan ini, dan contoh_3d.png yang menunjukkan bentuk modelnya.

## 2. Edit

Buka gambarnya di aplikasi gambar apa saja, atau kasih ke AI. Gambarnya terbentang datar seperti pola kertas lipat, jadi letak mata, mulut, dan jahitan harus tetap di tempatnya.

Nama file boleh berubah, misalnya hasil unduhan dari AI. Kalau namanya masih asli, gambarnya langsung terpasang di tempatnya. Kalau tidak, bagiannya ditebak dan kamu tinggal setujui. Ukurannya boleh sampai 2x aslinya, asal bentuknya sama (kotak tetap kotak).

## Teks untuk AI kamu

> This is a 3D game texture (UV map). Repaint it as [idemu]. Keep the layout exactly the same: every part, eye, mouth and edge stays in the same position and size. Fill the whole picture, no background, no text, no shadow, same aspect ratio.

Untuk wajah, kirim juga contoh_3d.png dan foto atau gambar wajah yang kamu mau. Pakai foto orang hanya kalau orangnya setuju.

Kalau hasilnya bergeser, tumpuk di atas gambar asli di aplikasi gambar, geser sampai mata dan mulutnya pas, lalu simpan.

## 3. Pasang lagi

Tekan Impor, lalu pilih gambar yang sudah diedit (boleh beberapa sekaligus) atau zipnya. Hasilnya langsung kelihatan di model. Geser untuk memutar, cubit untuk memperbesar, tekan Bandingkan untuk melihat yang lama dan baru berdampingan.

Cara lain: pilih bagiannya di sebelah kanan, lalu tekan Ganti gambar. Nama filenya bebas.

## 4. Bagikan

Di Mod saya, tekan pensil untuk memberi nama, lalu tekan panah untuk menyimpannya sebagai zip. Temanmu tinggal tekan Impor.

## Ubah bentuknya (Blender atau AI)

Tekan Ekspor, lalu pilih Model 3D. Hasilnya GLB berisi badan, tulang, dan gambarnya. Di Blender: File, Import, glTF 2.0.

Tiap potongan jadi benda sendiri, misalnya di seragam pasukan: atas1 jaket, bawah1 celana, kaki1 dan kaki2 sepatu. Hapus bendanya, di game ikut hilang. Ubah bentuknya, di game ikut berubah. Tambah benda baru, misalnya topi, nanti ikut bergerak dengan bagian badan terdekat. Nama benda yang sudah ada jangan diganti, tulangnya jangan digeser, dan tangannya biarkan terentang.

Di balik baju tidak ada badan. Kalau jaketnya dihapus, buatkan kaos atau lengan untuk mengisi tempat kosongnya.

Setelah itu File, Export, glTF 2.0, format GLB, tanpa kompresi. Lalu tekan Impor di sini.

Badan baru dari AI juga bisa: minta pose T, format GLB, dan segitiganya sedikit (20 ribu sudah cukup, paling banyak 150 ribu). Tidak perlu tulang, nanti dipakaikan tulang dari game. Jari dan wajahnya mungkin bergerak agak kaku.

## Perlu tahu

Seragam dan lencana dipakai banyak karakter. Gambar baru untuk seragam hanya muncul di karakter yang sedang kamu buka. Kalau mau dipakai semua orang, pilih bagiannya lalu tekan Untuk semua. Modnya berlaku di keempat pasukan, jadi tetap ada walau seragamnya ganti di cerita.

Bagian berlubang di rambut dan jubah kembali sendiri, juga kalau aplikasi atau AI menyimpannya tanpa transparan.

Mod tidak menyentuh save kamu.

