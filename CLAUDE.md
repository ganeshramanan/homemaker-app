# CLAUDE.md

Start with `HANDOVER.md` in this folder. It describes the product, the architecture, the owner's rules, the open items and how to add a new section.

Rules that matter most:
- Test on Render, not locally. Check `npm run build`, commit, and `git push` to `main` without asking. Render redeploys and runs migrations by itself.
- No service worker, no extra caching.
- Never commit secrets. Setting names are listed in `HANDOVER.md`; values live in Render and GitHub secrets.
- All data is per user. Never add an admin route that reads diary text, photos or weight data.
- New database changes need a new hand-written migration in `prisma/migrations/`; never edit an old one.
- Keep the UI mobile first, icons from `lucide-react`, English and Tamil strings together.
- Do not touch the separate MotoBill project (live customer) from here.
