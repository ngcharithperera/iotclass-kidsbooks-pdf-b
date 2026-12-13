# IoT Kids Books: student PDFs, part B (books 07D to 11H)

Smaller-edition student PDFs of the IoT Kids Books, served by GitHub Pages from the main branch (no GitHub Actions, no Git LFS; every file well under 100 MB). The QR edition PDFs carry invisible link annotations over each printed QR code (added without changing the printed pages). Links: https://ngcharithperera.github.io/iotclass-kidsbooks-pdf-b/<file>.pdf#page=N . Page layout of every student PDF: page 6 Story Finder, story i on page 5+2i (Storyboard) and 6+2i (Think and Talk). See manifest.json.

## Place in the IoT Class ecosystem

This repo is one of six IoT Kids repos in the IoT Class ecosystem:

| Repo | Role |
|---|---|
| [iot-kids-books](https://github.com/ngcharithperera/iot-kids-books) | Source of truth: story text, page art, build tools and the published releases (site: https://kidsbooks.iotclass.org/) |
| [iot-kids-digital-pages](https://github.com/ngcharithperera/iot-kids-digital-pages) | Interactive story pages behind the QR codes (https://kidsdigital.iotclass.org/) |
| **iotclass-kidsbooks-pdf-b** (this repo) | Serves student PDFs for part b over GitHub Pages |
| [iotclass-kidsbooks-pdf-a](https://github.com/ngcharithperera/iotclass-kidsbooks-pdf-a) | The other half of the student PDFs |
| [smartcities-edi-kids-book](https://github.com/ngcharithperera/smartcities-edi-kids-book) / [-downloads](https://github.com/ngcharithperera/smartcities-edi-kids-book-downloads) | The Smart Cities EDI kids book and its public downloads |

The PDFs are build outputs of iot-kids-books; they are committed here only because GitHub Pages serves them and their URLs are printed in the books. Change them only from a new kids release, keep the file names, and update manifest.json in the same commit. Large evidence goes to Releases of [iotclass-evidence](https://github.com/ngcharithperera/iotclass-evidence), never here. Every tracked path is explained in LEDGER.tsv.
