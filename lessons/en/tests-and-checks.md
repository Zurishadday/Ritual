# Tests and checks

What applies when you check something: automated tests, validators, reviews, calibration.

### 13. A checker that never saw the error verifies nothing

`origin: field · ~opus · 2026-08` · `groups: scripts-and-files` · `seen: ~opus 2026-10, claude-opus-5-5 2026-10, claude-opus-5-5 2026-11`

**The idea.** A test that always passes may be broken. The only way to know is to watch it fail against the real error.

**Example.** A test that banned a word only looked for the lowercase version; with capital letters or an accent, it passed.

**Another example.** 37 duplicate records were seeded for an exercise and the count came back 92: the data already had natural matches. A check that compared the count with what was seeded, before saving, caught it.

**One more example.** A rule that detected indented code flagged a line that started with a text: the case that should pass did not have that shape. And a test that the text comparison worked passed even though the comparison was broken, because another review rejected the error first.

**A fourth example.** A classifier that flags sales objections scored 0 false alarms on 30 ordinary customer sentences, and that number was reported. Adding 25 sentences on the same topics said the other way round (buying signals like "can I pay by card?") made it fire 7 times. In another project, a detector that lowered breaths in a voice track also lowered the final "s" of words: nothing in its test sounded like a breath without being one.

**A fifth example.** A narration pipeline transcribed each generated sentence and made it again while its similarity with the script stayed under 90 %. In one video, 10 of 13 sentences were made again four rounds in a row, minutes each on a shared machine (the run was not timed). Whoever listened found them said right: the transcriber wrote names and keys as letters and digits ("C2", "Ctrl-D") where the script spelled them out, so every correct take failed. Lesson 71 is the same check failing the other way.

**A sixth example.** Another lesson's narration went into the same kind of batch, up to six takes per sentence, without trying a few first. The check rejected 15 of 29 sentences in the first round: 12 for a short silence at the end, not for the words, and 3 for numbers written as digits. A first diagnosis proposed two takes, since almost no late take passed; a second review found those takes were doomed by the checker's format: with the comparison fixed, retrying a text rejection passed in 15 of 18 cases.

**Detector question.** Did I test my check against the error in the forms it would really appear? And against the correct cases that look most like the error: same topic, same words, opposite meaning? If it retries on its own: did a few hard items run first, and do retries change anything once false rejections are out?

**Warning sign.** "It already passes, so it's set up right." · "Zero false alarms, done." · "Let it retry until it passes." · "It has six tries, something will come out."

**What to do.** Calibrate it with two cases: one where it must find something and one where it must not, and run it for real on the day it's born. The good case matters as much as the bad one: a checker that rejects what's correct is broken too, and that is harder to notice because it looks strict. The good case includes the real forms of what's correct, including the ones you didn't write yourself: another order, another name. Build the hardest ones on purpose: for each thing the check must catch, its twin that it must let through, and report false alarms on those apart from the easy ones; a zero that only comes from easy cases says nothing. Each check calibrates itself: if another one catches the error first, yours was never tested. And a review that repeats what it already read can't fail (a "second run" that rereads the same file): replace it with a reconciliation that does fail if something is wrong. A check that rejects and retries on its own shows the detail of its first rejection before the loop goes on: if the difference is form, not content, normalize both forms in the checker, add that pair as a case that must pass, and stop the loop after two rejections that show the same difference, handing the item to a person (see lesson 27). Before a long batch with a new voice, engine or input, run three to five of the hardest items and read their rejections; choose the retry cap only from results re-scored after fixing the checker (see lesson 50).

### 14. The probe doesn't travel the channel it investigates

`origin: field · ~opus · 2026-08`

**The idea.** If your check goes through the same pipeline that could have caused the damage, the damage affects the check too, and it answers the same whether things are right or wrong.

**Example.** They were looking for an accent problem by sending queries with accents through the same route that was damaging them.

**Detector question.** Does the transformation I'm investigating also transform my test?

**Warning sign.** "I check it by sending another query just like it."

**What to do.** Build the test in a form the damage cannot touch.

### 15. A test that switches itself off doesn't report that it switched off

`origin: field · ~opus · 2026-08`

**The idea.** The branches that say "if I can't find the data, I skip the test" activate exactly when the world changes, and they stop watching without anyone noticing.

**Example.** A test located a table by its title and, if it didn't find it, skipped. The title changed, and the test passed for weeks without checking anything.

**Variant.** A check that falls over at the first broken file leaves every file after it unwatched. A validator that crashes, instead of reporting "this page can't be read, line 12", switches off the whole review.

**Detector question.** Does my test have a silent exit that activates with a legitimate change?

**Warning sign.** "If I can't find the anchor, I skip the test."

**What to do.** If what's missing is a tool, skipping it is honest. If what's missing is the data being watched, the test must fail. And a file that can't be read is a finding with its line, not the end of the review.

### 16. Your checker's filter usually excludes exactly what matters

`origin: field · ~opus · 2026-08` · `groups: git-and-process` · `seen: ~opus 2026-10`

**The idea.** Every automatic review filters for what's "relevant", and that filter can leave it blind exactly where the problem is.

**Example.** A design auditor reviewed only elements with no children. The labels that needed review had a help icon inside them, so it never saw them.

**Another example.** A test went through every page always marking the first option and running each query as it came. It always passed, and it never checked that the correct answer was accepted.

**One more example.** To decide whether someone changed a text, whitespace was ignored. That left out exactly the case of the page that explained how to lay out that text with spaces and line breaks. Normalizing is also filtering. And a test run for one page "passed" without testing anything: the filter was a regular expression on test names, the page title had parentheses, which are special characters in a regular expression, so the filter matched no test and none ran.

**A fourth example.** An accessibility scan of a consent banner was scoped to an id written from memory, which belonged to the banner's heading. It reported zero issues for that heading; the buttons and the checkbox were never scanned. It came out only because, in the same script, looking up the buttons inside that selector returned an empty list. In the same session, a filter on a server log searched for the word "cron", but the scheduled-run lines print the schedule (`*/5 * * * *`): the result came back empty and almost read as "the job did not run" (lesson 1).

**A fifth example.** To find which lessons of an online course needed an explanatory animation, an agent was asked for "12 to 20 entries, by priority". It read 24 of 139 lessons in depth and the rest only by their headings, and said so in its report. The list was delivered as the analysis, and the owner had to ask why an obvious gap was missing. A second round, with no cap and nine agents that each listed the files it had read in full, found 340 concepts. In another project, six lessons were drafted in a temporary folder the validator never reads, and arrived with 5 failures it would have caught.

**Detector question.** What does my filter leave out? Write it down before you believe the result. And how many did it select? Zero is not a pass. Is what it selected the thing I meant, and did I copy the selector from the page or from memory? Did I cap a "find all" (top N, by priority)?

**Warning sign.** "It found 48 differences, I already have the list" · "the test goes through all of them" · "the filtered run passed." · "0 issues" from a scan whose selection I didn't count. · "I reviewed X of Y in depth", relayed without the Y.

**What to do.** Write down what the filter leaves out and check a sample of the excluded items by hand. And when you learn that a filter left you blind, look for the other similar filters you already wrote: a review that stripped all spaces from the code joined two words into one and rejected correct code, shortly after the same lesson had been learned from a different normalization. Before you read the verdict of a filtered test run, count what the filter selected (`--list`, or the runner's count of tests run), and filter by an id rather than by a name: a run that selected nothing has no verdict, and no verdict means "I don't know" (see lesson 44). Before you believe a scoped check, print how many elements or lines it took and one of them (its tag or its text), with the selector or the word copied from the page or from a real output line (see lesson 29). A folder is a filter too: work drafted outside the folder a validator reads was never validated, so run it there before handing it over. And so is a cap: for a sweep, ask for everything and prioritize afterwards yourself; each agent reports how many items it read in full out of the total, and partial coverage is said when the result is presented, or the rest is split across more agents. A search that found nothing in one folder says nothing about the others (lesson 1).

### 17. Code that compiles is not code that runs

`origin: field · ~opus · 2026-08`

**The idea.** A syntax checker approves code that crashes when it runs. A blank screen with everything "green" is the worst possible failure.

**Example.** A page passed the syntax check and the type check. When opened it was blank: it used a variable that only exists on the server.

**Detector question.** My test: does it run the code or only read it?

**Warning sign.** "The syntax check passes, the code is fine."

**What to do.** Have at least one test that runs the full page or program.

### 18. Checking the source is not checking what gets delivered

`origin: field · ~opus · 2026-08`

**The idea.** If you check X and the user gets Y, derived from X, there's code between the two that nobody is looking at.

**Example.** They verified that each published result was correct, but a version built from it traveled to the screen, one that used a different rule for missing data.

**Another example.** A reviewer read the source file of each page and approved it. A table that stacked into cards on mobile, and could no longer be compared, only showed up when the page was looked at.

**Detector question.** Does anyone check what reaches the screen, or only what comes out of the source?

**Warning sign.** "It comes from data that's already verified" · "the file is fine."

**What to do.** Check at the point where it reaches the person: the page as it is seen, the file they download, the message they receive (see also lesson 41). When to look at a new piece, before it is copied, is lesson 93.

### 26. What's in production can go bad too

`origin: field · ~opus · 2026-08`

**The idea.** Quality filters usually review what's new. What's already in is left alone, and its assumptions age without anyone asking again.

**Example.** A published report kept filtering by a column the source had stopped filling. It showed zero, and since it was "already validated", nobody asked again.

**Detector question.** This thing that has been running for months, has anyone re-verified its assumptions since it was published?

**Warning sign.** "We already validated that when it was published."

**What to do.** Subject what's already in use to the same tests as the new candidate, in every review.

### 28. Whoever runs it and whoever verifies it are different people

`origin: field · ~opus · 2026-08`

**The idea.** If the same person runs it and confirms it, an execution error confirms itself.

**Example.** Whoever wrote each page also took the review screenshots, and only of the steps they thought were risky. The reviewer read the source file. The steps without a screenshot were seen by no one.

**Detector question.** Besides the person who did it, who reviewed the result as the user receives it?

**Warning sign.** "I already reviewed it myself."

**What to do.** One runs it and the other checks by reading the result. "I already did it" is the sign that it can now be verified, not the verification. And whoever verifies does not look through the same channel as whoever did it (see lesson 14): if both read only the source, neither sees the screen. A reviewer who approves a statement about a tool (what it does, what it has, how it is set up) says what they looked at today: its help, its configuration or a run of it. If they didn't look, they say so, and the work stops until someone does.

### 34. Trust the symptom in a QA finding and measure the cause

`origin: field · ~opus · 2026-08` · `groups: interface-and-design`

**The idea.** A QA report is usually right about the symptom and proposes a cause that is only a hypothesis. So is the fixer's own first guess.

**Example.** A report asked to fix a chart that added up wrong, but that chart did not exist on screen: the data traveled without anything drawing it.

**Another example.** In a web app with three columns, the owner said the right panel looked cramped and asked to use the sides. Boxes and padding were removed inside the panel: its text went from 190 to 231 px wide, and the owner answered "looks the same". Their window was 1707 px wide; the page stopped at 1280 px and left about 210 px empty on each side, and the middle column was wider than its content. With a wider page on large screens and the middle column sized to its content, the text reached 511 px without shrinking any content.

**Detector question.** Can I reproduce the cause with my own measurement, or do I accept it because it sounds right? Did I measure it as the person sees it (their screen, the whole page), or only inside the piece I'm about to change?

**Warning sign.** "The report already says what the cause is." · "I'll remove some padding" · "Looks the same" after a fix.

**What to do.** Measure before and after the fix. A fix that only partly improves the symptom is not closed yet. A person's complaint that comes with its cause ("why do I see X? it changed") is the same: read the record before acting on the cause (see lesson 38). When someone says something looks cramped or asks for more space, measure their window, the page margins and each column before touching anything, take the space from what is left over, and give the before and after numbers (see lesson 87).

### 55. Green on your machine is one machine's verdict

`origin: field · claude-opus-5-5 · 2026-10`

**The idea.** A check that passed where I ran it says the work holds on that machine: its system, its speed, its clock, its time zone, its file names. Where the work will really run (another system, a server, CI, the user's computer), any of those can differ, and the same check can fail there while it still passes here.

**Example.** A summary's test passed on the developer's Windows machine and was pushed, six commits in a row. On the Linux CI runners it failed every time: the machines were fast enough to log an entry in the same millisecond as the mark the test had just written, so "after the mark" left it out. The local verdict was read every time; the other machines' verdict sat in an email until the user found it.

**Another example.** A site built fine in the folder where the work happened and failed in the folder it was deployed from, with an error about a web font. The first folder had a compiler cache from days before and never fetched the font again; the other built from scratch and hit a compiler bug. It looked like "the other folder is misconfigured".

**Detector question.** Where will this really run, and did my check run there, or only here? If a verdict from there exists (CI, a staging server, the user's device), did I read it before saying it works? Did it run from scratch, without my cache, as the deploy runs it?

**Warning sign.** "It works on my machine", or a push followed by the next task while CI is still running or red. Anything that depends on time, order, speed, file name case, path separators, line endings, locale or time zone. The same commit passes in one folder and fails in another.

**What to do.** Name the machines the work runs on and get a verdict from each: read CI to its end after a push (each job, not the first green), run on the server or a copy of it, or ask for the user's result. A failure on one of them is real even if it never shows here: reproduce it here by forcing the difference (a fixed date, a fast clock, a case-sensitive path) before fixing it, and fix the assumption, not the machine. A build from scratch is one of those machines: before saying the build works, run it without the cache (in a copy of the folder, move the cache aside; never delete someone else's).

### 71. An average score lets through the one error that matters

`origin: field · claude-opus-5-5 · 2026-10`

**The idea.** A check that scores the whole output with one average (similarity %, share of correct words, share of matching rows) can approve an output that is wrong in exactly the item that mattered. When almost everything is right, the average stays high even if the key part is wrong.

**Example.** Each phrase of a synthetic-voice narration was accepted by transcribing the audio and requiring at least 90 % similarity with the script. A test phrase contained a spreadsheet function name in capitals. The voice mispronounced it in both takes, and both passed at 93 % because the other fourteen words were right. The user caught it by listening. By the same arithmetic, a phrase with its last word cut off would pass too; that case was not tried.

**Detector question.** Does my check fold everything into one number? Did I try it on an output where only the key item is wrong (one term, the last word, one number) and see it rejected?

**Warning sign.** "It passed at 93 %, it's fine" · "a 90 % threshold already leaves room for small errors".

**What to do.** Before trusting the threshold, build the one-error case in the place that matters and see whether it is rejected (lesson 13). If it is not, check separately what cannot fail: rare terms, numbers, the ending. And if the input contains something the tool cannot handle (acronyms, formulas, symbols), convert or reject it before generating.

### 72. A judge who has seen its own earlier verdicts is no longer independent

`origin: field · claude-opus-5-5 · 2026-10`

**The idea.** To compare two versions of something, an evaluator grades the new one. If it is the same evaluator that graded the previous one and still has it in mind (a person with their notes, an agent resumed with its history), its verdict can anchor on what it already said: confirm its own scores, or see "improvements" where it expected them. Resuming it also loads its whole history, which costs.

**Example.** For each version of an assistant, the same judge agent was resumed with "grade the new one like the previous one". Its context grew to about 450 thousand tokens, and each new verdict was read against its own earlier ones. An independent reviewer pointed it out: the rubric and the criteria must be the same, but not the judge.

**Detector question.** Does whoever grades this version already know their own grades for the previous one? Does the comparison depend on their memory, or on a written rubric any new judge can apply?

**Warning sign.** "I'll resume the same judge so it stays consistent".

**What to do.** Write the rubric and the criteria in a file, and for each version use a new judge with a short brief that points to that file. Consistency comes from the rubric, not from the judge's memory. When a version matters a lot, have two new judges grade it and compare where they differ. Keeping whoever did the work apart from whoever checks it is lesson 28.

### 74. If the score comes from the same cases you tuned on, it measures how well you memorized them

`origin: field · claude-opus-5-5 · 2026-10` · `groups: numbers-and-data`

**The idea.** When you tune something (a prompt, rules, thresholds) by looking at the mistakes in some cases and then measure it on those same cases, the score goes up even if nothing general was learned. If you also paste lines from those cases into the instructions as examples, the exam already carries its answers.

**Example.** An LLM assistant was tuned over six versions looking at only two practice conversations, and reached 92.5%. Its instructions carried, as examples, four lines taken from those same conversations. On a conversation it had never seen, it scored 64%. With a set of ten, four held out only for measuring, the next version went up on the tuning cases (62% to 67%) and did not go up on the held-out ones (64.8% to 60.2%, on four conversations).

**Another example.** An agent fixed the pattern rules that grade learners' free-text answers in two lessons, then wrote 40 "blind" control sentences: all 40 passed, and it admitted it already knew the rules. A second agent read only what the learner sees, wrote down what it expected before opening the rules, and wrote 48 sentences: 3 were wrong sentences the rules accepted as correct.

**Detector question.** Does this score come from cases I also used to decide the change, or that live inside the instructions as examples? Are there held-out cases nobody looked at while tuning, written by someone who did not tune?

**Warning sign.** "It's up to 92%", measured on the usual cases · "I'll add this case as an example so it gets it right" · "All passed without adjustment", said by whoever just adjusted.

**What to do.** From the start, split cases for tuning and cases only for measuring, with variety. Changes come only from the first set and stay only if the score on the second set goes up. No example in the instructions comes from a case in the set; examples are invented. Every look at the held-out cases spends them a little: after several looks, build new ones. Choosing one setting on its extreme samples is lesson 67; an exercise that carries its own answer, EDU-2. The held-out cases are written by someone who did not tune, who writes down the expected result of each before seeing the checker; if there is nobody else, put time and another task in between, and say so when reporting (see lesson 28).

### 87. One case of the set does not speak for the set

`origin: field · claude-opus-5-5 · 2026-12`

**The idea.** When what the user sees depends on an attribute of theirs (country, language, browser, currency), testing one value only proves that value. A provider can cover some values and silently leave others out.

**Example.** To learn whether buyers from a region would see the checkout in their local currency, one country was tried and showed its local currency. The person asked why only that one. Trying all 18 countries showed that three still saw the seller's home currency: the payment provider does not convert to theirs. They had to be charged in US dollars instead.

**Detector question.** Which attribute of the user does this result depend on? Did I try every value my users bring, or one and assume the rest? Which ones might the provider not cover?

**Warning sign.** "It works for X, so it works for everyone."

**What to do.** List the values your users bring, try each one (or one per group the provider treats differently), and show the result as a table, value by value. The same check across machines is lesson 55, across keyboard layouts lesson 57; a setting chosen on one sample is lesson 67.

### 91. Run the reviewer's checklist before you call the reviewer

`origin: field · claude-opus-5-5 · 2026-12` · `groups: writing-and-docs`

**The idea.** When an expensive reviewer always applies the same checklist and half of it can be counted (the longest option, a word only the right answer has, an unclosed bold, an example that repeats another answer), a script runs that half before the reviewer is called.

**Example.** One review round of a six-lesson module used 15 agents and about 2.6 million tokens. Most must-fix findings were already on the reviewer's fixed checklist: a correct option 20 % longer than the rest, a turn's example identical to a later answer, a broken bold marker. A 100-line script calibrated on those versions catches the three errors and lets their fixes pass.

**Detector question.** Of what the reviewer will look for, what can a script find first? Did I run it on what I hand over, in the folder where it will live?

**Warning sign.** "The review will catch that" · a draft that never met the validator because "it isn't in place yet".

**What to do.** Turn each countable item of the reviewer's checklist into a script, calibrate it on real versions that had the error and on their fixes, and make whoever writes and whoever fixes run it down to 0 findings before handing over. Have it print how many items it checked and fail on zero. Calibrating a check on the real error is lesson 13; a folder the validator doesn't read is lesson 16.

### 93. A new piece is seen working at its first use, before it is copied to a second place

`origin: field · claude-opus-5-5 · 2026-12` · `groups: interface-and-design`

**The idea.** A new piece (a control, a widget, a template) that is copied into many places before anyone has seen it working turns every fix into work in every place: each correction touches all the copies and forces a retest of all of them. Seeing it once, at its first use, the way its reader gets it and in its success and failure states, costs one review; seeing it at the end costs a full round.

**Example.** In one night seventeen new interactive widgets were built and spread across a whole product. They passed the linter and the tests, but nobody had looked at them; a screenshot review was planned for the end, all together. That review found twenty-one problems: tables that lost their headers on a phone, a "Done" message shown after losing, the green that marks a right answer used to color an ordinary data series, a scatter plot going up while its text said it went down. Fixing them touched eighty pages and required one more full test run.

**Detector question.** This new piece that will be reused: did someone see it the way its reader gets it (every view, succeeding and failing) at its first use, before it went into a second place?

**Warning sign.** Several new pieces that "pass the tests" and nobody has seen · the visual review planned "at the end, all together" · a screenshot that only shows the success state.

**What to do.** At the first place a new piece is used, capture it in every view its reader has (screen sizes, clients, themes) and in its failure state (see lesson 45), and have someone other than its author review it (see lesson 28). Only then copy it to a second place. Whatever repeats in that review becomes a rule of the piece or a check calibrated on it (see lesson 13). Checking where it reaches the person is lesson 18; checking in the format the reader sees, lesson 41; using it as its user does, against what it is for, lesson 95.

### 95. A piece that works is not yet a piece its user understands: use it as they do

`origin: field · claude-opus-5-5 · 2026-12` · `groups: interface-and-design`

**The idea.** Seeing a new piece work (green tests, screenshots without overflow, no accessibility findings) does not tell you whether its user knows what to do, whether the choice it asks for means anything, or whether it can be won without the skill. Only using it as its user does, against criteria written down beforehand, tells you that; and what you find goes to the owner before they discover it themselves.

**Example.** About forty interactive exercises in a course passed their tests and had their screenshots checked for defects. The owner played them all: nearly all were text on text, one asked the learner to pick abstract labels and the result explained nothing, and ten could be won without the skill (any text was accepted, the matching pair always sat opposite, a slider went to the limit the instructions named). The owner asked why nobody had said so.

**Detector question.** Did I use this piece as its user does, failing on purpose and succeeding, against a written list of what it is for, and did I tell the owner what I found? Or did only the tests and the screenshots run?

**Warning sign.** "Tests pass and the screenshots look fine" as the only report on pieces the owner has not used yet.

**What to do.** Before shipping a piece the user operates, write with the owner what it is for (what to do is clear at once, it shows where to look, every action gets an answer, the choice matters, it can't be won without the skill) and use it against that list, as its user would. Hand the owner a piece-by-piece diagnosis with a verdict and the screenshot. Whatever on the list can be counted becomes an automatic check. When to look is lesson 93; one property reviewed is lesson 19; seeing it as the reader does, lesson 41; won without the skill, lessons EDU-1, EDU-2 and EDU-4.

### EDU-1. If the answer comes out the same without the skill, the exercise doesn't measure it

`origin: field · ~opus · 2026-10` · `packages: education` · `seen: claude-opus-5-5 2026-10, claude-opus-5-5 2026-12`

**The idea.** An exercise checks a skill only if someone who skips that skill gets a different result. If the starting point, an example or a shortcut already produces the right answer, the exercise passes everyone. It is lesson 13 for exercises: a check is worth something only once you have seen it reject the mistake.

**Example.** A practice asked for the largest purchase of the summer, using a date filter. The largest purchase of the whole table was also from the summer: without the filter the number was the same, and the exercise accepted it. Another practice required the code to contain an `=`; it passed with the result typed by hand, `total = 1945`. The check looked at the letter, not the skill.

**Another example.** A practice done in a spreadsheet asked learners to set the region, import a CSV and type back how many units of one product it had. The count was a whole number stored in the file: a plain text editor showed it with no import and no region set. It was replaced by units times a price with a decimal point, which only gives the expected number when the sheet reads that decimal correctly. In the same course, an exercise to sort files by their extension could be solved from the file names alone.

**One more example.** In a course with drawn interfaces (a browser, a mail inbox, a spreadsheet), the exercises checked only the final state, and other routes reached it. Closing the lesson and staying on the other tab passed "switch tabs"; reopening some other tab passed "reopen the lesson"; deleting the cell and dragging the fill handle passed "copy the formula". And a counter counted a fake email twice when it was reported and then deleted.

**A fourth example.** In a mini-game where learners build English questions from a request in their own language, all four "habit" requests used the word for "usually" and all four "right now" requests used the word for "now". The rule "usually → does, now → is" won every round without telling a habit from an action happening now. A reviewer caught it; the random-guess test did not, because it measured the order of the tiles, not this strategy.

**A fifth example.** In a demo of an "up, down or the same?" exercise, each wrong arrow went grey and the rest stayed active. The owner pressed one, then another, and said anyone would find the right one by pressing everything. Four exercises already published (a multiple-choice chat, an elimination puzzle, sorting into piles, dropping into boxes) worked the same way, and a reviewer of the demo had not flagged it.

**Detector question.** What result does someone get who skips what I teach, who submits it untouched, or who taps every option in turn? Is it different from the right one? Did I pick a case where both calculations happen to match (the first group, the first step, the total)? Does one word in the prompt give it away?

**Warning sign.** "With the right answer it gives the number, so it works." · "They'll do the setup anyway." · "The prompt's cue makes it clear." · A wrong option that greys out and leaves the others active · an error count only the system keeps.

**What to do.** Solve every exercise three times: untouched, with the most likely mistake, and correctly. Only the third may pass. Then run the same list of shortcuts on every exercise: the number typed by hand, the starting code with the answer added at the end, the symptom fixed by hand instead of the cause, the required word used empty, and a run with memory left over from an earlier attempt. Keep any tolerance smaller than the distance between the answer and the most likely mistake, and write three correct forms a learner would use, so the check doesn't reject what is right. When the practice happens in another tool and only a typed number comes back, ask for one that only appears after the taught step (a calculation the setup affects), not a value stored in the file, and add "the setup skipped" to the shortcuts. In a sorting exercise, keep everything equal except the feature being taught. In a drawn interface, check the route, not only the end state: the taught action has to happen, so closing the lesson's tab must not count as switching tabs. And count each item once, whatever happens to it afterwards. Add "a rule that reads only the cue word" to the shortcuts: each answer type gets at least one prompt without its usual cue, with the meaning said another way, and a test fails if every prompt of one type shares a cue again (counting a pattern across the whole set is lesson EDU-4). Add "every option pressed in turn" too: where the exercise measures, the learner chooses, confirms and gets one attempt for each question; on a miss, show what happened next to what they chose, with the why, and move on, ending with "N of M right" (what that feedback says is lesson EDU-5). A test checks that after confirming, the other options can no longer be pressed, seen failing on the old component.

### EDU-4. If you can guess the right option by its place, its length or its look, the quiz measures guessing

`origin: field · ~opus · 2026-10` · `packages: education` · `seen: claude-opus-5-5 2026-10`

**The idea.** Each question can be fine on its own and the set still give the answer away: the right option is always second, always the longest, always the middle-sized one, or the only one with a button. Learners notice patterns faster than authors do.

**Example.** In one module's closing quiz the right answer was the second option in six of seven questions. Across a course, the right option was the longest in 55 % of questions, when chance with three options is one in three. After the length was balanced by hand, the right option ended up as the shortest in six of seven questions of one lesson, and as the middle one in every question of three lessons in a row.

**Another example.** In a drawn mail inbox, only the fake emails had a report button, so learners reported them without reading the sender. In a "tap the right screenshot" question, the right screenshot was the only one with content: the other two were blocks of color.

**One more example.** In a beginner language lesson, learners put pieces in order: `Thank you,` · `Name.` · `You're` · `in.`. The only capital went first and the only period last, so the order could be built without reading a word; the same sentence had also appeared word for word earlier in the lesson (lesson EDU-2). The pieces became lowercase, without punctuation, around the learner's own name.

**Detector question.** If I read only the position, the length and the look of the options, without the text, do I guess the right one more than once in three? In an ordering exercise, do capitals or punctuation give the order away?

**Warning sign.** "I checked each question, they're all correct."

**What to do.** Shuffle the options when they are shown, with an order that doesn't come from where the right one was written. Measure longest, shortest and middle per file, and pool small files per module, so a few questions don't hide the pattern. Read the count against what you asked for: a balancing pass can move the giveaway instead of removing it. Give every option the same controls (every email has a link and a button), and draw the wrong options as believably as the right one. The pieces of an ordering exercise go in lowercase without punctuation, for a combination not written earlier in the lesson.
