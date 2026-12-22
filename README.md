# Job Search Autopilot (test)

Set up your own daily job search agent in Claude. Each weekday it updates your application tracker from your email, finds new jobs that fit, tailors your resume and cover letter, drafts follow-ups and gives you a daily page with "I applied" buttons. It never applies, sends or signs in for you, and everything stays in your own accounts.

## Start here
Open the setup page: https://aidanrslong.github.io/job-search-autopilot-test/

## Files
- `index.html`: the setup page. List jobs you want and paste your resume to get suggested roles with short reasons, fill in your profile and copy your prompt. It runs only in your browser.
- `job-search-autopilot.skill`: guided setup inside Claude. Add it as a skill, then say "set up my job search".
- `prompt-template.txt`: the daily task prompt, with `{{PROFILE}}` where your profile goes.
- `job-search-tracker.xlsx`: a blank tracker, if you'd rather start from a file. The agent creates one for you on its first run otherwise.

## Run it locally
    git clone https://github.com/aidanrslong/job-search-autopilot-test.git
    cd job-search-autopilot-test
    python -m http.server 8000
Then open http://localhost:8000. Or just double-click index.html.

## You need
A Claude plan with scheduled tasks, plus Google Drive, Google Sheets and Google Docs connected in Claude.

Email: connect Gmail, Outlook (Microsoft 365), Fastmail or Zoho Mail so the agent can log applications and replies. Using Yahoo, iCloud, AOL or another email with no Claude connector? Pick "other" on the setup page: the agent skips email and uses your "I applied" taps, or forward job mail to a Gmail or Outlook address and connect that.
