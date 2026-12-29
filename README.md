# Portfolio

The source of my portfolio site: **[somtochukwu-portfolio-zeta.vercel.app](https://somtochukwu-portfolio-zeta.vercel.app/)**

[![Home page of the portfolio](docs/home.webp)](https://somtochukwu-portfolio-zeta.vercel.app/)

It is plain HTML and CSS, with no framework, no JavaScript bundle and no build step. The fonts are stored in the repository, so pages do not call a font service.

## Run it locally

```bash
git clone https://github.com/som-to/portfolio.git
cd portfolio
python3 -m http.server 8000
```

Then open http://localhost:8000.

## What is in here

| Path | What it is |
|---|---|
| `index.html` | Home page |
| `work/` | One page for each piece of work |
| `css/site.css` | All the styling |
| `img/`, `fonts/` | Pictures and fonts |
| `vercel.json` | Caching and security headers |
| `sitemap.xml`, `robots.txt` | Help search engines find the pages |

Vercel publishes every change on `main`.

The two typefaces, IBM Plex Sans and Montserrat, are under the SIL Open Font License. The licences are in `fonts/`.

## Contact

Chijioke Somtochukwu Franklyn: [somtochukwufranklynn@gmail.com](mailto:somtochukwufranklynn@gmail.com), [LinkedIn](https://www.linkedin.com/in/chijioke-somtochukwu-646445213/), [GitHub](https://github.com/som-to)
