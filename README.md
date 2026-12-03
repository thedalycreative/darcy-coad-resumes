<div align="center">

<img src="assets/images/header.svg" alt="D'Arcy Coad — Fashion & Textiles · Alterations & Tailoring · Studio Technician · Design" width="100%">

<br>

[![Live site](https://img.shields.io/website?url=https%3A%2F%2Fthedalycreative.github.io%2Fdarcy-coad-resumes%2F&label=live%20site&up_message=online&style=for-the-badge&color=9d174d)](https://thedalycreative.github.io/darcy-coad-resumes/)
[![GitHub Pages](https://img.shields.io/github/deployments/thedalycreative/darcy-coad-resumes/github-pages?label=pages&style=for-the-badge&logo=github)](https://github.com/thedalycreative/darcy-coad-resumes/deployments)
[![Last commit](https://img.shields.io/github/last-commit/thedalycreative/darcy-coad-resumes?style=for-the-badge&color=ec4899)](https://github.com/thedalycreative/darcy-coad-resumes/commits/main)

![BA Hons](https://img.shields.io/badge/BA%20(Hons)-First%20Class-9d174d?style=flat-square)
![Perth WA](https://img.shields.io/badge/based%20in-Perth%2C%20WA-fbbf24?style=flat-square)
![Founder](https://img.shields.io/badge/founder-RE%3AFORM%20Alterations-8b5cf6?style=flat-square)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![A4 PDF](https://img.shields.io/badge/PDF-A4%20print--ready-dc2626?style=flat-square&logo=adobeacrobatreader&logoColor=white)
![Word](https://img.shields.io/badge/Word-editable-2B579A?style=flat-square&logo=microsoftword&logoColor=white)

</div>

---

## 👋 What's this?

The online home of D'Arcy Coad's fashion & textiles resume. D'Arcy is a First Class Honours fashion and textiles graduate, founder of [RE:FORM Alterations & Tailoring](https://reform-alterations.vercel.app/) (a community-focused alterations business in Belmont, WA), former Senior Technical Assistant in ECU's fashion studios, and an exhibiting designer.

| View online | Download |
|---|---|
| **[thedalycreative.github.io/darcy-coad-resumes](https://thedalycreative.github.io/darcy-coad-resumes/)** | [PDF · 2 pages](assets/pdf/Darcy-Coad-Resume-Fashion-Textiles.pdf) · [Word](assets/docx/Darcy-Coad-Resume-Fashion-Textiles.docx) |

---

## 📸 Screenshots

| On a desktop | On a phone |
|---|---|
| <img src="assets/images/screenshots/resume.png" alt="D'Arcy Coad's fashion and textiles resume on a desktop" width="520"> | <img src="assets/images/screenshots/mobile.png" alt="The resume on a phone" width="200"> |

---

## ✨ Features

- **One focused resume** for fashion and textiles roles: technician, tailoring, studio, design and visual merchandising.
- **Australian format.** No photo or date of birth, reverse-chronological history, referees included.
- **PDF and Word.** Download a print-ready PDF, or the Word file to tailor for a specific job.
- **Print-ready.** *Download PDF* and *Print* buttons, with A4 print styles that keep sections together.
- **Light and accessible.** Plain HTML, CSS and a little JavaScript. Semantic headings, good contrast, keyboard-friendly buttons.

---

## 🗂️ Structure

```
darcy-coad-resumes/
├── index.html                 The resume
├── textiles-resume.html       Redirects to index.html (old link)
├── retail-resume.html         Redirects to index.html (old link)
├── assets/
│   ├── css/styles.css         Shared styles, including A4 print rules
│   ├── js/scripts.js          Print button; external links open in a new tab
│   ├── images/                Monogram, employer logos, README banner and screenshots
│   ├── pdf/                   Downloadable PDF
│   └── docx/                  Editable Word version
└── README.md
```

---

## 🛠️ How it's built

Same approach as [tim-daly-resumes](https://github.com/thedalycreative/tim-daly-resumes):

1. **Content** comes from D'Arcy's own CV, reworked into standard Australian resume format.
2. **Generate.** A script writes the HTML, with icons from [Bootstrap Icons](https://icons.getbootstrap.com/) inlined as SVG.
3. **Print.** Headless Chrome (via [Playwright](https://playwright.dev/)) prints the page to an A4 PDF, so the PDF matches the web page.
4. **Deploy.** [GitHub Pages](https://pages.github.com/) serves the `main` branch.

### Run it locally

```bash
git clone https://github.com/thedalycreative/darcy-coad-resumes.git
cd darcy-coad-resumes
python3 -m http.server 8000   # then open http://localhost:8000
```

Or just double-click `index.html`.

---

## 📬 Contact

**D'Arcy Coad** · Perth, Western Australia

📞 0411 017 875 · ✉️ [coad.darcy@gmail.com](mailto:coad.darcy@gmail.com) · 💼 [linkedin.com/in/d-arcycoad-36bc](https://www.linkedin.com/in/d-arcycoad-36bc/) · ✂️ [RE:FORM Alterations & Tailoring](https://reform-alterations.vercel.app/)
