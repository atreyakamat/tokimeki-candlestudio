# Tokimeki Candle Studio website

Website for Tokimeki Candle Studio, a candle brand with a calm, Japan-inspired look. The idea behind it is "a gentle flutter of happiness".

## What's on it

- Home and about pages.
- A shop page and a page for each candle.
- A contact page.

## Status

Visitors can browse the shop but can't pay online. The contact form checks what people enter and writes it to the server log; it doesn't send an email yet. Connect it in `app/api/contact/route.ts`.

## Stack

Next.js 16, React, TypeScript, Tailwind CSS, Framer Motion and Lenis.

## Run it

```bash
npm install
npm run dev      # http://localhost:3000
npm run build
npm run lint
```
