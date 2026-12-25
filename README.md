<div align="center">

# 📚 Books

**A small static website cataloging the books I've read.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Static site](https://img.shields.io/badge/No%20build%20step-4C566A?style=for-the-badge)

</div>

Books is a plain HTML, CSS, and JavaScript site that presents the books I have read as a cover grid. Each book links to a detail page with notes about the book, my opinion, and a recommendation. Visitors can like or dislike each book, and the counts are stored in the browser's `localStorage`.

The interface text is in Czech.

## ✨ Features

- Cover grid with title and author for every book
- Individual detail page per book (`book1.html` – `book8.html`, plus `bookbeta.html`)
- Like / dislike buttons with per-book counters persisted in `localStorage`
- Responsive slide-out navigation menu
- No build step, framework, or server required

## 🚀 Run locally

Open `index.html` directly in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## 📁 Structure

| File | Purpose |
| --- | --- |
| `index.html` | Main catalog page with the book grid |
| `book1.html` – `book8.html`, `bookbeta.html` | Individual book detail pages |
| `script.js` | Sidebar toggle, like/dislike counters, `localStorage` persistence |
| `style.css` | Site styles |
| `images/` | Book covers and UI icons |
| `books.html`, `oldindex.html`, `styleB.css`, `stylebackup.css` | Earlier versions kept for reference |

## 📝 Notes

- Like and dislike counts are stored per browser in `localStorage` and start from default seed values; they are not shared between visitors.
- `index.html` includes a Google Analytics tag.
- This project has no license file; contact me if you want to reuse the content.

## 🔗 Related project

Looking for a newer take on tracking reading and projects? See my [Portfolio](https://portfolio-seven-gamma-71.vercel.app).
