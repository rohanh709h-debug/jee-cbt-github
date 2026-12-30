# JEE practice CBT

Push to `main`; `.github/workflows/pages.yml` deploys the site to GitHub Pages. A maintainer may need to approve the first workflow run in GitHub Actions before the initial deployment.
Answer keys and these notes are readable by anyone if the repository is public.
TAPS/ holds the raw test PDFs, including answer keys and solutions. Leave that folder out of a public repository if students should not see them.

Logins and progress are stored in Firebase (project jee-cbt-8f13c). Add users in the Firebase console. Firestore must use the rules in firestore.rules.
JEE Main: single +4/-1, numerical +4/-1, first 5 numericals answered per subject count. JEE Advanced: single +3/-1; multiple +4, partial +1, -2; numericals as set per question in each paper.
