# Shopify Theme Development Starter Template

This repository contains a step-by-step guide to setting up a new Shopify theme and integrating **Tailwind CSS** for modern frontend development.

---

## 🚀 Prerequisites

Before starting, ensure you have the following installed:

- A **Shopify Partner Account** → [Sign up here](https://partners.shopify.com/)
- A development store connected to your Partner account
- [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) installed
- Node.js (v16+ recommended) → [Download](https://nodejs.org/)
- Git (for version control)
- A code editor (VS Code recommended)

---

## 📦 1. Create a New Shopify Theme

1. **Login to your store**
   ```bash
   shopify login --store your-store-name.myshopify.com


2. **Initialize a new theme**

   ```bash
   shopify theme init my-new-theme
   cd my-new-theme
   ```

   This scaffolds a new theme using Shopify’s [Dawn](https://github.com/Shopify/dawn) as a starter.

3. **Run development server**

   ```bash
   shopify theme dev
   ```

   A local dev URL will be provided to preview your theme.

> ℹ️ **Info: Start with Dawn**
>
> You can also use **Shopify’s Dawn theme** as a base for your development.
> Dawn is Shopify’s reference theme and comes pre-optimized for Online Store 2.0 features.
>
> Clone Dawn directly:
>
> ```bash
> git clone https://github.com/Shopify/dawn.git my-dawn-theme
> cd my-dawn-theme
> shopify theme dev
> ```
>
> This approach is helpful if you want a feature-rich starting point instead of a blank theme.

---

## 🎨 2. Add Tailwind CSS

### Step 2.1: Install Tailwind & Dependencies

```bash
npm init -y
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

This creates:

* `tailwind.config.js`
* `postcss.config.js`

---

### Step 2.2: Configure Tailwind

Edit **tailwind.config.js**:

```js
module.exports = {
  content: [
    "./*.liquid",
    "./layout/**/*.liquid",
    "./templates/**/*.liquid",
    "./sections/**/*.liquid",
    "./snippets/**/*.liquid",
    "./assets/**/*.liquid",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

---

### Step 2.3: Create Tailwind Entry File

Inside `src/`, create `tailwind.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

### Step 2.4: Compile Tailwind with npx

Run the following command to build your compiled CSS file:

```bash
npx tailwindcss -i ./src/tailwind.css -o ./assets/theme.css --watch
```

⚠️ If you change filenames, update this command accordingly.

---

### Step 2.5: Add Compiled CSS to Theme

In **layout/theme.liquid**, add:

```liquid
{{ 'theme.css' | asset_url | stylesheet_tag }}
```

---

## ⚡ 3. Development Workflow

1. Run Tailwind compiler:

   ```bash
   npx tailwindcss -i ./src/tailwind.css -o ./assets/theme.css --watch
   ```

2. Run Shopify theme dev:

   ```bash
   shopify theme dev
   ```

3. Start coding with Tailwind classes in `.liquid` templates.

---

## 📂 Project Structure (Example)

```
my-new-theme/
│── assets/
│   ├── theme.css          # Compiled Tailwind CSS
│── layout/
│   ├── theme.liquid
│── sections/
│── snippets/
│── templates/
│── src/
│   ├── tailwind.css       # Tailwind entry file
│── tailwind.config.js
│── postcss.config.js
│── package.json
```

---

## 🚢 4. Deploy Theme to Shopify

When you’re ready to push updates:

```bash
shopify theme push
```

This uploads the theme to your development store.

---

## ✅ Best Practices

* Keep `src/tailwind.css` as your source of truth
* Use the `--watch` flag to avoid manual rebuilds
* Customize Tailwind in `tailwind.config.js`
* Commit everything to Git for version tracking

---

## 📚 References

* Shopify Docs → [Create a Theme](https://shopify.dev/docs/storefronts/themes/getting-started/create)
* Blog → [Adding Tailwind to Shopify Theme](https://zachpatrick.com/blog/adding-tailwind-to-your-shopify-theme)

---

💡 You’re now ready to build and ship **Shopify themes with Tailwind CSS**!