# Anand Mukharjee — Personal Portfolio

A responsive, dependency-free personal portfolio website designed for Vercel. It highlights Anand's digital analytics experience, AI/ML transition, selected portfolio work, technical skills, education and certifications.

## 1. Open in VS Code on macOS

Extract the ZIP, then open the extracted `anand-portfolio` directory in VS Code.

For a local preview, open `public/index.html` directly in your browser, or launch a local server:

```bash
cd ~/Documents/anand-portfolio
python3 -m http.server 8000 --directory public
```

Open http://localhost:8000. Press Control+C in the terminal to stop the server.

## 2. Update your professional details before publishing

- Edit `public/index.html` for the name, roles, dates, skills, education, certifications, and links.
- Edit `public/styles.css` for the design.
- Edit `public/script.js` for mobile navigation.
- The full LinkedIn profile could not be retrieved publicly. Review the chronology and expected course completion date carefully; the website combines publicly indexed LinkedIn information with previously shared professional details.
- The Zomato Order Intelligence project uses synthetic data and is presented as a personal portfolio project, not as employment with Zomato.
- Contact links use your supplied LinkedIn and GitHub profiles. There is no invented email address or phone number, and the design uses initials rather than a fabricated portrait.
- If you have a resume PDF or profile photo, you can optionally add them to the public folder and add corresponding markup.

## 3. Push to GitHub

Create an empty repository on https://github.com/new named `anand-portfolio` (do not initialize it with a README, since this one is already included).

In VS Code's terminal, from the project root:

```bash
git init
git add .
git commit -m "Build personal portfolio website"
git branch -M main
git remote add origin https://github.com/Anand7860/anand-portfolio.git
git push -u origin main
```

Your actual repository URL must match the one you created. If GitHub prompts for authentication, authenticate with your own account.

## 4. Deploy to Vercel

1. Sign in at https://vercel.com.
2. Choose **Add New → Project** and import the GitHub repository you created.
3. Select the repository root and **Other** as Framework Preset.
4. No build or installation command is needed. The output directory is `public` (already configured in `vercel.json`).
5. Click **Deploy**. Vercel will provide a URL; the exact URL depends on project name availability.
6. Future commits to the connected production branch redeploy the site automatically.

Vercel's official instructions: https://vercel.com/docs/git and https://vercel.com/docs/builds/configure-a-build.

## Folder structure

```
anand-portfolio/
├── public/
│   ├── index.html
│   ├── styles.css
│   └── script.js
├── vercel.json
├── .gitignore
└── README.md
```

No Python backend, database, npm install, or API keys are required.
# anand-portfolio
