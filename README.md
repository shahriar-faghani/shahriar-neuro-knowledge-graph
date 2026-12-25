# Shahriar Neuro Knowledge Graph

A growing, disease-centered educational reference for neuroradiology. It contains imaging patterns, anatomy, mechanisms, differential diagnosis, next investigations, memorable imaging pearls, and references. Personal quiz histories, responses, confidence ratings, scores, and patient identifiers are excluded.

## Website
The static website is designed for GitHub Pages. Its source of truth is `cases.json` on the `main` branch. It loads locally from the repository and does not use a ChatGPT-hosted backend or require an account to browse.

## Local development
Run `python3 -m http.server 8000` from the repository root and open `http://localhost:8000`.

## Updating the knowledge graph
Edit `cases.json` using stable disease IDs and preserve existing content and references. Commit changes to `main` to update the published site. Never include private case/session histories, patient information, or credentials in this public repository.

This is an educational reference, not a substitute for clinical judgment.
