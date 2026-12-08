# cvsmith

A tailored CV for every job ad, built only from what you have actually done.

You bring your LinkedIn data export, or type your profile in yourself, and if you like, your GitHub username. You paste in the job ads you want to apply for. cvsmith writes one CV per ad, shows how well you match, and lists what the ad asks for that your profile does not show. You can then change any line yourself before you send it.

This repo holds the release notes and is where you can report a problem or ask for a feature. The app's source code is private.

**Use it at [cvsmith.co.uk](https://cvsmith.co.uk).** It is free, with no account to make.

## Why people use it

**Nothing is made up.** Every line on a cvsmith CV must point to something in your profile, and every line is checked twice before you see it. Anything that cannot be backed up is removed and shown to you. A skill the ad wants that you have no evidence of goes in the gap report instead of on your CV.

**Your profile can say more than LinkedIn does.** Add a role, project, degree, certificate or skill yourself, or a point under any job, and say what you did and achieved. What you add is checked like everything else, stays when you import a newer export and goes in your backups. Keep LinkedIn in step too, as recruiters often look at both.

**Your words have the last say.** Reword a line, take one off or drop a skill straight on the finished CV. Your changes sit beside the checked wording, so you can undo any of them, and the fact report shows exactly what you changed. Each reworded line is checked against your profile again as soon as you make it.

**Your data stays with you.** cvsmith has no accounts, no cookies and no tracking. Your profile, job ads and CVs are kept in your own browser and are never sent to us. To see how it is growing, cvsmith counts new users and CVs made, and the kind of job each CV is for, with nothing that could identify you. The only outside services it talks to are the AI you choose and, if you add your username, GitHub.

**You choose the AI.** Use Claude with your own Anthropic API key, usually a few tens of cents per CV, or run a model for free on your own computer with Ollama.

**CVs that get through.** Download a Word file laid out for applicant tracking systems, print to PDF or copy as text. Your email, LinkedIn and GitHub are real links. So are your projects and certificates, whether the link is in LinkedIn's Url box or written into the description.

## Getting started

1. Ask LinkedIn for your data export. It takes a few minutes to ask and LinkedIn emails you when it is ready.
2. Drop the zip on the cvsmith home page. Only your profile files are opened. No LinkedIn, or yours is out of date? Choose Start from scratch and type your profile in.
3. Check your profile, set up Claude or Ollama in Settings, and paste your first job ad.

The app has a Help page with a setup video under three minutes long, eight short tutorials and answers to common questions.

## Keep your work safe

Browsers sometimes clear a site's data on their own. Safari does it after seven days without a visit, and clearing your browsing history does it in any browser. As cvsmith never receives your data, there is no other copy.

Save a backup now and then from Your data on the Profile page. It is one file with your profile, job ads, CVs and model settings, and it never holds your API key. The app reminds you when you have made or changed a CV since your last backup. To move to another browser or computer, choose Restore from a backup on the home page.

## Report a problem

[Open a problem report](../../issues/new?template=problem.yml). Say what you did, what you expected and what happened instead. The browser you used and the version of cvsmith help too. The version is at the foot of every page.

**Never paste your CV, your profile, your LinkedIn export or your API key into an issue.** Everything here is public. If a problem only shows up with your own data, describe it in your own words or make up a small example.

## Ask for a feature

[Ask for a feature](../../issues/new?template=feature.yml). Say what you were trying to do and what got in the way. Before you post, look through the [open requests](../../issues?q=is%3Aopen+label%3Aenhancement) and add a thumbs up to any you want too. That is how requests are ranked.

## Security

If you find a way someone could get at a user's data or API key, please do not open an issue. Report it privately instead, as [SECURITY.md](SECURITY.md) explains.

## What is new

Every version is listed on the [releases page](../../releases), with what was added and what was fixed.

## Licence

cvsmith is free to use. The source code is private and all rights are reserved. The open source libraries and fonts it uses keep their own licences, which the app lists under Licences at the foot of every page.

This repo does not take pull requests, as there is no code here to change.
