# Import instructions

1. Open your GitHub repository in the browser.
2. Click **Wiki** and create an initial page once if the wiki is not enabled yet.
3. Clone the wiki repo:
   ```bash
   git clone https://github.com/<user>/<repo>.wiki.git
   ```
4. Copy all files from this bundle into that cloned wiki folder.
5. Commit and push:
   ```bash
   git add .
   git commit -m "Import wiki from README"
   git push
   ```

## Notes
- `Home.md` is the wiki landing page.
- `_Sidebar.md` creates the sidebar navigation on GitHub Wikis.
- Each generated `.md` file is one wiki page, split from a header in the source markdown.
