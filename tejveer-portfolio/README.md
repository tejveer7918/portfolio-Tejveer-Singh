# Tejveer Singh — AI/ML Engineer Portfolio

A sleek, dark-themed personal portfolio built with pure HTML, CSS, and JavaScript. No frameworks, no build tools — just open and deploy.

🔗 **Live Site:** [tejveer-portfolio.vercel.app](https://tejveer-portfolio.vercel.app) *(update after deploy)*

---

## 📁 Project Structure

```
tejveer-portfolio/
│
├── index.html              # Main portfolio (single-file, fully self-contained)
├── AI_engineer.pdf         # Resume — linked to the Download CV button
├── vercel.json             # Vercel deployment config
├── .gitignore
├── README.md
│
└── assets/
    └── img/
        ├── profile/        # Add your profile photo here
        │   └── profile.jpg
        └── portfolio/      # Add project screenshots here
            ├── ats.png
            ├── wpsmapper.png
            └── cell-seg.png
```

---

## 🚀 Deploy on Vercel (5 minutes)

### 1. Clone & push to GitHub
```bash
git init
git add .
git commit -m "initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/tejveer-portfolio.git
git push -u origin main
```

### 2. Deploy
1. Go to [vercel.com](https://vercel.com) → Sign up with GitHub
2. Click **Add New Project** → Import `tejveer-portfolio`
3. Click **Deploy** — no configuration needed ✅

---

## 🖼️ Adding Your Profile Photo

1. Add your photo to `assets/img/profile/profile.jpg`
2. In `index.html`, find the hero section and replace the terminal card with an image tag if desired, or add a circular photo above the terminal.

---

## 📝 Updating Content

All content lives inside `index.html`. Key sections to update:

| Section | What to change |
|---|---|
| **Hero stats** | Update internship count, project count |
| **Experience** | Add/remove job entries in `#experience` |
| **Projects** | Add new project cards in `#projects` |
| **Resume** | Replace `AI_engineer.pdf` with your latest PDF |

---

## 🛠 Tech Stack

- Pure HTML5 / CSS3 / Vanilla JS
- [Syne](https://fonts.google.com/specimen/Syne) + [DM Mono](https://fonts.google.com/specimen/DM+Mono) — Google Fonts
- [Font Awesome 6](https://fontawesome.com/) — icons
- No npm, no build step, no dependencies

---

## 📄 License

Personal portfolio — feel free to fork and adapt for your own use.

---

*Built by Tejveer Singh · 2025*
