# Crave Street

**GOOD FOOD • GOOD MOOD • TOGETHER ALWAYS**

Crave Street is a real fast-food restaurant running a complete, full-stack ordering and management system — not a demo. Customers order online, and the restaurant runs the whole operation on it: orders, kitchen, delivery, and admin.

**Live website:** https://crave-street-website-v1.vercel.app

**Android app:** download it from the website (Crave On The Go section) — v8.0.0, Android 7.0+.

## What it does

- **For customers** — browse the menu, build a cart, checkout with cash on delivery or cash at counter, track the order live, reorder favourites, save addresses, and leave reviews.
- **For the operator** — a live order terminal with new-order alerts, one persistent order popup with a NEXT STEP flow, customer lookup, and POS billing.
- **For the kitchen** — a kitchen display that shows incoming orders, marks them READY, and auto-refreshes.
- **For delivery** — riders get assigned orders, see delivery details, and mark deliveries complete.
- **For the admin** — products, categories, offers, coupons, gallery, content, staff, customers, inventory, reports, and settings.

## How ordering works

1. Customer places an order on the website or the Android app.
2. The operator accepts it — it goes straight to the kitchen.
3. The kitchen prepares it and marks it READY. The operator cannot move it forward before that.
4. A delivery rider is assigned before the order can go out for delivery.
5. The customer tracks every step live.

## Tech

- **Website:** Next.js 16, React 19, Tailwind CSS v4, Supabase (Postgres + Auth + Storage)
- **Android app:** Flutter, using the website's own API as its backend
- **Payments:** Cash on Delivery / Cash at Counter, plus manual EasyPaisa / JazzCash

## Screenshots

### Website — desktop

![Crave Street website — homepage, desktop](screenshots/homepage-desktop.png)

### Website — mobile

![Crave Street website — homepage, mobile](screenshots/homepage-mobile.png)

More screenshots (menu, app screens) are coming with the v1.0 launch.

## About

Crave Street is a fast-food point built around big flavours, loaded favourites, and good vibes made for sharing — for friends, families, students, couples, and groups.

This repository is the public showcase. The full source code lives in a private repository.
