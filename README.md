# ADA — Yağlı Boya Portfolyo (Demo / Vitrin)

Kaynak dosyaları için [sanat-portfolyo.zip](./sanat-portfolyo.zip) arşivini indirip çıkarın.

**Fine-art portfolyo arayüz demosu** — gerçek bir sanatçı sitesi değildir; benzer projelerin görsel ve teknik kapasitesini göstermek için yayınlanır.

## Teknoloji

- Next.js 15 (App Router), TypeScript, Tailwind CSS, Framer Motion, Lucide Icons

## Kurulum

```bash
npm install
cp .env.example .env.local   # isteğe bağlı: production URL
npm run dev
```

## Yapılandırma (deploy öncesi)

Tüm vitrin metinleri ve iletişim bilgileri tek dosyada:

**`src/config/site.ts`**

- `NEXT_PUBLIC_SITE_URL` — canlı domain (OG, sitemap, robots)
- **İletişim:** `src/components/home/ContactSection.tsx`

## Komutlar

| Komut | Açıklama |
|--------|----------|
| `npm run dev` | Geliştirme |
| `npm run build` | Production derlemesi |
| `npm run start` | Production sunucusu |

## Görseller

`public/artworks/` içinde yalnızca **WebP** dosyaları kullanılır (`demo1.webp` … `demo5.webp`). Yeni PNG ekledikten sonra `npm run optimize:artworks` ile WebP üretebilirsiniz.

## Deploy

1. `npm run build` başarılı olmalı  
2. Vercel / Netlify: Next.js, build `npm run build`  
3. Ortam değişkeni: `NEXT_PUBLIC_SITE_URL=https://...`

## Lisans

Demo görseller ve metinler vitrin amaçlıdır. Site kodu proje sahibinin kullanımına yöneliktir.
