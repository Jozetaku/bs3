# The B's Club Landing Page

Modern, high-converting single-page sales/landing page for **The B's Club** café in Interlaken, Switzerland.

**Slogan:** Food to nourish your Soul

## Features
- Hero with July Grand Opening Offer (50% off coffee / 20% off food for workers & residents + free for seniors 75+)
- Problem → Solution storytelling
- Signature menu highlights with beautiful product photography
- Full menu image previews (Bubble Tea, Matcha, Coffee)
- Social proof (Tripadvisor 4.9 + real review quotes)
- Partnership section with Thai London Therapy
- Location + Google Maps embed + Get Directions CTA
- Fully responsive, mobile-first
- Fast, zero-dependency except Tailwind CDN + Lucide icons (loads instantly)
- Easy to edit links & content

## How to Host on GitHub Pages (Free & Fast)

1. Create a new GitHub repository (e.g. `thebsclub` or `thebsclub.github.io`)
2. Upload **all files** inside this folder (`index.html` + `images/` folder) to the root of the repo
3. Go to **Settings → Pages**
4. Source: Deploy from branch `main` (or `master`), folder `/ (root)`
5. Save. After ~1 minute your site will be live at:
   - `https://YOURUSERNAME.github.io/thebsclub/`  
   - or custom domain if you set one (e.g. landing.thebsclub.ch)

### Custom Domain (optional)
- In repo Settings → Pages → Custom domain → enter `landing.thebsclub.ch` or whatever you own
- Add a CNAME record at your DNS provider pointing to `YOURUSERNAME.github.io`

## Easy Edits

Open `index.html` in any editor (VS Code, Cursor, etc.). Search for these sections:

- **Phone number**: search `+41767742027`
- **Social links**: search `facebook.com`, `instagram.com`, `wanderlog.com`
- **Website**: search `thebsclub.ch`
- **Offer text**: search `50%` or `July`
- **Hours / Address**: in the `#visit` section
- **Reviews**: in the `#reviews` section

All images are in `/images/`. You can replace any `.jpg` / `.png` with new ones (keep the same filenames or update the `src=` paths).

## Structure
```
thebsclub-landing/
├── index.html          ← Main page (edit this)
├── README.md
└── images/
    ├── hero-alps-cafe.jpg
    ├── brown-sugar-milk-tea.jpg
    ├── matcha-latte.jpg
    ├── signature-latte.jpg
    ├── strawberry-waffle.jpg
    ├── avocado-toast.jpg
    ├── logo.png / logo-sm.png
    ├── promo-july.jpg
    ├── drink-menu-1.png / 2.png / 3.png
    ├── matcha-menu.png
    ├── coffee-menu.png
    └── coffee-menu-pdf-1.png
```

## Local Preview
Just open `index.html` in your browser, or run a simple server:

```bash
# Python
python3 -m http.server 8000

# or Node
npx serve .
```

Then visit http://localhost:8000

---

Built with ❤️ for The B’s Club · Interlaken  
Partner: [Thai London Therapy](https://www.thailondontherapy.ch/)
