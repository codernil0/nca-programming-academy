# NCA Technical – Programming Academy

A responsive static learning website for C, C++ and C# created for Nil Chan Alom / NCA Technical.

## Features
- 3 programming courses with 20 topics each (60 curriculum topics)
- Lesson explanations, syntax examples and practice tasks
- Searchable course syllabus
- Quiz module with score and explanations
- Project ideas for each language
- Browser-local learning progress using localStorage
- Progress export as JSON
- Responsive desktop and mobile layout
- Creator profile link: https://codernil0.github.io/ncatechnical/

## Run locally
Open `index.html` in a modern browser. No build tools or dependencies are required.

## Publish with GitHub Pages
1. Create a GitHub repository named `nca-programming-academy` (or choose another name).
2. Upload `index.html` and this README to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for the Pages deployment to finish. The site will be available at:
   `https://YOUR-GITHUB-USERNAME.github.io/nca-programming-academy/`

If you want the site at `https://YOUR-GITHUB-USERNAME.github.io/`, the repository must be named exactly `YOUR-GITHUB-USERNAME.github.io`.

## Important technical notes
This is a static front-end website. Lesson completion, quiz statistics and preferences are stored in the current browser using localStorage. They are not synchronized across devices or users. There is no server-side authentication, database, admin CMS, or remote code execution service included. Add a secure backend and a trusted compiler API before advertising those features.

## Suggested next development phase
- Backend authentication and student accounts
- Database-backed progress and admin course editor
- Sandboxed code execution integration for C, C++ and C#
- More question banks, downloadable notes and certificates