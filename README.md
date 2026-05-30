# ComplyAnalyst - Premium Compliance Research SaaS Landing Page

A pixel-perfect, fully responsive, professional static HTML/CSS landing page designed for a compliance research analyst SaaS platform. Built entirely with pure HTML5 and vanilla CSS3 (no styling or script frameworks) to ensure maximum performance and search-engine visibility.

---

## 🚀 How to Run Locally

Since this is a **pure HTML + CSS static website** (with zero build steps or npm packages), you **do not** need `npm run dev` or a package bundler to run it. Here are the three easiest ways to open the page:

### Method 1: Direct Open (Easiest)
1. Open your computer's file explorer.
2. Navigate to this folder (`New folder (2)`).
3. Double-click on `index.html` (or right-click and choose **Open with...** -> Google Chrome, Microsoft Edge, Safari, or Firefox).

### Method 2: Live Server Extension (Recommended for VS Code)
If you are using VS Code:
1. Install the popular **Live Server** extension by Ritwick Dey.
2. Right-click on `index.html` in your file explorer bar.
3. Select **"Open with Live Server"**.
4. The page will launch on `http://5500` or a similar local port and automatically reload whenever you edit the code.

### Method 3: Simple Static Server
If you prefer running a command in your terminal:
* **Using Node (npx):**
  ```bash
  npx serve .
  ```
* **Using Python:**
  ```bash
  python -m http.server 8000
  ```
  Then, open your browser and navigate to `http://localhost:8000`.

---

## 🛠️ How to Push to GitHub

To push your project to a new GitHub repository, open your terminal/command prompt in this folder and follow these commands:

### Step 1: Initialize Git
If you haven't initialized a Git repository here yet:
```bash
git init
```

### Step 2: Add and Commit Your Files
Stage all your files (including HTML, CSS, and illustrations) and commit them:
```bash
git add .
git commit -m "feat: initial commit of ComplyAnalyst responsive landing page"
```

### Step 3: Set Your Default Branch to Main
```bash
git branch -M main
```

### Step 4: Link Your GitHub Repository
1. Go to [GitHub](https://github.com/) and create a new, empty repository named `comply-analyst` (leave the *README*, *.gitignore*, and *license* checkboxes **unchecked**).
2. Copy the remote repository URL provided by GitHub.
3. Link it in your local terminal:
```bash
git remote add origin <PASTE_YOUR_GITHUB_REPOSITORY_URL_HERE>
```
*(Example: `git remote add origin https://github.com/your-username/comply-analyst.git`)*

### Step 5: Push Your Code
```bash
git push -u origin main
```

---

## 🌟 Key Features

* **Premium Branding & Typography:** Curated colors (#2563EB Royal Blue, Slate text scales) paired with modern typography (`Outfit` headings and `Inter` body text) from Google Fonts.
* **Fully Responsive Layouts:** Optimized for all screen sizes (Desktop `1200px` down to Mobile `320px`) using pure CSS Flexbox and Grid.
* **CSS-Only Hamburger Menu:** Mobile drawer menu functions automatically without Javascript, using a lightweight pure CSS checkbox mechanism that animates the hamburger into an "X".
* **Micro-Interactions & Animations:** Cards lift smoothly and rotate vector SVGs on hover; buttons pulse; the custom illustration floats continuously via `@keyframes hoverFloating`.
* **High SEO Readiness:** Clean HTML5 semantics, optimized header metadata, structured text headings, and unique element identifiers.
