# Eeman High School — GitHub and Netlify

This copy contains the latest glass-style homepage, school logo, seven development phases and email-code login. The public Supabase configuration uses the corrected project URL from the troubleshooting session. The Resend SMTP secret stays in Supabase, not in this repository.

## Save to GitHub
Extract the ZIP. Open the inner `eeman-high-school` folder in VS Code. Create a new private repository named `eeman-high-school` on GitHub, or update the existing Eeman repository using your usual Git workflow. Keep all project files (including hidden configuration files) at repository root, not the ZIP or an extra enclosing folder. Never commit private API keys, actual school data or backups.

For a new empty repository, run `git init`, `git add .`, `git status`, `git commit -m "Eeman school website"`, `git branch -M main`, `git remote add origin <your repository URL>`, and `git push -u origin main`. For an existing repository, do not force push or overwrite unrelated work.

## Netlify
Import the GitHub repository. Build command: `node scripts/build.mjs`. Publish directory: `dist`. Node: 22. Repository root as base. The included netlify.toml specifies these settings. If you set Netlify environment variables EHS_SUPABASE_URL and EHS_SUPABASE_PUBLISHABLE_KEY, both must match this Eeman project; they override assets/config.js. Never publish the full source folder.

## Existing database
Do not reinstall earlier database scripts or create a new administrator. The SMTP settings already saved in Supabase remain there. Before using real records, follow docs/EMAIL-CODE-SETUP.md, back up and test the OTP-only migration (15-email-code-login.sql), deploy the account creation Edge Function, and verify role access and email delivery. After deployment, configure the actual HTTPS Site URL, redirect URLs and allowed Edge Function origins. The Resend test sender supports only the registered recipient; a verified sending domain is needed for other users. Keep the local URL for local testing if needed. Never share OTPs or session tokens.

## Local preview
Open index.html with VS Code Live Server, or run `node scripts/validate.mjs` then `node scripts/build.mjs`. This package has passed static checks and a production-mode build, not live deployment or login tests.
