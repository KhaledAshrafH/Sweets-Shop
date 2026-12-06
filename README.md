<div align="center">

<img src="assets/Sweets-Shop-cover-rounded.png" alt="Sweets Shop cover" width="100%" />

# Sweets Shop

**A candy-pink storefront for a sweets shop in pure HTML and CSS, rebuilt from a reference design: Pacifico headings, a category bar, a cupcake gallery, two promo banners and featured and best-selling products.**

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS3" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/sweets-shop"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/Sweets-Shop/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**Sweets Shop** is a one-page storefront for a sweets and bakery shop, written in plain HTML and CSS. Like [MStore](https://github.com/KhaledAshrafH/MStore), it was built to match a **reference design**, kept in [`Images/Requires/`](Images/Requires). The page uses a pink textured background, the **Pacifico** script font for headings, a white category band with three large cupcake photos, two promo banners, and two rows of framed products.

| | |
|---|---|
| 🍬 **Header** | "Sweets" logo in Pacifico, with Contact / Site Mark / Book Mark links |
| 🧭 **Categories** | Candy · Bon Bons · Chewy&Soft Sweets · Choclates · Cough Sweets |
| 🧁 **Gallery** | Three 400 × 400 cupcake photos across a white band |
| 🎉 **Promos** | Two 500 × 200 banners |
| 🛍️ **Products** | *Features Products* and *Best Sellers*: 4 framed photos each, with name and price |
| 🔗 **Footer** | Categories · Information · My Account · Contact Us |
| 📦 **Dependencies** | Pacifico from Google Fonts; no JavaScript |

## 📸 Screenshots

**Reference design vs. this build**, same window width:

<p align="center">
  <img src="assets/reference-vs-build.png" alt="Side-by-side: the reference design screenshot and the built page, with the same Sweets logo, category bar and cupcake photos" width="100%" />
</p>

<details>
<summary><b>Full page</b> (1349 px wide)</summary>

<p align="center">
  <img src="assets/store.png" alt="Full Sweets Shop page: header, category bar, cupcake gallery, promo banners, featured products, best sellers and footer" width="80%" />
</p>
</details>

## 🧱 Page Layout

```mermaid
flowchart TB
    A["h1 Sweets · h2 links"] --> B["header (white band)<br/>category nav · 3 cupcake photos"]
    B --> C["section.offer<br/>2 promo banners"]
    C --> D["Features Products<br/>4 framed products"]
    D --> E["Best Sellers<br/>4 framed products"]
    E --> F["footer<br/>4 Pacifico links"]
```

> [!NOTE]
> **It is a static mock-up.** All links point to `#` and there is no cart or JavaScript. Every product shows the same placeholder price, **$128.96**.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Markup** | HTML5 (one page) |
| **Styling** | CSS3: Flexbox rows, full-page textured background, framed product photos |
| **Fonts** | Pacifico (Google Fonts), System sans-serif for product names and prices |
| **Assets** | Product and banner photos in `Images/`, Reference design in `Images/Requires/` |

## 📁 Project Structure

```text
Sweets-Shop
├── Index.html            # the whole page
├── Css/
│   ├── Style.css         # layout, fonts and colours
│   └── all.min.css       # Font Awesome (unused)
├── Images/
│   ├── back.jpg          # pink textured background
│   ├── *.jpg, *.png      # cupcakes, banners, products
│   └── Requires/         # reference design: req1–req4 screenshots
└── webfonts/             # Font Awesome fonts (unused)
```

## 🚀 Getting Started

```bash
git clone https://github.com/KhaledAshrafH/Sweets-Shop.git
cd Sweets-Shop
```

Open `Index.html` in a browser. It needs an internet connection for the Pacifico font. A window about 1350 px wide shows the page as designed.

## 📄 License

Distributed under the **Apache-2.0 License**. See [`LICENSE`](LICENSE) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
