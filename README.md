# Points Beyond - Personal Website

A modern personal website built with [Astro](https://astro.build) for John Whitlock, Founder of Points Beyond.

## Project Structure

```
personal-site/
├── public/
│   ├── favicon.ico
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── Header.astro
│   │   └── Footer.astro
│   ├── layouts/
│   │   └── BaseLayout.astro
│   ├── pages/
│   │   ├── index.astro      # Home page
│   │   ├── about.astro      # About page
│   │   └── services.astro   # Services page
│   └── styles/
│       └── global.css       # Global styles
├── astro.config.mjs
├── package.json
└── README.md
```

## Local Development

### Prerequisites

You need [Node.js](https://nodejs.org/) installed on your computer. Version 18 or higher is required.

To check if you have Node.js installed, open your terminal and run:

```bash
node --version
```

If you don't have it, download it from [nodejs.org](https://nodejs.org/).

### Running the Site Locally

1. **Open your terminal** and navigate to this project folder:

   ```bash
   cd ~/personal-site
   ```

2. **Install dependencies** (you only need to do this once, or when dependencies change):

   ```bash
   npm install
   ```

3. **Start the development server**:

   ```bash
   npm run dev
   ```

4. **View your site**: Open your web browser and go to `http://localhost:4321`

The development server will automatically refresh when you make changes to files.

To stop the server, press `Ctrl + C` in the terminal.

### Building for Production

To create a production-ready version of your site:

```bash
npm run build
```

This creates a `dist/` folder with all the files needed to deploy your site.

To preview the production build locally:

```bash
npm run preview
```

---

## Deploying to GitHub Pages

This guide walks you through setting up GitHub and deploying your site step by step.

### Step 1: Create a GitHub Account (if you don't have one)

1. Go to [github.com](https://github.com)
2. Click **Sign up**
3. Follow the prompts to create your account
4. Verify your email address

### Step 2: Install Git (if you don't have it)

Git is the tool that lets you upload your code to GitHub.

**On Mac:**
Open Terminal and run:
```bash
git --version
```
If Git isn't installed, you'll be prompted to install it. Follow the prompts.

**On Windows:**
Download and install from [git-scm.com](https://git-scm.com/download/win)

### Step 3: Configure Git with Your Identity

Tell Git who you are (this appears in your commit history):

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

Use the same email you used for your GitHub account.

### Step 4: Create a New Repository on GitHub

1. Log into [github.com](https://github.com)
2. Click the **+** icon in the top right corner
3. Select **New repository**
4. Fill in the details:
   - **Repository name**: `personal-site` (or any name you prefer)
   - **Description**: (optional) "My personal website"
   - **Public** or **Private**: Choose Public if you want others to see your code
   - **DO NOT** check "Add a README file" (we already have one)
5. Click **Create repository**

You'll see a page with setup instructions. Keep this page open - you'll need the repository URL.

### Step 5: Initialize Git in Your Project

Open your terminal, navigate to your project, and run these commands:

```bash
cd ~/personal-site

# Initialize git in this folder
git init

# Add all files to git's tracking
git add .

# Create your first commit
git commit -m "Initial commit: Points Beyond personal website"
```

### Step 6: Connect to GitHub and Push Your Code

Copy the repository URL from GitHub (it looks like `https://github.com/yourusername/personal-site.git`).

Then run these commands (replace the URL with your actual repository URL):

```bash
# Connect your local project to GitHub
git remote add origin https://github.com/yourusername/personal-site.git

# Push your code to GitHub
git branch -M main
git push -u origin main
```

You may be prompted to log in to GitHub. Follow the prompts.

### Step 7: Update the Astro Configuration

Before deploying, you need to update the site URL in your Astro config.

Edit `astro.config.mjs` and update these values:

```javascript
export default defineConfig({
  site: 'https://yourusername.github.io',
  base: '/personal-site',
  output: 'static',
});
```

Replace `yourusername` with your actual GitHub username, and `personal-site` with your repository name.

**Important:** If you name your repository `yourusername.github.io` (your username followed by `.github.io`), you can remove the `base` line entirely and your site will be at the root URL.

After making changes, commit and push:

```bash
git add .
git commit -m "Update site configuration for GitHub Pages"
git push
```

### Step 8: Set Up GitHub Actions for Automatic Deployment

GitHub Actions will automatically build and deploy your site whenever you push changes.

Create the workflow file:

```bash
mkdir -p .github/workflows
```

Create a file called `.github/workflows/deploy.yml` with this content:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

Commit and push this file:

```bash
git add .
git commit -m "Add GitHub Actions workflow for deployment"
git push
```

### Step 9: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (tab at the top)
3. Scroll down and click **Pages** in the left sidebar
4. Under **Source**, select **GitHub Actions**
5. Wait a moment for the initial deployment

### Step 10: View Your Live Site

After the deployment completes (check the Actions tab to see progress):

- If your repo is named `personal-site`: Visit `https://yourusername.github.io/personal-site`
- If your repo is named `yourusername.github.io`: Visit `https://yourusername.github.io`

---

## Making Updates to Your Site

After the initial setup, updating your site is simple:

1. **Make your changes** to the files in the `src/` folder

2. **Test locally** (optional but recommended):
   ```bash
   npm run dev
   ```

3. **Commit and push your changes**:
   ```bash
   git add .
   git commit -m "Description of what you changed"
   git push
   ```

4. **Wait for deployment**: GitHub Actions will automatically rebuild and deploy your site. This usually takes 1-2 minutes.

---

## Common Commands Reference

| Command | What it does |
|---------|--------------|
| `npm run dev` | Start local development server |
| `npm run build` | Build the site for production |
| `npm run preview` | Preview the production build |
| `git status` | See what files have changed |
| `git add .` | Stage all changes for commit |
| `git commit -m "message"` | Save your changes with a description |
| `git push` | Upload your changes to GitHub |
| `git pull` | Download changes from GitHub |

---

## Editing Content

### Changing Text Content

Most content is in the `.astro` files in `src/pages/`:

- `index.astro` - Home page content
- `about.astro` - About page content
- `services.astro` - Services page content

Open these files in any text editor and modify the text between the HTML tags.

### Changing Styles

Global styles are in `src/styles/global.css`. The color scheme uses CSS variables at the top of the file:

```css
:root {
  --color-accent: #3b82f6;        /* Main accent color (blue) */
  --color-gradient-end: #8b5cf6;  /* Gradient end color (purple) */
  /* ... more variables */
}
```

Change these values to update colors across the entire site.

### Adding New Pages

1. Create a new `.astro` file in `src/pages/` (e.g., `contact.astro`)
2. Use the existing pages as a template
3. Add a link to the new page in `src/components/Header.astro`

---

## Troubleshooting

### "Permission denied" errors when pushing

You may need to set up authentication. GitHub now requires a Personal Access Token instead of password:

1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Generate a new token with `repo` permissions
3. Use this token as your password when pushing

### Build fails on GitHub Actions

Check the Actions tab in your repository to see the error message. Common issues:
- Missing dependencies: Run `npm install` locally and commit the updated `package-lock.json`
- Syntax errors: Test locally with `npm run build` before pushing

### Site shows 404

- Make sure GitHub Pages is enabled (Settings → Pages)
- Check that the `base` in `astro.config.mjs` matches your repository name
- Wait a few minutes after deployment for changes to propagate

---

## Need Help?

- [Astro Documentation](https://docs.astro.build)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Git Basics](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
