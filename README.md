# Job Search Autopilot (test)

Set up your own daily job search agent in Claude, ChatGPT or Meta Muse, on a schedule or run whenever you like. Each weekday it updates your application tracker from your email, finds new jobs that fit, tailors your resume and cover letter, drafts follow-ups and gives you a daily page with "I applied" buttons. It never applies, sends or signs in for you, and everything stays in your own accounts.

## Start here
Open the setup page: https://aidanrslong.github.io/job-search-autopilot-test/

## Files
- `index.html`: the setup page. List jobs you want and upload (PDF) or paste your resume to get suggested roles with short reasons, fill in your profile and copy your prompt. It runs only in your browser.
- `job-search-autopilot.skill`: guided setup inside Claude (Claude only). Add it as a skill, then say "set up my job search".
- `prompt-template.txt`: the Claude prompt (daily page with "I applied" buttons), with `{{PROFILE}}` where your profile goes.
- `prompt-template-other.txt`: the ChatGPT / Meta Muse prompt (daily report; reply "applied: Company - Title" to log a job).
- `job-search-tracker.xlsx`: a blank tracker, if you'd rather start from a file. The agent creates one for you on its first run otherwise.

## Run it locally
    git clone https://github.com/aidanrslong/job-search-autopilot-test.git
    cd job-search-autopilot-test
    python -m http.server 8000
Then open http://localhost:8000. Or just double-click index.html.

## You need
Claude, ChatGPT or Meta Muse. Scheduling is optional: pick "I'll run it myself" on the setup page if you can't schedule tasks. Connect Google Drive (plus Google Sheets and Google Docs in Claude) so it can keep your tracker and tailored resumes.

Email: connect Gmail or Outlook (in Claude, through the Microsoft 365 connector) so the agent can log applications and replies.
