# Publishing the DuaFocus pages (free, with GitHub Pages)

This folder is a tiny website: `index.html`, `privacy.html`, `terms.html`, `support.html` and `style.css`. No scripts, no trackers, no outside fonts.

Before publishing, replace every `[PLACEHOLDER]` (support email, date, developer name, country, year).

1. Push this project to GitHub (the `docs` folder must be in the main branch).
2. On github.com, open the repository and click **Settings**.
3. In the left menu, click **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, pick the `main` branch and the **/docs** folder, then click **Save**.
5. Wait a minute or two. GitHub shows your address, for example `https://<your-user-name>.github.io/<repo-name>/`. Your links are that address plus `privacy.html`, `terms.html` and `support.html`. Put them in `dua 1.0/Shared/AppLinks.swift` and in App Store Connect.

Note: GitHub Pages sites are public. If the repository is private, Pages may need a paid plan; you can also make a separate public repository that only holds this `docs` folder.
