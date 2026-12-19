<div align="center">

<a href="https://oopsy.info"><img src="screenshots/hero.png" alt="oopsy — homepage" width="100%" /></a>

# oopsy! — Blind Box & Pop Art Collectibles Store

**_Right To Be Wrong, Right To Be Imperfect._**

A production e-commerce platform for designer plush toys, blind boxes and keychains —
designed, built and deployed **end-to-end by one developer**.

<a href="https://oopsy.info"><img src="https://img.shields.io/badge/🌐%20LIVE%20DEMO-oopsy.info-F26B21?style=for-the-badge&labelColor=2B1E16" /></a>
<img src="https://img.shields.io/badge/STATUS-IN%20PRODUCTION-F26B21?style=for-the-badge&labelColor=2B1E16" />
<img src="https://img.shields.io/badge/ROLE-SOLO%20FULL--STACK-F26B21?style=for-the-badge&labelColor=2B1E16" />

<br/>

<img src="https://img.shields.io/badge/Next.js%2014-2B1E16?style=flat-square&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/React-2B1E16?style=flat-square&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/TypeScript-2B1E16?style=flat-square&logo=typescript&logoColor=3178C6" />
<img src="https://img.shields.io/badge/Tailwind%20CSS-2B1E16?style=flat-square&logo=tailwindcss&logoColor=06B6D4" />
<img src="https://img.shields.io/badge/NestJS-2B1E16?style=flat-square&logo=nestjs&logoColor=E0234E" />
<img src="https://img.shields.io/badge/Prisma-2B1E16?style=flat-square&logo=prisma&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-2B1E16?style=flat-square&logo=postgresql&logoColor=4169E1" />
<img src="https://img.shields.io/badge/Redis%20%2B%20BullMQ-2B1E16?style=flat-square&logo=redis&logoColor=DC382D" />
<img src="https://img.shields.io/badge/Docker-2B1E16?style=flat-square&logo=docker&logoColor=2496ED" />
<img src="https://img.shields.io/badge/Nginx-2B1E16?style=flat-square&logo=nginx&logoColor=009639" />

</div>

> [!NOTE]
> This is a **showcase repository**. The source code of oopsy is private because it runs a real business.
> Screenshots, architecture and technical notes below describe the actual production system.
> Happy to walk through the code in an interview — see [Contact](#-contact).

---

## 📌 Table of Contents

- [About the project](#-about-the-project)
- [Screenshots](#-screenshots)
- [Features](#-features)
- [System architecture](#-system-architecture)
- [Database design](#-database-design)
- [Technical highlights](#-technical-highlights)
- [Tech stack](#-tech-stack)
- [My role](#-my-role)

---

## 🧸 About the project

**oopsy** is a Vietnamese brand of "imperfect" designer collectibles — plush toys, blind boxes and keychains
built around characters with their own stories. The website is the brand's main sales channel: customers browse
characters and series, buy online, pay by QR (PayOS) or cash on delivery, and earn **OopsCoin** through a
tiered loyalty program called **OopsGang**.

I built the whole platform myself: product & UX decisions, the storefront, the admin dashboard, the REST API,
the database, background jobs, payment integration and the VPS deployment.

| | |
|---|---|
| 🧩 **25** backend feature modules | 🗃️ **45** database models · **40+** migrations |
| 📄 **~50** storefront & admin pages | ⚙️ **5** background job processors |

---

## 📸 Screenshots

### Storefront

| Home — OopsGang loyalty campaign | Product detail with size variants |
|:-:|:-:|
| <img src="screenshots/home-oopsgang.png" /> | <img src="screenshots/product-detail.png" /> |
| **Category landing page** | **Character collection page** |
| <img src="screenshots/category.png" /> | <img src="screenshots/character-detail.png" /> |
| **All products with filters** | **OopsCoin & membership program** |
| <img src="screenshots/products.png" /> | <img src="screenshots/oopscoin.png" /> |

### Mobile-first experience

<p align="center">
  <img src="screenshots/mobile-home.png" width="30%" />
  &nbsp;
  <img src="screenshots/mobile-characters.png" width="30%" />
  &nbsp;
  <img src="screenshots/mobile-product.png" width="30%" />
</p>

<details>
<summary><b>🏬 Brand story page</b></summary>
<br/>
<img src="screenshots/about.png" />
</details>

---

## ✨ Features

<table>
<tr>
<td valign="top" width="50%">

### 🛍️ Customer

- **Accounts** — sign up with email OTP verification, Google sign-in, password reset by OTP
- **Shopping** — browse by category, series and character; size variants; search that works **with or without Vietnamese accents**
- **Cart & wishlist** — persistent cart, wishlist (also for guests), **restock alerts** for sold-out items
- **Checkout** — **PayOS** QR bank transfer or cash on delivery, guest checkout, address book with **Google Maps** pin
- **Order tracking** — order history, status timeline, order lookup for guests
- **OopsGang loyalty** — membership tiers with **cashback in OopsCoin**, coins usable at checkout, coin expiry
- **Voucher wallet** — claimable coupons, tier-exclusive codes, automatic **birthday gifts**
- **Content** — character stories, brand journey, blog, reviews, feedback form
- **Bilingual UI** — Vietnamese / English

</td>
<td valign="top" width="50%">

### 🛠️ Admin dashboard

- **Overview** — revenue & traffic analytics with charts
- **Catalog** — products, variants, images, series, categories
- **Inventory** — stock per warehouse with a full change log
- **Orders** — status workflow, payments, refunds, shipments
- **Customers** — profiles, membership tiers, OopsCoin balance
- **Marketing** — coupons with approval flow, member perks, homepage CMS (hero banners, featured items)
- **Content** — blog editor (rich text), review moderation, feedback inbox
- **Security** — role-based admin accounts and an **audit log** of admin actions

</td>
</tr>
</table>

---

## 🏗️ System architecture

```mermaid
flowchart LR
    U(["👤 Customer / Admin<br/>browser · mobile"]) -->|HTTPS| N

    subgraph VPS["🐳 VPS · Docker Compose"]
        N["Nginx<br/>reverse proxy · SSL (Let's Encrypt)"]
        F["Next.js 14<br/>storefront + admin"]
        A["NestJS REST API<br/>/api · Swagger docs"]
        W["BullMQ worker<br/>background jobs"]
        P[("PostgreSQL")]
        R[("Redis<br/>queues · cache")]

        N --> F
        N --> A
        F --> A
        A --> P
        A -->|enqueue jobs| R
        W --> R
        W --> P
    end

    A <-->|create payment · signed webhook| PO["💳 PayOS"]
    A --> GO["🔑 Google OAuth"]
    W --> RS["✉️ Resend<br/>transactional email"]
    F -.->|signed direct upload| C["🖼️ Cloudinary"]
    F --> GM["🗺️ Google Maps"]
```

- **Two Node processes from one codebase** — the API (`main.ts`) serves requests, while a separate **worker** (`main-worker.ts`) consumes queues, so slow jobs never block customers.
- **Everything ships as containers** — Nginx, frontend, API, worker, PostgreSQL and Redis run together with Docker Compose; SSL certificates renew automatically with Certbot.

---

## 🗃️ Database design

45 Prisma models in total. A simplified view of the core commerce & loyalty domain:

```mermaid
erDiagram
    USER ||--o| CART : has
    USER ||--o{ ORDER : places
    USER ||--o{ USER_VOUCHER : owns
    USER ||--o{ OOPSCOIN_LEDGER_ENTRY : earns_spends
    USER }o--o| MEMBERSHIP_TIER : belongs_to
    USER ||--o{ REVIEW : writes
    USER ||--o| WISHLIST : keeps

    CATEGORY ||--o{ PRODUCT : groups
    SERIES ||--o{ PRODUCT : contains
    PRODUCT ||--o{ PRODUCT_VARIANT : "has sizes"
    PRODUCT ||--o{ INVENTORY : stocked_in
    WAREHOUSE ||--o{ INVENTORY : holds

    CART ||--o{ CART_ITEM : contains
    ORDER ||--o{ ORDER_ITEM : contains
    PRODUCT_VARIANT ||--o{ ORDER_ITEM : "sold as"
    ORDER ||--o{ PAYMENT : paid_by
    PAYMENT ||--o{ REFUND : refunded_by
    ORDER ||--o| SHIPMENT : shipped_by
    COUPON ||--o{ USER_VOUCHER : issued_as
    ORDER ||--o{ OOPSCOIN_LEDGER_ENTRY : generates
```

---

## 🧠 Technical highlights

<details open>
<summary><b>💰 OopsCoin as an append-only ledger</b></summary>

Instead of storing a single "balance" number, every coin movement — cashback earned, coins spent at checkout,
refunds when an order is cancelled, expiry — is written as a **ledger entry** linked to its order.
The ledger is the source of truth (the balance on the user is only a cache for fast reads), so every coin is auditable and the balance can always be recomputed. Order + coin
changes run inside **database transactions** so a failed checkout never leaves coins half-spent.
</details>

<details open>
<summary><b>💳 Payment confirmation by verified webhook</b></summary>

PayOS calls a public webhook for every transaction. The endpoint does not trust the caller —
it **verifies the payload signature with the account's checksum key** before marking an order as paid.
Order and payment records are created together in a single transaction.
</details>

<details open>
<summary><b>⚙️ Background jobs with BullMQ</b></summary>

A dedicated worker process handles work that should not slow down a request:
sending emails, **birthday gifts**, **expiring old OopsCoin**, **cleaning abandoned carts** and issuing
**quarterly tier-retention vouchers** to loyal members at the start of each quarter.
</details>

<details open>
<summary><b>🖼️ Direct-to-Cloudinary uploads</b></summary>

The API only **signs** an upload request with a restricted set of parameters; the browser then uploads the file
straight to Cloudinary. Images never pass through the server, which keeps the VPS light and prevents
unauthorised uploads to the media account.
</details>

<details open>
<summary><b>🔎 Vietnamese search without accents</b></summary>

Customers often type without diacritics ("thu bong" instead of "thú bông"). The PostgreSQL
`unaccent` extension lets search match both forms.
</details>

<details open>
<summary><b>🛡️ API hardening</b></summary>

JWT access tokens with a refresh token in a cookie, Google OAuth via Passport, global DTO validation (class-validator),
**rate limiting** with `@nestjs/throttler`, role-based admin guards, an admin audit log and
auto-generated **Swagger** API documentation.
</details>

---

## 🧰 Tech stack

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js 14 (App Router), React, TypeScript, Tailwind CSS, TanStack Query, Zustand, next-intl, Tiptap, Recharts |
| **Backend** | NestJS, TypeScript, Prisma ORM, Passport (JWT · Google OAuth), class-validator, Zod, Swagger |
| **Data** | PostgreSQL, Redis |
| **Async** | BullMQ worker, NestJS event emitter |
| **Integrations** | PayOS, Resend, Cloudinary, Google Maps, Google OAuth |
| **DevOps** | Docker, Docker Compose, Nginx, Let's Encrypt (Certbot), VPS |

---

## 👨‍💻 My role

**Solo developer — 100% of the project.**

- Turned the brand's needs into features, data model and UX flows
- Built the storefront and admin dashboard (Next.js)
- Designed the REST API and the 45-model PostgreSQL schema (NestJS + Prisma)
- Integrated payments, email, media storage, maps and Google sign-in
- Set up the Dockerised production environment on a VPS and keep it running

---

## 📬 Contact

**Trịnh Minh Hoàng** — Full-Stack Developer

<a href="mailto:trinhminhhoang2004@gmail.com"><img src="https://img.shields.io/badge/Gmail-trinhminhhoang2004-F26B21?style=for-the-badge&logo=gmail&logoColor=white&labelColor=2B1E16" /></a>
<a href="https://www.linkedin.com/in/trinhminhhoang"><img src="https://img.shields.io/badge/LinkedIn-trinhminhhoang-F26B21?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=2B1E16" /></a>
<a href="https://www.facebook.com/hoang.trinh.680367"><img src="https://img.shields.io/badge/Facebook-Hoang%20Trinh-F26B21?style=for-the-badge&logo=facebook&logoColor=white&labelColor=2B1E16" /></a>
<a href="https://github.com/hoangtmse183217"><img src="https://img.shields.io/badge/GitHub-hoangtmse183217-F26B21?style=for-the-badge&logo=github&logoColor=white&labelColor=2B1E16" /></a>

<sub>All product images, characters and the oopsy brand belong to oopsy. Screenshots taken from the live site at oopsy.info.</sub>
