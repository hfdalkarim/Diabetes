# Diabetes Risk Test

A website that estimates a person's risk of type 2 diabetes from a short questionnaire and explains how to lower it.

**Website:** https://hfdalkarim.github.io/Diabetes/ (in Indonesian)

## Features

- A five-step questionnaire: personal details, body measurements, BMI, medical history, and lifestyle
- A BMI calculator with a category
- A total score with a risk level, which can be downloaded as a PDF
- An education page about the causes, prevention, and management of diabetes

All calculations run in the browser. The answers are not sent to a server.

## How the score works

Points for age, BMI, waist size, exercise, diet, blood pressure medication, past high blood sugar, and family history are added together.

| Total score | Risk shown |
| --- | --- |
| Below 7 | 1%, very low |
| 7 to 11 | 4%, low |
| 12 to 14 | 17%, moderate |
| 15 to 20 | 33%, high |
| Above 20 | 50%, very high |

The website is for education and early awareness. It does not replace a medical examination.

## Repository structure

| Path | Contents |
| --- | --- |
| `index.html` | Home page |
| `resiko.html` | The risk test |
| `edukasi.html` | Education page |
| `about.html` | About page |
| `referensi.html`, `testimoni.html` | Placeholders, still in development |
| `index2.html` | Page from the original template, not linked |
| `css/`, `js/`, `fonts/`, `images/`, `plugins/`, `inc/` | Template files and libraries |
| `.github/workflows/static.yml` | Publishes the site to GitHub Pages on every push to `main` |

## Running it locally

```bash
git clone https://github.com/hfdalkarim/Diabetes.git
cd Diabetes
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Credits

Built by [Muh Hafid Alkarim](https://hfdalkarim.github.io/Profile/) on the ClinMedix HTML template, with Bootstrap, jQuery, jsPDF, and html2canvas. The template and the libraries keep their own licenses.
