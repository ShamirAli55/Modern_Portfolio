# ⚡ ReactJS Portfolio Website

A modern, responsive portfolio website built using **ReactJS**, **Tailwind CSS**, **Lucide Icons**, and JavaScript. This site showcases projects, skills, and contact details with a sleek UI/UX and dark mode support.

---

## 🚀 Live Preview

👉 [Live Demo](https://modern-portfolio-eight-chi.vercel.app/) &nbsp; 

---

## 📁 Project Structure

```

portfolio-website/
├── public/
│   └── projects/
│       └── images/
│           ├── img\_1.jpg
│           ├── img\_2.jpg
│           └── img\_3.jpg
├── src/
│   ├── components/
│   │   ├── ThemeToggle.jsx
│   │   ├── Navbar.jsx
│   │   ├── ProjectCard.jsx
│   │   └── ContactsSection.jsx
│   ├── lib/
│   │   └── utils.js
│   ├── pages/
│   │   ├── Home.jsx
│   │   └── Error.jsx
│   └── App.js
│   └── main.jsx
├── tailwind.config.js
├── postcss.config.js
├── package.json
└── README.md

````

---

## 🛠️ Tech Stack

- **ReactJS** – JavaScript library for building UIs
- **Tailwind CSS** – Utility-first CSS framework for fast UI development
- **Lucide React Icons** – For modern, lightweight icons
- **HTML5 & CSS3** – Markup and styling
- **JavaScript (ES6+)** – Core programming

---

## 📌 Features

- 💡 Clean, minimal and responsive layout
- 🎨 Theme toggle (dark/light mode)
- 🧩 Modular components structure
- 🖼️ Dynamic project listing with images and tags
- 📬 Contact section with form and social icons
- ❌ Custom 404 error page

---

## 🧠 About `utils.js` in `/lib`

```js
// utils.js
export function cn(...inputs) {
  return twMerge(clsx(inputs));
}
````

### Purpose:

The `cn()` function allows class names to be written in multiline format with conditional logic. It helps structure your Tailwind classes across multiple lines cleanly, rather than as one long string.

✅ Example:

```js
className={cn(
  "text-white",
  isDark && "bg-black",
  isActive ? "font-bold" : "font-light"
)}
```

---

## 📩 Contribution

Feel free to fork and improve the site or suggest new ideas via pull requests.



