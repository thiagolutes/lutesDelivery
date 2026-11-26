# LUTES Delivery

A fictional food-delivery website built with **plain HTML, CSS and JavaScript** — no frameworks.
It was one of my first front-end projects: the goal was to build a multi-page site with real interactions using only the browser's own APIs.

**Live:** https://lutes-delivery.vercel.app

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/deploy-Vercel-000000?logo=vercel&logoColor=white)

## Features

- **Product search** (`busca`) over a catalog of burgers, milkshakes, snacks and more, with prices and discounts calculated in JavaScript
- **Sign-up / profile** (`cadastro`): logged-in state, show/hide password and a profile photo that is resized on a `<canvas>` before being saved to `localStorage`
- **Orders** (`pedidos`): the selected product and a "recommended products" list kept in `localStorage` between pages
- **Stores**, **contact** and **about** pages
- Responsive layout with one stylesheet per page

## Pages

| Page | Files |
|---|---|
| Home | `index.html`, `style.css` |
| Search products | `busca.html/.css/.js` |
| Sign up | `cadastro.html/.css/.js` |
| Orders | `pedidos.html/.css/.js` |
| Stores | `lojas.html/.css` |
| Contact | `contato.html/.css/.js` |
| About us | `quem-somos.html/.css` |

## Running locally

No build step — open `index.html` in the browser, or serve the folder:

```bash
npx serve .
```

## What I'd do differently today

This was built early in my career. Today I'd move the catalog to an API (Spring Boot), use a component framework (Angular) and keep state in a proper store instead of `localStorage`.
