# Changelog

## 0.7.0 (2026-12-14)

Answers to journalist requests start from the user's own opinion.

- Source requests step 5: the user is the expert giving the opinion. The answer is built from the user's own views (what they said and what they published recently) and leads with their position, not a statistic
- A catalyst or a "why" is answered with the cause (what is changing and why), not a survey number. A statistic is used only when the journalist asked for data and it is fresh, with a stated sample
- The answer is read line by line as the outlet's readers would read it (for example a CIO), and fixed where they would skip, object or not understand
- The finished answer comes first, with a short analysis below it: the target reader, what changed after that reader's read, the sources with dates, and which lines are suggestions
- Ground rule 1 notes this exception: journalist-request answers are built from the user's views. The user still approves and sends every answer

Why: a predictions-roundup answer went through four drafts. The first cited an 18-month-old analyst forecast, the next a vendor's survey offered as the "catalyst", and neither was read as the outlet's readers (CIOs) would read it until the user asked.

## 0.6.0 (2026-12-10)

Free sources for signals, editors and source requests.

- Radar lists free places to check for leading signals, none needing an account: Google Trends, Hacker News, a set of subreddits, GDELT, job postings, and earnings calls and analyst notes. It says when one is blocked and logs which sources were checked in the sources ledger
- Radar step 7 runs the Source requests inbox sweep and lists any request that matches an angle
- Target check finds the editor for free: masthead and guidelines, bylines in the target section, the editor's author page and social profile, and a search for what they have accepted lately. Each fact gets a link and a date. It prefers the published submissions address and never guesses an email from a name pattern
- Source requests is rebuilt around free services (HARO, Source of Sources, Qwoted Basic, #journorequest) and an inbox sweep. It lists open requests with deadlines in the user's time zone, drops expired, off-lane, anonymous and paid requests, ranks the rest, checks the user's answer (under 200 words, answers in the first sentence), logs each answer and looks for published coverage once a month. On a schedule it produces only the ranked list

Why: the earlier steps assumed paid tools or a request service the user might not have. The free versions cover the same ground and keep every step checkable.

## 0.5.2 (2026-11-27)

Radar keeps a record of its sources and looks for bad news on purpose.

- Sources ledger: every source read is logged with the date, whether it was used, and why it was excluded. Later runs skip covered sources unless they have new content, and areas with nothing found are logged as coverage gaps
- All three Radar researchers search for negative and mixed findings (failed pilots, abandoned projects, studies that found no effect), mark each finding positive, negative or mixed, and note who funded any survey or study
- The separate checker rates each source on the AACODS checklist (authority, accuracy, coverage, objectivity, date, significance) and flags vendor-commissioned research

Why: ideas adapted from a separate research-monitoring process built on evidence-surveillance practice (Cochrane, PRISMA-S, AACODS). Several first-run sources were vendor-supplied numbers or vendor-commissioned studies, and the strongest opinion pieces usually rest on counter-evidence.

## 0.5.1 (2026-11-27)

Checks the employer's own content.

- Target check has a new step: read the employer's blog, newsroom and recent posts on the same topic, and flag an angle the employer sells a service for, or an argument or framework the employer has already published
- Full submission's promotion check also flags arguments that lead toward a service the employer sells, even when the employer is not named, and anything that repeats the employer's published content

Why: the first team Radar picked an angle the employer had already published the same argument on, including a similar framework, and the employer sold a service for the fix. Target check had no step that would have caught it.

## 0.5.0 (2026-11-27)

Radar can run as a small team.

- New "Radar team" section: when the session can start subagents, the lead writes a plan file first, then three researchers run at the same time (events, signals, news and outlets), each with an objective, output format, tools and a "do NOT cover" line
- Each researcher saves its findings to a file and hands back only the path
- A separate checker that did not do the research checks every link, date and attribution in the three angles before the user sees them
- Scheduled runs may write working files in their own scratch space; nothing goes to the user's tracker, email or accounts
- Falls back to the single-agent Radar when subagents are not available

Why: Radar is three separate research jobs done one after another. Anthropic's write-up of its multi-agent research system reported large gains on broad research from a lead agent with parallel subagents, at a higher token cost. Radar is broad and weekly, so it is the one mode where the extra cost pays off. Pitch check stays single-agent. On the first run (about 570K tokens across four agents), the separate checker caught a stale date that the lead had used as a news peg.

## 0.4.2 (2026-11-27)

Easier to answer.

- The skill asks one question at a time, with two to four choices to pick from and the recommended one first, instead of a list of open questions

Why: a review session with several open questions at once was slow to answer from a phone. Picking from choices is faster and keeps each decision separate.

## 0.4.1 (2026-11-27)

Confidentiality pass now checks where a method's example comes from.

- The skill reads a project brief, as well as a tracker, before asking for the user's lane, goal, targets and off-limits list
- New method test in the confidentiality pass (Pitch check, Full submission and Source requests): was the method used in more than one setting, can it be shown with a public or made-up example, and do any numbers, names, events or wording trace back to a case brief, interview, client document or one identifiable employer

Why: reviewing the methods behind a first set of article ideas showed that a method can be the author's own practice while its example still belongs to one employer, client or interview. The earlier pass checked for prices and names, but not for that.

## 0.4.0 (2026-11-27)

Tighter checking, after a first day of real outlet research.

- Target check now says how each rule was read: confirmed on the outlet's page, not stated, or could not read. It flags pages read only as an excerpt and asks for a full read before the first submission
- Target check looks for paid routes beside the free one, and confirms the site is the right publication
- New peer benchmark step for building a target list: where peers and competitors get published, with speaking routes listed separately
- New fact-check standard shared by all modes: stamps (verified, reported, inference, please confirm), three failure patterns (stale dates, wrong attribution, stitched statistics), and a source for the user's own numbers
- New confidentiality pass in Pitch check and Full submission, checked against an off-limits list the user gives once
- Format reminder corrected: trade bylines are not always pitch first

Why: a summarized read of one outlet's guidelines missed its ban on AI-written columns, and a full-page read caught it. One outlet sold paid placements beside its free route and had a look-alike domain. Checking where peers publish found an outlet that searching had missed.

## 0.3.0 (2026-11-27)

Added a path for outlets that do not take pitches.

- New mode 7, Full submission, for outlets that want a finished article or a contributor application
- Target check now names the route each outlet uses: pitch first, full submission, or application
- Checks for previously published text, since most outlets require unpublished work

Why: researching target outlets showed that several, including VentureBeat and InformationWeek, review finished articles only. The first version assumed a pitch always comes first.

## 0.2.0 (2026-11-27)

Radar now predicts instead of only reporting recent news.

- Scheduled events first: conferences, end-of-support dates, regulation deadlines, editorial calendar themes
- Leading signals: search interest, practitioner forums, analyst notes, funding, job postings, adjacent industries
- Convergence rule: two independent signals before a topic counts as emerging
- Stage label (early, rising, peak) and a pitch-by date based on the outlet's lead time
- Signals log, reviewed weekly to see which sources predict well

## 0.1.0 (2026-11-27)

First version.

- Six modes: Radar, Target check, Pitch check, Follow-up, Log, Source requests
- Ground rules: the skill does not write pitches or articles, does not send anything, does not invent facts, and never suggests one pitch to several editors or an op-ed to more than one outlet at a time
- With an email tool connected, the skill may save a draft that contains only the user's own words, and says that it did
- Pitch check runs four passes: rules, fact-check, sounds-automated, editor
- Timing guidance: send before noon in the editor's time zone early in the week, pitch calendar-tied pieces several weeks ahead; journalists work through holiday weeks, and slow news periods can be easier for op-eds
- Format reminders for op-eds, trade bylines, freelance features and expert quotes; a one-time question about the user's employer rules (byline approval, company title or own name); response rules: short answers, a source link for every external fact
- Tracker template and one worked example with made-up data

Why these choices: journalist surveys from 2026 show most editors reject AI-written pitches, and practitioners report errors when AI output goes out unchecked. The fact-check pass and the editor pass were added after reviewing how other people automate pitching and where it went wrong for them.
