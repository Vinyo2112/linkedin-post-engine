# LinkedIn Post Engine

Automated LinkedIn post generator. Runs on a Claude Code Routine every Monday, Wednesday, and Friday at 9 AM.

## How it works
1. Scrapes recent posts from creators listed in `creators.json` via Apify
2. Scrapes my own recent posts via Apify
3. Analyzes top performers + my own patterns
4. Generates a draft post in my voice into `posts/YYYY-MM-DD.md`

## To update
- Add/remove people in `creators.json`
- Tune voice in `style-notes.md`
- Update bio in `my-profile.json`
