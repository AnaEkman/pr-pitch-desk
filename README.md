# PR Pitch Desk

A PR skill for AI assistants. It helps you pitch your own articles, op-eds and expert quotes to publications and journalists, without handing the writing to a machine.

It does the research and checking around a pitch. You write the pitch and you press send.

## Why it works this way

I researched how pitching works in 2026 before building anything. The short version: editors are buried, and they can tell when a pitch was written or sent by AI.

- 53% of journalists oppose receiving AI-generated pitches (Cision State of the Media 2026, 1,899 journalists).
- About half say the pitches they get are seldom or never relevant to their work (Muck Rack State of Journalism 2026).
- Short pitches win. Under 150 words got roughly four times the response rate of 500+ words in one 2026 analysis (EPR Research).
- Only 12% of PR pros who use AI use agents, and 90% would be more comfortable if a human approves each action (Muck Rack State of AI in PR 2026).
- On one journalist-request platform, banned accounts were about 3.6 times more likely to have a pitch flagged as fully AI-generated (Pangram Labs analysis of Featured data).
- Some outlets say it outright. Dark Reading's contributor guidelines tell authors not to use AI to write the column.

So the skill automates the parts editors never see and leaves the parts they do see to a person.

## What it does

| Mode | What you get |
|---|---|
| Radar | Three timely angles a week, each with a news peg, a best-fit outlet and the question only you can answer |
| Target check | The outlet's rules, what the section has run lately, the right editor, and when you last pitched them |
| Pitch check | Five passes on your own draft: rules, fact-check, confidentiality, sounds-automated, and a skeptical editor's read |
| Follow-up | One follow-up, timed three to seven days out, with a suggestion for what to add |
| Log | A tracker of every pitch, reply and follow-up date |
| Source requests | A daily sweep of free request services, ranked by fit. Your answer is built from your own views, read as the outlet's readers would read it, and checked, with the analysis shown below it |
| Full submission | For outlets that want the finished article: seven passes on your own draft: outlet rules, unpublished, promotion, confidentiality, fact-check, sounds-automated, and an editor's readiness verdict |

## What it will not do

- Write your pitch (a journalist-request answer is built from your own views, and you approve it)
- Write your article
- Send anything on your behalf
- Invent facts, names or numbers
- Send one pitch to several editors

These are built in as ground rules, not settings.

## What is in this repo

```
README.md                       this file
skills/pitch-desk/SKILL.md      the skill itself
templates/tracker-template.csv  a starter tracker with made-up rows
templates/pitch-example.md      a made-up pitch and what Pitch check says about it
CHANGELOG.md                    what changed and why
.gitignore                      keeps your private/ folder and real trackers out of the repo
```

## Using it

1. Add the `skills/pitch-desk` folder as a skill in your AI assistant. Check your assistant's documentation for how it loads skills.
2. Copy `templates/tracker-template.csv` somewhere private and replace the sample rows with your own targets.
3. Ask for a mode by name, for example "run Radar for this week" or "Pitch check this draft".

The skill uses whatever tools your assistant has connected: web search, a spreadsheet, email drafts. With none connected, it asks you to paste what it needs.

To run Radar on a schedule, set a weekly task that asks for the Radar brief. When no one is present it produces the brief and nothing else.

## Keep private

Do not commit your real tracker, editor contact details, pitches or anything belonging to your employer. The `.gitignore` excludes a `private/` folder for that.

## Results

To be added after the first month of use: pitches sent, replies, placements, and what I changed.

## Sources

- [Cision 2026 State of the Media Report](https://www.cision.com/resources/guides-and-reports/sotm/)
- [Press Gazette: journalists don't want AI-generated pitches](https://pressgazette.co.uk/comment-analysis/how-journalists-are-using-ai-2026/)
- [Muck Rack State of Journalism 2026](https://muckrack.com/stateofjournalism/)
- [Muck Rack State of AI in PR 2026 (release)](https://business.ricentral.com/ricentral/article/gnwcq-2026-1-21-muck-rack-report-finds-generative-ai-adoption-in-pr-has-leveled-off)
- [EPR Research: PR Pitch Response Rate Study 2026](https://everything-pr.com/epr-research-and-5w-release-the-pr-pitch-response-rate-study-2026)
- [PR Daily: AI-written pitches are hurting PR](https://www.prdaily.com/ai-written-pitches-are-hurting-pr-and-media-is-saying-it-out-loud/)
- [Pangram Labs on AI-generated pitches on Featured](https://www.wsbtv.com/news/how-journalists-feel/CNB75FZYCU3RDMUA27SI3AXZ7Q/)
- [Dark Reading: How to submit a column](https://www.darkreading.com/cyberattacks-data-breaches/how-to-submit-a-column-to-dark-reading)

## Install with Claude Code

```
claude plugin marketplace add AnaEkman/ekmangtm-skills
claude plugin install pr-pitch-desk@ekmangtm
```

Or copy the folder under `skills/` into your own skills folder.

## License

Apache License 2.0. You may use, change and share this, including at work and in client projects. Keep the `LICENSE` and `NOTICE` files with any copy you share. See [LICENSE](LICENSE).

## Author

Built by Ana Ekman. Feedback and suggestions welcome through Issues.
