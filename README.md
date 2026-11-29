# Freeman School Portal – Login & Registration System

A simple, professional authentication system built with plain HTML, CSS and JavaScript (no install, no build step).

## Features
1. **Identification** – registration with unique email, name, role and input validation.
2. **Authentication** – password (hashed with PBKDF2 + salt) and **two-factor authentication** using TOTP codes (works with Google Authenticator, Microsoft Authenticator and Authy). Includes a 30-second lockout after 5 wrong passwords.
3. **Authorization** – 3 roles with different permissions:

| Page | Student | Teacher | Admin |
|---|---|---|---|
| Overview | yes | yes | yes |
| My Courses | yes | yes | yes |
| Gradebook | no | yes | yes |
| User Management | no | no | yes |

## Role access
- Student accounts can register directly.
- Teacher and administrator accounts require an invitation code.

## Run locally
Open `index.html` in a browser (or use VS Code Live Server).

## Deploy on GitHub Pages
1. Create a new GitHub repository and upload `index.html` and `README.md`.
2. Go to **Settings → Pages**.
3. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
4. Your site appears at `https://YOUR-USERNAME.github.io/REPO-NAME/` in about a minute.

## Deploy on Vercel
1. Push the same repository to GitHub.
2. Go to vercel.com, sign in with GitHub and click **Add New → Project**.
3. Import the repository and click **Deploy** (no settings needed).

## Notes
- Users are stored in the browser's `localStorage`, so each browser has its own accounts. A production system needs a server database and server-side role checks.
- Two-factor authentication requires an authenticator app; the code is no longer displayed on screen.
