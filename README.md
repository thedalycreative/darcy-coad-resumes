<div align="center">

<img src="assets/images/header.svg" alt="D'Arcy Coad — Retail Management · Fashion & Textiles · Visual Merchandising" width="100%">

<br>

[![Live site](https://img.shields.io/website?url=https%3A%2F%2Fthedalycreative.github.io%2Fdarcy-coad-resumes%2F&label=live%20site&up_message=online&style=for-the-badge&color=9d174d)](https://thedalycreative.github.io/darcy-coad-resumes/)
[![GitHub Pages](https://img.shields.io/github/deployments/thedalycreative/darcy-coad-resumes/github-pages?label=pages&style=for-the-badge&logo=github)](https://github.com/thedalycreative/darcy-coad-resumes/deployments)
[![Last commit](https://img.shields.io/github/last-commit/thedalycreative/darcy-coad-resumes?style=for-the-badge&color=ec4899)](https://github.com/thedalycreative/darcy-coad-resumes/commits/main)

![BA Hons](https://img.shields.io/badge/BA%20(Hons)-First%20Class-9d174d?style=flat-square)
![Perth WA](https://img.shields.io/badge/based%20in-Perth%2C%20WA-fbbf24?style=flat-square)
![Retail and textiles](https://img.shields.io/badge/roles-retail%20%7C%20fashion%20%26%20textiles-8b5cf6?style=flat-square)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![A4 PDF](https://img.shields.io/badge/PDF-A4%20print--ready-dc2626?style=flat-square&logo=adobeacrobatreader&logoColor=white)
![Word](https://img.shields.io/badge/Word-editable-2B579A?style=flat-square&logo=microsoftword&logoColor=white)

</div>

---

## 👋 What's this?

The online home of D'Arcy Coad's resumes. D'Arcy is a fashion and textiles graduate with First Class Honours whose career bridges the studio and the shop floor, from ECU's fashion studios to managing stores for Bailey Nelson. Two resumes, one for each side of that.

| Resume | Best for | View online | Download |
|---|---|---|---|
| 🛍️ **Retail Management** | Assistant store manager, retail leadership and visual merchandising roles | [retail-resume.html](https://thedalycreative.github.io/darcy-coad-resumes/retail-resume.html) | [PDF](assets/pdf/Darcy-Coad-Resume-Retail-Management.pdf) · [Word](assets/docx/Darcy-Coad-Resume-Retail-Management.docx) |
| ✂️ **Fashion & Textiles Technician** | Technician, studio support and education support roles | [textiles-resume.html](https://thedalycreative.github.io/darcy-coad-resumes/textiles-resume.html) | [PDF](assets/pdf/Darcy-Coad-Resume-Fashion-Textiles-Technician.pdf) · [Word](assets/docx/Darcy-Coad-Resume-Fashion-Textiles-Technician.docx) |

Or start at the landing page: **[thedalycreative.github.io/darcy-coad-resumes](https://thedalycreative.github.io/darcy-coad-resumes/)**

---

## 📸 Screenshots

| Landing page | Retail resume |
|---|---|
| <img src="assets/images/screenshots/landing.png" alt="Landing page with both resumes" width="420"> | <img src="assets/images/screenshots/retail-resume.png" alt="Retail management resume" width="420"> |
| **Fashion & textiles resume** | **On a phone** |
| <img src="assets/images/screenshots/textiles-resume.png" alt="Fashion and textiles technician resume" width="420"> | <img src="assets/images/screenshots/mobile.png" alt="Retail resume on a phone" width="200"> |

---

## ✨ Features

- **Two resumes, one look.** A retail management version and a fashion & textiles technician version, each two A4 pages.
- **Australian format.** No photo or date of birth, reverse-chronological history, referees included.
- **PDF and Word.** Download a print-ready PDF, or the Word file to tweak for a specific job.
- **Print-ready.** *Download PDF* and *Print* buttons on every resume, with A4 print styles that keep sections together.
- **Light and accessible.** Plain HTML, CSS and a little JavaScript. Semantic headings, good contrast, keyboard-friendly buttons.

---

## 🗂️ Structure

```
darcy-coad-resumes/
├── index.html                 Landing page linking both resumes
├── retail-resume.html         Retail Management resume
├── textiles-resume.html       Fashion & Textiles Technician resume
├── assets/
│   ├── css/styles.css         Shared styles, including A4 print rules
│   ├── js/scripts.js          Print buttons; external links open in a new tab
│   ├── images/                Monogram, README banner and screenshots
│   ├── pdf/                   Downloadable PDF versions
│   └── docx/                  Editable Word versions
└── README.md
```

---

## 🛠️ How it's built

Same approach as [tim-daly-resumes](https://github.com/thedalycreative/tim-daly-resumes):

1. **Content** comes from D'Arcy's own CV, reworked into standard Australian resume format.
2. **Generate.** A script writes the HTML pages, with icons from [Bootstrap Icons](https://icons.getbootstrap.com/) inlined as SVG.
3. **Print.** Headless Chrome (via [Playwright](https://playwright.dev/)) prints each page to an A4 PDF, so the PDFs match the web pages.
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

📞 0411 017 875 · ✉️ [darcy.coad@outlook.com.au](mailto:darcy.coad@outlook.com.au) · 💼 [linkedin.com/in/d-arcycoad-36bc](https://www.linkedin.com/in/d-arcycoad-36bc/)
