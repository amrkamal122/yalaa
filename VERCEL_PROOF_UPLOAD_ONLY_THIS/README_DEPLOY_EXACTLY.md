# Upload this folder only

This is the deployment-safe Vercel version.

The project root must contain exactly these important files:

- package.json
- build.js
- index.html
- vercel.json

Vercel settings:

- Framework Preset: Other
- Install Command: npm install OR leave default
- Build Command: npm run build
- Output Directory: dist
- Root Directory: the folder containing package.json

Do not upload previous versions with this. Do not upload a ZIP directly inside another project folder.
