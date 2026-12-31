# Spardha Kiran Coaching Classes – Website

Official website of **Spardha Kiran Coaching Classes, Jamkhandi** (ಸ್ಪರ್ಧಾ ಕಿರಣ ಕೋಚಿಂಗ್ ಕ್ಲಾಸೆಸ್ ಜಮಖಂಡಿ).

Live site: **https://spardhakiran.github.io**

Entrance exam coaching for Navodaya (JNVST), Sainik School (AISSEE), Kittur Rani Chennamma Sainik School, Morarji Desai (KREIS), Adarsha Vidyalaya (RMSA) and Alva's, for Classes 3 to 7, with separate boys' and girls' hostels and home-style food.

---

## What's in this repository

| File / folder | What it is |
|---|---|
| `index.html` | The whole website: content, styles and scripts in one file |
| `assets/favicon.png` | Browser tab icon |
| `assets/logo-128.png` … `logo-1024.png` | Logo for light mode, in four sizes |
| `assets/logo-dark-128.png` … `logo-dark-1024.png` | Logo for dark mode, with a softer tint |
| `README.md` | This file |

There is no build step and nothing to install. GitHub Pages serves `index.html` as it is.

## Features

- **Sections:** top banner with exam countdown and "Question of the day", why Spardha Kiran, programs, free practice, teaching method, hostel and food, our promise, videos, online classes (coming soon), admissions, FAQ, enquiry form and footer.
- **Free practice:** a 5-question sample test (one question at a time, with a score) and an exam finder by class.
- **Live countdown** to the next entrance exams.
- **Enquiry form:** opens WhatsApp with the parent's details filled in. No server or database is needed.
- **Languages:** one translate menu in the menu bar.
  - *Website language:* English and ಕನ್ನಡ. The Kannada is hand-written and switches instantly on the page. The choice is remembered.
  - *Other languages:* Hindi, Marathi, Telugu, Tamil, Malayalam, Urdu, Gujarati and Bengali, which open Google Translate in a new tab.
- **Light and dark mode:** the 🌙 / ☀️ button. The site opens in light mode.
- **Works on phones, tablets and laptops**, with a call / WhatsApp / enquire bar at the bottom on phones.
- **SEO:** page description, keywords, and Google business details (address, phone numbers, YouTube and Instagram).

## Common edits

All edits are in `index.html`. Use **Ctrl + F** to find the text.

| To change | Search for |
|---|---|
| Phone numbers | `9538135121` and `9535033568` (each appears in several places) |
| WhatsApp number | `wa.me/919538135121` |
| Address | `APMC Yard` |
| Exam countdown dates | `data-countdown=` (date format: `2027-01-31T10:00:00+05:30`) and the date text next to it |
| YouTube / Instagram links | `@spardhakirancoaching` and `spardhakirancoaching_jamkhandi` |
| Sample test questions | `QUESTION 1` to `QUESTION 5`. The correct option has `class="ok"` |

### Editing the Kannada text

The Kannada translations are in the script near the end of `index.html`:

- `var KN=`: each English line and its Kannada version, as `"English text": "ಕನ್ನಡ ಪಠ್ಯ"`.
- `KNH`: the large headings, which contain highlighted words.
- `PH`: the hint text inside the form boxes.

When you change an English sentence on the page, change the same English sentence in `KN` too, or that line will stay in English when the site is in Kannada.

## Publishing changes

1. Edit the files on GitHub (pencil icon), or upload the changed files with **Add file → Upload files**.
2. Press **Commit changes**.
3. Wait 1 to 2 minutes, then reload the site with **Ctrl + Shift + R**.

GitHub Pages settings: **Settings → Pages → Deploy from a branch → `main` / `(root)`**.

## Using your own domain (optional)

To use an address like `spardhakiran.in`:

1. Buy the domain from a domain seller.
2. In **Settings → Pages → Custom domain**, enter the domain and save.
3. At the domain seller, add the DNS records listed in GitHub's guide [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).
4. Tick **Enforce HTTPS** once it becomes available.

## Contact

**Spardha Kiran Coaching Classes**
APMC Yard, opposite Post Office, Jamkhandi, Bagalkote District, Karnataka 587301
📞 +91 95381 35121 · +91 95350 33568
YouTube: [@spardhakirancoaching](https://www.youtube.com/@spardhakirancoaching) · Instagram: [@spardhakirancoaching_jamkhandi](https://www.instagram.com/spardhakirancoaching_jamkhandi/)

Study books by **Balesh Doni** (ಬಾಳೇಶ ಡೋಣಿ) and **Annesh Mudasi** (ಅಣ್ಣೇಶ ಮುಡಸಿ).

© 2027 Spardha Kiran Coaching Classes, Jamkhandi. All rights reserved.
