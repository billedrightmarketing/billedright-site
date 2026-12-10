# Guide: Connecting Claude to GitHub and Publishing Website Changes

Audience: team members who update the Billed Right website with Claude.

Repository: https://github.com/billedrightmarketing/billedright-site
Hosting: Netlify. A push to the `main` branch on GitHub deploys the live site automatically.

---

## 1. How publishing works

```
Your computer  --(commit)-->  local history  --(push)-->  GitHub (main)  -->  Netlify builds  -->  Live site
```

- **Editing and committing happen on your computer.** Nothing is public yet.
- **A push sends your commits to GitHub.** Netlify sees the push to `main`, runs `python3 build.py`, and publishes the `dist/` folder.
- So a push is the moment changes go live. There is no separate publish button.

## 2. IMPORTANT: every push costs 15 credits

**Every "push" to GitHub costs 15 credits.** Commits are local and are not the issue; the cost is per push.

**So: batch your changes. Do as much work as you can, then push once.**

Do:
- Make several related changes, check them, commit them, and push everything together at the end of a work session.
- Preview the site locally before pushing (see section 5).
- Ask Claude to "commit" as you go, but only say "push" when you are ready to go live.

Don't:
- Push after every small edit, typo fix, or tweak.
- Push to "see if it works". Test locally first.
- Push the same page several times in one day when one push would do.

A good rhythm: work, commit, work, commit, review everything, **one push**.

## 3. One-time setup

### 3.1 Get access
1. Make sure you have a GitHub account.
2. Ask a repository admin to add you as a collaborator on `billedrightmarketing/billedright-site` (write access). Accept the invitation email.
3. Make sure you can sign in to Claude with your own Claude account.

### 3.2 Connect Claude to GitHub
1. Open Claude Code (the Claude desktop app, Code tab) and sign in.
2. Connect your GitHub account when Claude asks for GitHub access, and approve the permissions. If you are not prompted, sign in to GitHub on your computer with the GitHub CLI by running:
   ```bash
   gh auth login
   ```
   Choose GitHub.com, HTTPS, and sign in through the browser.
3. Confirm you are signed in:
   ```bash
   gh auth status
   ```

### 3.3 Get the project onto your computer
```bash
git clone https://github.com/billedrightmarketing/billedright-site.git
```
Then open the `billedright-site` folder in Claude Code. Claude reads the project's `CLAUDE.md` and follows the site's rules automatically.

## 4. Every work session

1. **Start by pulling the latest changes.** Other people (and other sessions) may have pushed since you last worked. Ask Claude "pull the latest from GitHub", or run:
   ```bash
   git pull --ff-only
   ```
   If this fails, stop and ask for help instead of forcing it.
2. **Make your changes** by describing them to Claude.
3. **Preview locally** (section 5) and check that pages look right on desktop and mobile.
4. **Commit as you go.** Committing is local and free of the push cost. Small, clear commits make mistakes easy to undo.
5. **When the whole batch is ready, push once.** Ask Claude to "push", or run:
   ```bash
   git push
   ```
6. **Check the result** (section 6).

## 5. Previewing before you push

Ask Claude to build and preview the site. The build is:
```bash
python3 build.py
```
It regenerates the `dist/` folder, which is what Netlify publishes. Open the page in the preview and look at it before pushing.

Note: the client survey (`/client/nps/...`) talks to an API that only allows requests from billedright.com. It cannot be fully tested locally or on a Netlify deploy preview. Test it on the live site after pushing.

## 6. After you push

1. Open Netlify and watch the deploy finish. It normally takes a few minutes.
2. Open the live page and check the change, on a phone as well as a computer.
3. If something is wrong, tell Claude what you see. Fix it and batch the fix with any other pending changes where possible, rather than pushing a series of tiny corrections.

## 7. Safety rules

- **Pushing to `main` is publishing.** Only push work you have reviewed.
- **Never** state or imply that Billed Right is SOC 2 certified, and never present future capabilities as live. Claude follows these rules from `CLAUDE.md`, but double-check the copy.
- Do not paste passwords, API keys, or tokens into Claude or into any file in the project.
- Do not force-push (`git push --force`) or rewrite history.
- If `git pull` reports a conflict or anything you do not understand, stop and ask before continuing.
- To undo a bad change that is already live, ask Claude to revert that commit, and push the fix (one push).

## 8. Quick reference

| I want to... | Do this |
|---|---|
| Get the latest site changes | `git pull --ff-only` |
| See what I have changed | `git status` |
| Save my work locally | Ask Claude to commit (no push cost) |
| Preview the site | `python3 build.py`, then open the page |
| Publish to the live site | `git push` (**costs 15 credits, so batch your changes**) |
| Check the deploy | Netlify dashboard, then the live URL |
