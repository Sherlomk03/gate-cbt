# GATE 2027 CBT

Browser-based GATE EE/EC practice workspace with a date-indexed daily paper reader, historical question library, answer grading, paper history and topic-wise revision.

## Open the website

- Daily CBT: https://sherlomk03.github.io/gate-cbt/daily-pyq.html
- Subject/topic PYQ library: https://sherlomk03.github.io/gate-cbt/pyq-library.html
- Dashboard: https://sherlomk03.github.io/gate-cbt/

## Daily paper data contract

The daily reader loads its manifest from `papers/daily-pyq/manifest.json` and each paper from `papers/daily-pyq/<YYYY-MM-DD>.json`. A date is available only when its JSON is present and listed in that manifest. The reader selects the latest listed paper when today's date has not been published; it does not generate replacement questions.

Each daily paper is expected to contain exactly 40 questions: 10 Engineering Mathematics, 10 Network Theory and 10 from each of the two scheduled technical subjects. General Aptitude is excluded. Official GATE questions must retain their original source image, year, branch, question number, marks, type and matched official key. User-provided ACE classroom questions, when eligible, must remain explicitly labelled as ACE and use independently checked solutions; they are not official GATE PYQs.

Do not add AI-generated or memory-reconstructed questions to the daily paper. Do not claim a paper, source year, answer-key match, image audit, branch ratio or repeat audit unless the underlying records have been checked. Subject/topic labels may be provisional and should be treated accordingly.

## Current publishing state (checked 15 December 2026)

The daily manifest currently lists 12 December 2026 as its newest paper. The dated JSON files for 13, 14 and 15 December 2026 are not present in the repository. The 12 December paper is therefore the latest available paper; it must not be described as today's paper. No missing paper is backfilled with generated questions.

The separate `papers/manifest.json` file is a legacy manifest. The daily CBT reader does not use it.

## Hosting and deployment

GitHub Pages is configured through GitHub Actions. The workflow `.github/workflows/deploy.yml` runs validation scripts before deployment. A successful repository commit is not proof that Pages has finished deploying; verify the public page after the Actions deployment completes.

## Local progress and privacy

Answers and history are stored in browser `localStorage` for that browser and site. They are not synced across browsers/devices. Use Settings → Download complete backup to safeguard local progress. Do not commit personal backups or API secrets to this public repository.
