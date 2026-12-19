# Stan — Digital Garden

Repositori ini adalah **Obsidian Vault** yang dipublikasikan otomatis sebagai **Digital Garden** menggunakan **Quartz v5** dan **GitHub Pages**.

- **Situs Live:** https://fhmdr.github.io/stan/
- **Status Deploy:** [GitHub Actions](https://github.com/fhmdr/stan/actions)

## Struktur Repositori

```text
.
├── .github/workflows/deploy.yml   # Workflow build & deploy Quartz v5 ke GitHub Pages
├── .obsidian/                     # Konfigurasi vault & plugin Obsidian (obsidian-git)
├── quartz/                        # Aset & kustomisasi tampilan (icon.png, custom.scss)
├── quartz.config.yaml             # Konfigurasi utama Quartz v5
├── index.md                       # Halaman beranda situs
└── README.md                      # Dokumentasi repositori (diabaikan saat build web)
```

## Cara Menulis & Publikasi

1. Buka folder repositori ini sebagai vault di aplikasi **Obsidian**.
2. Tulis atau edit catatan Markdown (`.md`) seperti biasa.
3. Simpan perubahan dan lakukan push ke branch `main` (otomatis melalui plugin **Obsidian Git**, atau manual via `git push`).
4. GitHub Actions akan otomatis mem-build dan men-deploy perubahan ke https://fhmdr.github.io/stan/.

### Kontrol Privasi

- Tambahkan `draft: true` pada frontmatter catatan agar tidak dipublikasikan ke web.
- Letakkan catatan di dalam folder `private/` atau `templates/` agar diabaikan oleh Quartz (`ignorePatterns` di `quartz.config.yaml`).

> **Catatan:** Karena repositori ini bersifat publik, jangan menyimpan kata sandi, API key, atau data sensitif di dalamnya.

## Kustomisasi

- **Pengaturan situs, tema, dan plugin:** Edit `quartz.config.yaml`.
- **Gaya tampilan (CSS/SCSS):** Edit `quartz/styles/custom.scss`.
- **Ikon situs (favicon):** Ganti `quartz/static/icon.png`.
