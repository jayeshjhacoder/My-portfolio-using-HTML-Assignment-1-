# My-portfolio-using-HTML-Assignment-1-
This is my dummy portfolio using HTML only
# Jayesh Jha | Personal Portfolio

A one-page personal portfolio website built with semantic HTML. It introduces me, showcases my beginner projects, lists my technical skills, and includes a contact form.

## Sections

- **About**: a short introduction with a profile photo
- **Projects**: a list of things I have built while learning web development
  - Portfolio Website
  - Medium Clone
  - Birthday Card
  - User Form
- **Skills**: a table of my current skill levels (HTML, CSS, JavaScript)
- **Contact**: a form with name, email and message fields

## Tech Used

- HTML5 (semantic elements: `header`, `nav`, `main`, `section`, `footer`)
- Accessible form labels and table headers (`scope="col"`)
- Responsive viewport meta tag

## HTML Tags Used

| Category | Tags | Purpose |
|---|---|---|
| Document structure | `<!DOCTYPE html>`, `<html>`, `<head>`, `<body>` | Basic page skeleton |
| Metadata | `<meta>`, `<title>` | Character set, viewport, description and page title |
| Page layout (semantic) | `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>` | Organizes the page into meaningful regions |
| Headings and text | `<h1>`, `<h2>`, `<p>`, `<strong>` | Titles, paragraphs and bold emphasis |
| Lists and links | `<ul>`, `<li>`, `<a>` | Navigation menu and project list, with anchor links like `#about` |
| Images | `<img>` | Profile photo with `alt` text |
| Table | `<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>` | Skills and levels |
| Form | `<form>`, `<div>`, `<label>`, `<input>`, `<textarea>`, `<button>` | Contact form |

### Notable Attributes

- `id` on each `<section>` so the navigation links can jump to it
- `lang="en"` on `<html>` for accessibility
- `alt` and `width` on `<img>`
- `scope="col"` on `<th>` for screen readers
- `for` on `<label>` matched to the input's `id`
- `required`, `placeholder` and `type="email"` on form fields
- `action` and `method="post"` on `<form>`

## Project Structure

```
portfolio/
├── index.html
└── README.md
```

## Getting Started

1. Download or clone this repository.
2. Open `index.html` in any web browser.

No build tools or dependencies are needed.

## Known Limitations

- **Contact form:** it posts to `/submit`, which needs a backend to receive the data. Until one exists, the form will not send messages. Services like Formspree or Netlify Forms can be used as a quick fix by changing the `action` attribute.
- **Profile image:** it is loaded from an external URL, which may stop working over time. Saving the image locally (for example `images/profile.jpg`) and updating the `src` is more reliable.
- **Styling:** the page currently has no CSS, so it uses the browser's default look.

## Future Improvements

- [ ] Add a CSS stylesheet for layout, colors and typography
- [ ] Make the navigation sticky and style it as a top bar
- [ ] Add JavaScript for form validation and smooth scrolling
- [ ] Link each project to its live demo and source code
- [ ] Connect the contact form to a working backend or form service
- [ ] Deploy with GitHub Pages or Netlify

## Contact

Use the contact form on the website to get in touch.

## License

&copy; 2026 Jayesh Jha. All rights reserved.
