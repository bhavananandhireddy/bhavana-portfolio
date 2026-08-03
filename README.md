# Nandhi Reddy Bhavana — Personal Portfolio

A responsive personal portfolio website built for **Novexa Technologies — Full Stack Development Task 1**.

🔗 **Live Demo:** _add your GitHub Pages / Netlify / Vercel link here after deploying_

## About

Portfolio site for **Nandhi Reddy Bhavana**, BTech student in Electrical & Electronics
Engineering (EEE) at **G Pulla Reddy Engineering College**. The design uses a
"blueprint / circuit board" theme — datasheet-style info cards, component-labelled
skill chips, and subtle circuit traces in the background — to reflect an EEE
engineering identity.

## Tech Stack

- HTML5 (semantic markup)
- CSS3 (Flexbox, Grid, custom properties, responsive design)
- JavaScript (ES6) — mobile nav, scroll reveal, animated skill bars, form validation
- Google Fonts: Space Grotesk, Inter, JetBrains Mono

## Project Structure

```
portfolio/
├── index.html      # Page structure and content
├── style.css       # Design system, layout, responsive rules
├── script.js       # Nav toggle, scroll reveal, form validation
└── README.md
```

## Sections

- **Navigation bar** — sticky, with a mobile hamburger menu
- **Hero** — name, role, intro, and a "component datasheet" card
- **About** — bio + quick-facts spec sheet
- **Skills** — core EEE topics, programming, and tools, shown as component chips with proficiency bars
- **Projects** — sample project cards (edit with your real projects)
- **Contact** — validated contact form + direct contact links

## Customizing

1. Replace the sample project entries in `index.html` (`#projects`) with real projects.
2. Update the email and social links in `#contact`.
3. Adjust skill proficiency values by editing the `style="--val:__%"` attributes on `.chip-bar`.
4. The contact form validates input client-side but does not send email yet —
   connect it to a service like [Formspree](https://formspree.io) or your own
   backend to make it functional.

## Running Locally

No build step required. Either:

- Open `index.html` directly in a browser, or
- Serve it locally, e.g.:
  ```bash
  npx serve .
  ```

## Deploying

- **GitHub Pages:** Settings → Pages → deploy from the `main` branch.
- **Netlify / Vercel:** drag-and-drop the folder or connect the GitHub repo.

## Accessibility & Responsiveness

- Semantic HTML landmarks (`header`, `main`, `section`, `footer`)
- Visible keyboard focus states
- Respects `prefers-reduced-motion`
- Fully responsive from mobile (≥ 360px) through desktop

---

Built as part of the Novexa Technologies Full Stack Development internship task.
