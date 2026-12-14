# abigailpucylowski.com

Personal portfolio of **Abigail “Abi” Pucylowski**: projects in hardware, AI and data.

🌐 **Live site:** [abigailpucylowski.com](https://abigailpucylowski.com) · 💼 [LinkedIn](https://www.linkedin.com/in/abi-pucylowski/)

## What’s on the site

- **CookSafe**: a stove safety monitor built at MIT Beaver Works Summer Institute (Microelectronics, 2026). It combines stove temperature, cooking time and time since last motion into one safety score. I built the whole app and helped design parts in CAD. Finalist, high school category, 2026 IEEE SSCS Arduino Contest.
- **Safe Eats**: an LLM chatbot that finds restaurants for people with up to seven dietary restrictions at once (Kode With Klossy AI & ML, 2025). [Try it on Hugging Face](https://huggingface.co/spaces/SafeEats/KWK_lesson_11_edited).
- **Wildfires & the air at Stanford**: a data-driven feature from The Stanford Daily Summer Tech Workshop (2025), shown in the paper’s [summer exhibition](https://stanforddaily.com/2025/09/05/summer-workshop-exhibition-the-combined-future-of-technology-and-journalism/).
- **The Tech Effect**: data visualizations on social media and teen mental health (Kode With Klossy Data Science, 2024).
- **Programs**: Kode With Klossy Data Science (2024) and AI & Machine Learning (2025), The Stanford Daily Summer Tech Workshop (2025), MIT Beaver Works Summer Institute Microelectronics (2026), and the invitation-based MIT BWSI FORGE Generative AI course (current).
- **Homeschool Girls STEM**: the program I founded to support and encourage homeschooled girls in STEM.
- **FIRST Robotics**: Safety Captain for Wingspan, FRC Team 7431, plus CAD work in Onshape.
- **Bookshelf** (`books.html`): books Abi has learned from and books she reads for fun, displayed on a wooden bookshelf.
- **Recognition**: certificates from MIT BWSI, IEEE SSCS, Kode With Klossy and The Stanford Daily.

## How it’s built

A plain static site with no build step, hosted free on **GitHub Pages**.

| File | Purpose |
| --- | --- |
| `index.html` | All page content |
| `styles.css` | Layout, colors and fonts (Fraunces, Inter, JetBrains Mono from Google Fonts) |
| `books.html` / `books.css` | The bookshelf page. Covers load from Open Library by ISBN; if one is missing, a designed cover shows instead |
| `assets/` | Project photos, diagrams and certificate images |
| `CNAME` | Tells GitHub Pages to serve the site at `abigailpucylowski.com` |

## Editing the site

1. Open `index.html` on GitHub and click the ✏️ pencil icon.
2. Change the text, then click **Commit changes**.
3. GitHub Pages republishes automatically in about a minute.

To add an image, upload it into `assets/` and reference it as `assets/your-image.jpg`.

To preview locally, open `index.html` in any browser.

## Hosting setup

- **Settings → Pages:** Deploy from branch `main`, folder `/ (root)`, custom domain `abigailpucylowski.com`, Enforce HTTPS on.
- **DNS:** `A` records for `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`, and a `CNAME` for `www` → `theabilab.github.io`.

---

© 2026 Abigail Pucylowski. Content and images are not licensed for reuse.
