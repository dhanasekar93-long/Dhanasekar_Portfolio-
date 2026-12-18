🔴 Dhanasekar Portfolio Template

Cinematic Developer Portfolio | React | Three.js | GSAP

A modern, interactive, red-and-black 3D portfolio website template built using React, Three.js, GSAP, and TypeScript.

This template is designed to help developers, designers, cybersecurity professionals, and students create their own professional portfolio with AI-generated images and AI-assisted development.

You can customize the entire portfolio without building everything from scratch.

---

📌 Table of Contents

1. Project Overview
2. Technologies Used
3. Requirements
4. Step 1 – Download the Template
5. Step 2 – Generate Images Using ChatGPT
6. Step 3 – Prepare Project Screenshots
7. Step 4 – Customize Portfolio Using Claude AI
8. Step 5 – Run the Project Locally
9. Step 6 – Upload Project to GitHub
10. Step 7 – Deploy Using Netlify
11. Step 8 – Update Your Portfolio
12. Troubleshooting

---

🚀 1. Project Overview

This project provides a ready-to-customize 3D portfolio website.

Features

- Cinematic red-and-black design.
- Interactive 3D elements.
- Three.js animations.
- GSAP transitions and effects.
- Responsive website layout.
- Custom hero image.
- About section.
- Technical skills showcase.
- Project showcase.
- Experience timeline.
- Certificates and achievements.
- Education section.
- Contact section.

Workflow

ChatGPT
   |
   v
Generate Portfolio Images
   |
   v
Claude AI
   |
   v
Customize Portfolio Content
   |
   v
VS Code
   |
   v
Run & Test Website
   |
   v
GitHub
   |
   v
Netlify
   |
   v
Live Portfolio Website

---

🛠️ 2. Technologies Used

Technology| Purpose
React| Frontend development
TypeScript| Type-safe development
Three.js| 3D graphics
GSAP| Animations
Vite| Development server and build
Tailwind CSS| Styling, if included
ChatGPT| AI image generation
Claude AI| Portfolio customization
GitHub| Source code management
Netlify| Website hosting

---

💻 3. Requirements

Before starting, install or prepare:

1. A computer (Windows, macOS, or Linux).
2. Visual Studio Code.
3. Node.js and npm.
4. GitHub account.
5. ChatGPT account with image generation access.
6. Claude AI account.
7. Netlify account.

Required Websites

- ChatGPT: https://chatgpt.com
- Claude: https://claude.ai
- GitHub: https://github.com
- Netlify: https://www.netlify.com
- Visual Studio Code: https://code.visualstudio.com
- Node.js: https://nodejs.org

---

🎨 4. Step 1 – Download the Template

1. Download the portfolio template ZIP file.
2. Extract the ZIP file.
3. Open Visual Studio Code.
4. Select File → Open Folder.
5. Choose the extracted project folder.
6. Explore the project structure.

Make sure the project contains files such as:

portfolio/
│
├── public/
├── src/
├── package.json
├── index.html
├── tsconfig.json
└── vite.config.ts

The exact structure may vary depending on the template version.

---

🖼️ 5. Step 2 – Generate Hero Image Using ChatGPT

The hero image is the main visual element of the portfolio.

Instructions

1. Open ChatGPT.
2. Select image generation.
3. Upload a clear reference photograph.
4. Copy and paste the following prompt.

Hero Image Prompt

Using the attached photo, create a cinematic
16:9 (1920x1080) portrait of this exact person.

Keep the face, hairstyle and skin tone identical
to the reference photo.

Subject:
Waist-up, wearing smart professional clothing,
looking at the camera with a calm confident smile.

Position:
Subject on the RIGHT third of the frame.
The LEFT two-thirds must stay empty for website text.

Background:
Deep black-to-crimson swirling smoke,
glowing red rim light around the hair and shoulders,
tiny floating red embers.

Style:
Dramatic, high contrast, photorealistic,
sharp focus, no text, no watermark, no logos.

Save the Generated Image

Save the image as:

public/assets/hero-red-bg.jpg

Optional: About Section Portrait

Generate another portrait using this prompt:

Create a 4:5 vertical studio portrait of the
exact person in the reference photo.

Waist-up, smart professional clothing,
soft dark-red gradient background,
sharp realistic photography, no text.

Save as:

public/media/profile.webp

If the image is JPG, update its path in the portfolio data file.

---

📸 6. Step 3 – Prepare Project Screenshots

Prepare screenshots for each portfolio project.

Recommended Specifications

- Image size: 1280 × 720.
- Aspect ratio: 16:9.
- Format: JPG.
- High-quality screenshots.
- Avoid unnecessary text and watermarks.

Folder Structure

public/
└── assets/
    └── thumbnails/
        ├── project-1-1.jpg
        ├── project-1-2.jpg
        ├── project-1-3.jpg
        ├── project-2-1.jpg
        ├── project-2-2.jpg
        ├── project-3-1.jpg
        └── project-4-1.jpg

Use separate screenshots for each project.

---

🤖 7. Step 4 – Customize Portfolio Using Claude AI

Claude AI is used to customize the portfolio content without manually editing every section.

Instructions

1. Open https://claude.ai.
2. Start a new conversation.
3. Copy the customization prompt below.
4. Fill in your personal portfolio information.
5. Open the project in VS Code.
6. Find "src/data/portfolioData.ts".
7. Copy the complete file contents.
8. Paste the About Me information and existing TypeScript file into Claude.
9. Ask Claude to rewrite the complete file.
10. Copy Claude's output.
11. Replace the existing "portfolioData.ts" contents.

Claude Customization Prompt

I am using a portfolio website template.

Rewrite the ENTIRE portfolioData.ts file
using the personal information I provide.

RULES:

1. Preserve every existing export name.
2. Preserve every key and TypeScript type.
3. Preserve the original file structure.
4. Change values only.
5. Write in first person.
6. Use professional and concise language.
7. Do not invent experience, projects, or achievements.
8. Use kebab-case project IDs.
9. Keep image paths correct.
10. Maintain all required section counts.
11. Ensure the final TypeScript file has no syntax errors.

Return only the complete updated file
inside one code block.

MY PORTFOLIO INFORMATION:

[Paste your information here]

CURRENT portfolioData.ts:

[Paste the complete file here]

Important

Always provide Claude with the original "portfolioData.ts" file.

Do not ask Claude to guess the original structure.

---

⚙️ 8. Step 5 – Run the Project Locally

Open the project folder in Visual Studio Code.

Open Terminal

Select:

Terminal → New Terminal

Install Dependencies

npm install

Start Development Server

npm run dev

Vite will display a local development URL.

Usually:

http://localhost:5173

Open the URL in your browser.

Production Build

After completing customization:

npm run build

The production website will be generated inside:

dist/

Test the production build before deployment.

---

🐙 9. Step 6 – Upload Project to GitHub

GitHub is used to store and manage the portfolio source code.

Step 1: Create a Repository

1. Open https://github.com.
2. Log in.
3. Click New Repository.
4. Enter a repository name.
5. Select Public or Private.
6. Click Create Repository.

Step 2: Open Your Project in VS Code

Open the extracted portfolio folder.

Step 3: Open Terminal

Run:

git init

Add the project files:

git add .

Create a commit:

git commit -m "Initial portfolio upload"

Set the main branch:

git branch -M main

Connect your GitHub repository:

git remote add origin YOUR_GITHUB_REPOSITORY_URL

Push the project:

git push -u origin main

Replace "YOUR_GITHUB_REPOSITORY_URL" with your actual repository URL.

GitHub Upload Complete!

Your project source code is now available in your GitHub repository.

---

🌐 10. Step 7 – Deploy Website Using Netlify

Netlify allows you to publish your portfolio online.

Step 1: Open Netlify

Visit:

https://www.netlify.com

Step 2: Sign In

1. Create a Netlify account.
2. Sign in using GitHub.
3. Authorize access to your repository.

Step 3: Import Project

1. Open the Netlify dashboard.
2. Select Add new project.
3. Choose Import an existing project.
4. Select GitHub.
5. Choose your portfolio repository.

Step 4: Configure Build Settings

For a standard Vite project:

Setting| Value
Base directory| Leave empty
Build command| npm run build
Publish directory| dist

If your project uses a different configuration, follow its build settings.

Step 5: Deploy

1. Click Deploy.
2. Wait for the build process.
3. Check the deployment status.
4. Open the generated website URL.

Your portfolio is now live!

Step 6: Custom Domain (Optional)

1. Open Site configuration.
2. Select Domain management.
3. Choose Add a domain.
4. Enter your registered domain.
5. Follow Netlify's DNS instructions.

---

🔄 11. Step 8 – Update Your Portfolio

To update your portfolio later:

1. Open the project in VS Code.
2. Edit "src/data/portfolioData.ts".
3. Replace images inside "public/".
4. Run the development server.
5. Test all sections.
6. Build the project.

Push your changes:

git add .
git commit -m "Updated portfolio content"
git push

Netlify automatically rebuilds and deploys the website when GitHub integration is configured.

---

🛠️ 12. Troubleshooting

Problem 1: npm command not found

Install Node.js and restart the terminal.

Problem 2: Dependencies are missing

Run:

npm install

Problem 3: Website images are not displaying

Check:

- Image filename.
- Image extension.
- Folder location.
- Image path in portfolioData.ts.

Problem 4: Netlify deployment failed

Check:

- Build command.
- Publish directory.
- TypeScript errors.
- Missing dependencies.
- Netlify deployment logs.

Problem 5: Website works locally but not online

Run:

npm run build

Fix all build errors before deploying again.

---

📂 Final Project Structure

portfolio/
│
├── public/
│   ├── assets/
│   │   ├── hero-red-bg.jpg
│   │   └── thumbnails/
│   │
│   └── media/
│       └── profile.webp
│
├── src/
│   ├── components/
│   ├── sections/
│   ├── data/
│   │   └── portfolioData.ts
│   └── ...
│
├── package.json
├── index.html
├── vite.config.ts
└── README.md

---

🎯 Complete Workflow

Step| Platform| Purpose
1| Download Template| Get the source code
2| ChatGPT| Generate hero and profile images
3| Image Editor| Prepare project screenshots
4| Claude AI| Customize portfolio content
5| VS Code| Edit and test the project
6| GitHub| Upload source code
7| Netlify| Host the live website

---

⭐ Final Note

This template provides a starting point for creating a professional portfolio.

Customize the content, images, projects, and design according to your requirements.

No need to build the entire website from scratch.

Generate your images, customize your content, run the project, and deploy your portfolio.

Build. Customize. Deploy.


---

**Documentation workflow:**

ChatGPT → Claude AI → VS Code → GitHub → Netlify.

This README is intended to be reusable by anyone downloading the template. It contains no personal portfolio information.
