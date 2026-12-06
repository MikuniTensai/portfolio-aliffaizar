# portfolio-aliffaizar

Situs portofolio pribadi Mochamad Yusuf (Ay) yang dibangun dari kode portofolio milik Alif Faizar (aliffaizar.com). Isinya sudah diganti dengan profil dan daftar aplikasi Ay, misalnya tautan Google Play untuk The Meet, Tebak Yuk, dan Escape From Labyrinth.

## Asal kode

Repo ini salinan milik Ay dari proyek portofolio aliffaizar.com (folder asalnya `aliffaizar.com-master`, nama paket di `package.json` masih `aliffaizar.com`). Hak atas desain dan kode aslinya tetap milik pembuatnya. Repo asli tidak menyertakan berkas lisensi; URL sumber dan lisensinya [perlu dilengkapi].

## Stack

Next.js 13.4 (App Router), React 18, TypeScript, Tailwind CSS 3, Headless UI, Heroicons, EmailJS untuk formulir kontak, react-syntax-highlighter.

## Menjalankan

```bash
npm install
npm run dev     # server pengembangan
npm run build
npm run start
npm run lint
```

## Struktur

- `src/app/`: layout dan halaman utama.
- `src/sections/`: bagian Hero, About, Portfolio, Contact.
- `src/components/`: kartu portofolio, daftar skill, navigasi, tampilan ala VS Code.
- `src/constants/index.ts`: data skill, daftar proyek, dan metadata situs.

## Status

[perlu dilengkapi]

Sebelumnya bernama `aliffaizar.com-master`.
