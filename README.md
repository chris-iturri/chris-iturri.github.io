# chris-iturri

Personal site for Chris Iturri: projects, resume, links and contact.
Plain HTML and CSS, no build step. Hosted with GitHub Pages.

## Files

| File | What it is |
|---|---|
| `index.html` | Home tab: hero, about, projects, selected work, path, skills, resume, contact form |
| `links.html` | Links tab: your own "Linktree" |
| `style.css` | Shared styles for both pages (light and dark mode follow the visitor's system) |
| `resume.pdf` | **Add this yourself.** The Resume buttons link to it |

## Before you publish

1. **Add your resume.** Export it as a PDF, name it `resume.pdf`, and put it in this folder.
2. **Fill in links.** Search both HTML files for `href="#"` and replace each with a real URL
   (GitHub repo, live demo, LinkedIn, booking page). Delete any card link you don't have yet.
3. **Connect the contact form (about 2 minutes):**
   1. Go to [formspree.io](https://formspree.io) and sign up for the free plan.
   2. Click **New form**, name it "Website contact", and use the email where you want messages.
   3. Copy the form endpoint, which looks like `https://formspree.io/f/abcdwxyz`.
   4. In `index.html`, replace `https://formspree.io/f/YOUR_FORM_ID` with your endpoint.
   5. Send yourself a test message from the live site and confirm it in your inbox
      (Formspree asks you to verify the first one).

   Your email address never appears on the site.

## Publish on GitHub Pages

1. Commit and push:
   ```bash
   git add .
   git commit -m "Add personal site"
   git push
   ```
2. On GitHub, open the repo → **Settings** → **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute your site is live at `https://<your-username>.github.io/chris-iturri/`.

Optional: add a custom domain (like `chrisiturri.com`) under the same Pages settings.

## Preview locally

```bash
python3 -m http.server 8000
```
Then open http://localhost:8000.

## A note on past employers

The "Selected work" cards describe problems, your role and results only. Keep it that way:
no internal architecture, code, screenshots or unpublished data from Uber, Apple or Aurora.
