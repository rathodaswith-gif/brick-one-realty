# Brick One Realty website

The website for Brick One Realty, live at https://brickonerealty.com.

It is a static site: `index.html` holds the whole page (layout, styles and animation), and the folders hold its pictures, video and brochures. There is nothing to install or build.

## What is where

| Path | Contents |
| --- | --- |
| `index.html` | The whole website. The `SITE` block near the start of the script holds the phone number, WhatsApp number, video link, areas and the project list. |
| `c/` | Project cover pictures, one per project (`<project>.jpg`). |
| `b/<project>/` | Brochure pages shown in the brochure viewer (`01.jpg`, `02.jpg`, ...). |
| `pdf/` | Brochure PDFs that visitors download. |
| `film.mp4`, `film-hq.mp4`, `film-poster.jpg` | The video section (standard and high quality, plus its still picture). |
| `why-1.jpg` to `why-4.jpg` | Photos for the "Why West Hyderabad" section. |
| `photo-*.jpg` | Photos for the About section. |
| `mark.png`, `mark-light.png` | Logo mark. |

## Adding a project

1. Add an entry to `projects` in the `SITE` block of `index.html`, copying an existing one.
2. Put its cover at `c/<project>.jpg`, its brochure pages at `b/<project>/01.jpg` and onwards, and its PDF at `pdf/<project>-brochure.pdf`.
3. Set `pages` to the number of brochure pages and `pdfSize` to the PDF's size.

## Publishing

The site is hosted on Cloudflare Pages. Upload the folder (or a ZIP of it, without the `.git` folder) as a new deployment of the `brickone` project.
