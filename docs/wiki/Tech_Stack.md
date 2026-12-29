# Tech Stack

> **Özet:** Ramis ERP'nin kullandığı tüm teknolojiler, kütüphaneler ve araçların detaylı listesi. Backend Python/Django, Frontend TypeScript/Next.js ekosistemi üzerine kuruludur.
> **Kütüphaneler:** Django, Next.js, PostgreSQL, Redis, Celery, Docker
> **Bağlantılar:** [[Mimari_Genel_Bakis]], [[Deployment]], [[Django_Settings]], [[WebSocket_Architecture]]

---

## Backend

| Teknoloji | Versiyon | Kullanım |
|-----------|----------|----------|
| Python | 3.x | Ana dil |
| Django | 6.0 | Web framework |
| Django REST Framework | - | REST API |
| Daphne | - | ASGI sunucu (üretimde `DAPHNE_INSTANCES` 1–4, nginx `least_conn`) |
| Django Channels | - | WebSocket — bkz. [[WebSocket_Architecture]] |
| channels_redis | - | WS channel layer |
| SimpleJWT | - | JWT kimlik doğrulama |
| Celery | - | Arka plan görevler |
| PostgreSQL | 16 | Veritabanı |
| Redis | 7 | Cache, WS layer, Celery broker |
| WeasyPrint | - | PDF oluşturma (fatura) |
| openpyxl | - | Excel raporlama |
| python-escpos / pyusb | - | ESC/POS termal yazıcı |
| Jinja2 | - | Şablon motoru (raporlar) |
| Pillow | - | Görsel işleme |
| django-cors-headers | - | CORS yönetimi |
| django-filter | - | QuerySet filtreleme |
| psycopg2-binary | - | PostgreSQL sürücü |

## Frontend

| Teknoloji | Versiyon | Kullanım |
|-----------|----------|----------|
| TypeScript | 5.9 | Ana dil (TS 7 native derleyici: ekosistem desteği bekleniyor, peer aralıkları `<6.1.0`) |
| Next.js | 16.5 | React framework (App Router) |
| React | 19.3 | UI kütüphanesi |
| TailwindCSS | 4.x | Stil sistemi |
| Zustand | 5.x | State yönetimi |
| TanStack React Query | 5.x | Sunucu state / veri çekme |
| Axios | 1.23 | HTTP istemci — bkz. [[API_Client]] |
| Shadcn/ui + Base UI | - | UI bileşen kütüphanesi (`@base-ui/react`; Radix'ten göç edildi) |
| Lucide React | 1.x | İkon seti |
| Recharts | 3.x | Grafik / chart |
| Sonner | 2.x | Toast bildirimleri |
| Serwist | 9.x | PWA / Service Worker |
| Zod | 4.x | Şema doğrulama |
| date-fns | 4.x | Tarih işleme |
| dnd-kit | - | Sürükle-bırak |
| class-variance-authority | - | Bileşen varyant yönetimi |
| fast-deep-equal | - | Derin eşitlik kontrolü |
| React Intersection Observer | 11.x | Lazy loading / infinite scroll sentinel (`useInView`) |

## Altyapı

| Teknoloji | Kullanım |
|-----------|----------|
| Docker Compose | PostgreSQL + Redis yerel geliştirme |
| systemd | Production servis yönetimi |
| Nginx | Reverse proxy (production) |
| GTK4 / Libadwaita | Masaüstü yardımcı araçları |
| crontab | Otomatik yedekleme zamanlama |

## Geliştirici Araçları

| Araç | Kullanım |
|------|----------|
| ESLint 9 | Kod kalitesi (frontend) — flat config (`eslint.config.mjs`), script: `eslint .` (`next lint` Next 16.5'te kaldırıldı) |
| Vitest 5 | Frontend unit testleri (`npm run test:unit`, node ortamı) |
| pytest | Backend testleri |
| Turbopack | Next.js hızlı geliştirme modu |
| React Compiler (babel-plugin) | Otomatik memoization |

## Bağımlılık Güncelleme Notu (2026-12-29)

Frontend paketleri son minor/patch sürümlerine güncellendi (Next 16.5.3, React 19.3.1, axios 1.23, TanStack Query 5.109, next-intl 4.17.5 vb.) ve iki major alındı: **vitest 5**, **react-intersection-observer 11**. Bilinçli bekletilen major'lar:

| Paket | Mevcut | Hedef | Bekletme nedeni |
|-------|--------|-------|-----------------|
| ESLint | 9.39 | 10 | `eslint-config-next` içindeki `eslint-plugin-react` peer aralığı `^9.7`'de bitiyor |
| TypeScript | 5.9 | 7 | TS 7 (Go/native) ekosistem desteği yok: `eslint-config-next` ve `typescript-eslint` peer `<6.1.0`; gerçekçi geçiş adımı TS 6.0 |

Uyum düzeltmeleri: `overrides.postcss` → `$postcss` referansı; `usePosDataSync` ref güncellemesi `useEffect` içine taşındı (`react-hooks/refs`); `createAvailability` açık `Promise<AxiosResponse>` dönüş tipi aldı (axios 1.23 `AxiosResponse` generic değişikliği, bkz. [[API_Client]]).
