Wakanda Pod — PR Submission Essentials

Scope

Only change files inside community-contributions/.
Do not modify root/config files (e.g., .gitignore, uv.lock, .env.example, or anything outside the allowed folder).
Do not include config files in your PR — no .gitignore, .env, .env.example, uv.lock, or any root-level config files. Your PR should only contain your actual code files inside your community-contributions/ folder
Git tip: Don't use git add . — it picks up everything, including config files you didn't mean to include. Instead, stage only your files:

git add community-contributions/your-folder/
Or file by file:

git add community-contributions/your-folder/your-file.ipynb
git add community-contributions/your-folder/your-script.py
File organization

If you’re submitting more than one file (max 5), put them in a single folder inside community-contributions/ (don’t scatter files).
Size limits

Keep the total submission under 2,000 lines(lower if possible). If it’s too big, remove boilerplate/unnecessary files.
Before submitting (must check “Files changed”)

Confirm all changed files are within community-contributions/.
Lines added (green) should be reasonable (don’t dump an entire codebase).
Lines deleted (red) should be 0 (don’t delete existing repo content).
Security

Never hardcode API keys. Use .env locally and don’t commit secrets. Any visible key = immediate rejection.
PR comment

Write it yourself: 2–3 sentences, simple, personal, and what you learned.
Avoid emoji-heavy, overly polished, “AI-sounding” writeups.
Outcome

Reviews are pass/fail style:

Approved: meets requirements
Changes requested: fix specific issues and push again
Rejected: fundamental issue (wrong files touched, secrets, missing requirements)
Mindset

Treat every PR like a client deliverable: clean changes, clear communication, and secure practices.