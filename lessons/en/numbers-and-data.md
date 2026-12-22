# Numbers and data

What applies when you calculate, measure, or display a number: dashboards, reports, models, metrics.

### 1. "I couldn't read it" is not "there's nothing"

`origin: field · ~opus · 2026-08` · `groups: tests-and-checks, console-and-tools, writing-and-docs` · `seen: claude-opus-5-5 2026-10`

**The idea.** Every data point has three states: I have it, there really was nothing, and I don't know. The last two get drawn the same way on a chart, as a zero, and they mean the opposite.

**Example.** A query fails because of an expired permission, and the dashboard shows "0 sales" for the region. Nobody questions it: a zero looks like data.

**Another example.** An AI evaluator of practice sales calls said the person had invented a past customer's story, and listed "fills gaps with proof that doesn't exist" among their habits. The customer was real; the story just wasn't in the manual the evaluator read. Later another AI judge flagged as invented a figure that was in the person's own profile file, which it never opened. Both times the person had to correct it: "not in my reference" had been graded as "false".

**One more example.** To redraw an app's upload dialog for a tutorial video, one frame of the user's screen recording was checked. It showed a list of recent files, so the script said "there is no Browse button". One second later, after a tab was clicked, the button appeared. The agent drawing the scenes found it; otherwise the video would have taught a path that doesn't exist.

**A fourth example.** A loop counted the files each branch changed with `git diff --name-only <base> $branch`. One branch had the same name as a folder; git stopped with "ambiguous argument: both revision and filename", nobody read the error, and the count said "0 files" for a branch with recent work. Written as `refs/heads/$branch --`, it gave 17.

**A fifth example.** A review quoted a "coming soon" notice. Only the lesson texts were searched, with zero matches, and the owner was told the reviewer had seen an old version. The sentence is written by the video component when a file is missing: the reviewer had seen exactly the live version.

**Detector question.** Could the number I'm about to show, or the "everything's fine" I'm about to believe, come from a query that failed, an empty table, a denied permission, or an output I didn't read in full (see lesson 44)? And is what I call false or absent only missing from the source, or the moment, I read?

**Warning sign.** "If it fails, I'll just set it to zero and move on." · "It's not in the manual, so it was made up." · "It doesn't exist," from one screenshot · "0 files changed" on a branch with recent commits. · "It's not in the content, so they saw an old version."

**What to do.** If the read fails, show the error on the card itself, not a gap or a zero. And a counter that says "0 problems" is only trustworthy if it first found a problem you planted on purpose. A judge's instructions list every source that counts and say what to do with a fact found in none of them: mark it "unverified" and ask, never grade it as false. A fact the person confirms goes into the reference right away. Marking what you don't know when you write is lesson 38. Before saying something isn't there, look at the whole sequence around that moment (frames every half second, the full log, the page after it loads); if you can't, write "I didn't see it at second 30", not "it doesn't exist" (see lesson 27). In a loop of commands, check the exit code of every call, not only the last, and confirm a 0 another way before trusting it; a name that can mean two things gets the key only the right one has (lesson 2: for git, `refs/heads/<branch>` and `--`). A sentence someone quotes that a search does not find is searched in everything that builds what they saw, code and components included, or seen on the live page, before saying they saw another version (see lesson 16).

### 2. Two things with the same name are not the same thing

`origin: field · ~opus · 2026-08` · `groups: writing-and-docs, interface-and-design` · `seen: claude-opus-5-5 2026-10, claude-opus-5-5 2026-11`

**The idea.** "Active customer," "date," "the boss," "the threshold": the same word often hides two definitions. When two reports don't match, it's almost always this.

**Example.** "Date" can be the event date, the load date, or the partition date. Or "the boss": the person's current boss, or the boss they had when the thing you're measuring happened.

**Another example.** One campaign table had the spend for the whole company, but the revenue came from a sample of one purchase in every hundred. Both columns were labeled "pesos," and the return came out negative for every campaign.

**One more example.** The cost of some sub-agents was taken from a token count in each one's summary, and it came out far too low: that count left out part of the usage. Adding up the usage of every response in their transcripts gave the real cost. And a log said a guard had left "23 lines" when it had left 19 blocks.

**A fourth example.** A script that publishes a note first looked for one already published with the same title, and if it found one, marked the note as sent and deleted its draft. Two people can write the same title: someone else's note would have taken the place of this one, and the draft would have been lost. The author, not the title, says whose it is.

**A fifth example.** Six lesson scripts said "the portal shuffles the order of the options". It was true for the quiz, not for the sorting exercise, which shows its cards in the order written, grouped by answer, so they could be guessed by position. And the ordering exercise takes the written order as the answer: blocks copied scrambled from the script left a learner who built the sentence right unable to finish. A reviewer who read each component's code found both.

**A sixth example.** A cohort was split into two weekly sessions, Wednesday and Saturday. The landing page, the option cards and the sign-up form said "Starts Monday the 14th", the day the first module unlocks, plus each session's time, but nowhere "first session: Wednesday 16 / Saturday 19". The owner had to point it out.

**Detector question.** Is there a rule that's true for one of the two things and false for the other? And if I combine two figures, do they come from the same universe, scale and period? When "the system" does something: in which component, and in its siblings? Is the date shown the one they plan around?

**Warning sign.** "It's the same date" · "the view already filters it" · "they're both in pesos." · "The portal shuffles it." · "The start date is already on the page."

**What to do.** Give each variant a different name in the code and on the screen, even if it's ugly. And before dividing or subtracting two figures from different sources, write down where each one comes from: if a result comes out the same in every case (they all lose, they all win), suspect the scale before the business. When a figure comes from a field or a count, read how it is computed (its documentation or its code) and write the unit next to the number: "19 blocks", not "23 lines". When a name is what matches two records (a title, a label), add a key only the right one can have, such as its author or its id, before acting on the match. To get the figure a second way, see lesson 12. A sentence about what "the system" does names the component, checked in its code ("the quiz shuffles; sorting does not"; see lesson 38). Where a person picks among options, each option shows the date the person plans around (its first session, not the course start), taken from the schedule the system runs on, in every place that offers it (see lesson 8). When someone asks why they see a date, read its record before changing it (see lesson 38).

### 3. The current period is always incomplete

`origin: field · ~opus · 2026-08`

**The idea.** A month that hasn't finished always looks worse than a closed one. It's not a trend: it's the calendar.

**Example.** The sales curve "drops" at the last point, which is the month that's only halfway done.

**Detector question.** Does this calculation include a period that hasn't ended yet?

**Warning sign.** "You can already see the trend."

**What to do.** Cut the indicators at the last closed period, or mark the partial period on screen. And keep the two clocks apart: group-level numbers use closed months; named individuals use the current day.

### 4. A field the source overwrites is not history

`origin: field · ~opus · 2026-08`

**The idea.** Many systems store only today's value. If you build a "historical" variable on top of that field, you're measuring the present and dressing it up as the past.

**Example.** The system stores only each person's latest boss. For people who have left, that boss is frozen in place, so "turnover of each boss's team" ends up measuring "this team no longer exists."

**Detector question.** Does this field keep its previous value when it changes, or does it replace it?

**Warning sign.** "The column's right there, I'll just use it."

**What to do.** Ask the source whether the data is a snapshot or a history before using it to look backward.

### 5. A perfect result is a warning, not a win

`origin: field · ~opus · 2026-08`

**The idea.** If a single variable separates the people who left from the people who stayed with almost no errors, it most likely has the outcome itself hidden inside it.

**Example.** A model suddenly gets much better. It turns out one variable is 1 for everyone who left and 0 for everyone who stayed, because the source fills it in differently for each group. Another variant: the model learns in which year something happened, not who it happened to.

**Detector question.** Could my quality measure be going up because the model is guessing when something happened instead of who it happened to?

**Warning sign.** "It came out almost perfect!" · "let's just adjust for year and move on."

**What to do.** Test forward: train on the past and evaluate on a later period. And before adjusting for something, ask whether that something is what decides the result you want to predict.

### 12. Running the query doesn't prove the number is right

`origin: field · ~opus · 2026-08` · `groups: tests-and-checks, writing-and-docs` · `seen: claude-opus-5-5 2026-11`

**The idea.** "It didn't error" is not "it's correct." Compare against something independent of your own calculation.

**Example.** A multiple-choice question claimed that comparing a number with a quoted text string throws an error. In some other engines it does; in the one people actually used, the query ran and returned rows.

**Another example.** One text correctly explained that a named block only lives inside its own query, but its own example assumed three separate queries shared it. When run, the second query threw an error: the table didn't exist.

**One more example.** Every example on one page was run, and three sentences still turned out false: the explanation of an option, written at the end, described what a line does that nobody had run; a rule for reading errors ("if it says this, then that's missing") was contradicted by another step on the same page; and the introduction said a function "returns a result" when it doesn't.

**A fourth example.** In one module of a language course, five rules of thumb given to learners, written from memory, failed on nearby cases: "did you hear an *n* at the end?" told *thirteen* from *thirty*, but *seventy-one* also ends in *n*; "a syllable is added with *-es*" fails on *nurses*, written with *-s*. Reviewers found them, not the author.

**Detector question.** What outside my own code am I going to check this result against? And for anything the text says the system does, whether in an example, a rule, or the explanation of an option, did I run it on the real engine? And a rule of thumb I give a learner: on which nearby cases did I try it?

**Warning sign.** "It runs on my machine" · "it didn't error" · "that's how it works, I just explained it." · "The safest cue is…"

**What to do.** Reconcile against a known figure, the source system, or the previous period. Test in the real environment: with its permissions, its libraries, and the copy of the code that actually runs. Every claim about how the system behaves gets run once before you write it down, including the one that shows up in passing in an example or gets written last. If the claim is a general rule ("only," "always," "never"), find the case that would break it and run that too: "converting to an integer only reads integers" was checked with a text string that had decimals, and it turned out false for a number with decimals. When you state a fraction ("five in six"), name the whole it's a fraction of; and a made-up scenario gets checked too: the size, the difference, and the p-value have to be consistent with each other. A rule of thumb given to a learner is a check they will run alone: under it, write three nearby cases you did not use to design it and apply the rule to each (see lesson 13).

### 36. Measure before you write

`origin: field · ~opus · 2026-08` · `groups: writing-and-docs` · `seen: claude-opus-5-5 2026-10`

**The idea.** Every figure in a document comes from a measurement with a date and a source, not from memory or from an earlier version of the document.

**Example.** An explanation said a bug made you lose "almost one in five" tickets. When measured, it was more than one in five: the sentence came from mental math, not from the data.

**Another example.** One text said a group of cohorts "was above 50 %"; five of the twelve were below. In another, the illustration showed a hand-done calculation that didn't add up: the percentage times the total didn't give the number drawn.

**A third example: the scope, not the figure.** In a course written from a research file with cited sources, every number was right and the sentences around them were not: "the documentation of two systems describes three mechanisms" when it documented one; "no article forbids it" after reading two; a survey that asked "what do you do to improve your chances when you apply?" retold as "adapts their resume to every job"; "nobody has measured it" and "there is no study" when the research only had not found one; "the guides agree" with no guide among the sources. Each was written next to its source; reviewers caught them one by one.

**A fourth example: what the source says against it.** A README paragraph gave a test's favorable result, every number right, while the results file it linked to said that on the totals there was no difference. The same day the paragraph was moved to the top of the page and its numbers went into images for a post, each time without rereading the file. An outside reviewer opened it and called the headline an oversell of its own null result.

**A fifth example: a figure from somewhere else.** In a course, "the sum is in the thousands" was copied from a twin lesson that used another table; on this lesson's table it was false. A voice-generation cost was given as the number of credits times one price per credit, when each generation had been billed at its own rate. And in a course, a made-up learner retold her final project with figures that did not come from that project's data: whoever did the project would see numbers that aren't theirs.

**Detector question.** What data and what date did this number, or this comparison ("more than a thousand," "over half," "almost all"), come from? Does the sentence around a sourced figure say more than the source: wider ("all", "none", "only", "the law"), more certain, or about evidence I didn't look for ("nobody has measured", "the guides agree")? Does it drop what the source says against it?

**Warning sign.** "It's the figure we already had" · "it comes out about that" · "you can see they all pass" · "that's what the source says, more or less." · A claim moved somewhere more visible (the top of a page, a chart, a post) without being reread against its source.

**What to do.** Before writing a figure, measure it again and note next to it what data and what date it came from. Quantity words ("almost," "more than," "most") are numbers in disguise: measure them the same way. And if an image has calculations in it, have the same script that draws it do the math. Next to a sourced claim, copy the source's scope too: who measured it, over what population, when, and for a survey the question that was asked; an absolute word the source doesn't have goes. What you didn't find is said as yours ("we found no study"), and a recommendation with no source is signed ("we recommend"). A figure copied from a twin text, or told by a made-up character, is measured again on this text's own data; a cost is added up from each item's own record, not from one rate for every item. A search capped at "the main ones" and presented as complete is lesson 16.

### 50. If two explanations predict the same thing, your example doesn't choose between them

`origin: field · ~opus · 2026-10` · `groups: writing-and-docs, tests-and-checks` · `seen: claude-opus-5-5 2026-10`

**The idea.** An example confirms your explanation only if the rival explanation would give a different result. If both predict the same, the example lets you believe whichever came to mind first.

**Example.** A lesson compared raising a funnel's first step by five points against raising its last step. The first won, and the text said: "they're worth more where there are more visits". But the first step was also the one that converted least, and that was the cause; in a funnel where the first step converts better, the last one wins despite having fewer visits. In another project, a page was blamed for loading in 2.7 s; a test that requested pages one by one passed even without the fix, because the real cause was forty requests at once.

**Another example.** A generated demo video said "it worked because you trimmed first", but none of the cells in its sample sheet had extra spaces: without trimming, the replace gave the same result. A reviewer flagged it. A cell with a trailing space, which only matches after trimming, made the data show the cause, and an assert in the script that builds the demo now fails if it stops showing it.

**One more example.** An AI assistant's turn took 16 seconds at the start of a call and 55 at the end. It was blamed on the conversation, sent whole every turn, which grows; the message was cut in half and the time did not move. Over the same call the machine's load had grown too: a heavy benchmark was using its processor. A later run with another model and a quieter machine took a steady 21 seconds, but it changed two things at once, so it still does not say which one was the cause.

**Detector question.** What other explanation would give this same result? Does my example rule it out? If the step I credit is skipped, does the result change? Before fixing a cause that grows over time: what else grows over the same time?

**Warning sign.** "The numbers confirm it."

**What to do.** Before teaching or reporting why something happens, write the rival explanation and build a case where the two predict differently. Compare parts of the same size, try another example size, and measure a general claim on simulated data before writing it. If you can't separate them, say that the example is compatible with both. When code builds the example (a demo, a sample dataset), leave an assert in it that fails if the rival would give the same result. Before fixing, measure with only the suspected variable changed (the same message, long and short, on the machine in the same state), note what else was running, and measure again after the fix (lesson 34).

### 75. A saving measured in a unit that isn't the one you pay can be close to zero

`origin: field · claude-opus-5-5 · 2026-10`

**The idea.** When you work out how much a change saves, the number comes in whatever unit you have at hand: tokens, requests, rows, minutes. But the bill is in another unit, with discounts, caches and fixed costs. Measured in the wrong unit, a big saving can be small, or even a cost once you count what the alternative costs.

**Example.** An analysis of a long session with an AI assistant concluded: "starting a new session past 200 thousand tokens would save 76%". It priced every token the same, but 98.7% of them were cache reads, which the price list charges at about a tenth. A new session also has to rebuild the cache and re-read files. The number was relayed without checking; an independent reviewer corrected it. The real saving, in money, was not measured.

**Detector question.** In what unit is this actually paid, and is my number in that unit? Did I subtract what the alternative costs?

**Warning sign.** "Saves 76% of the tokens" (or requests, or rows) without saying how much in money or in the limit that matters.

**What to do.** Convert the saving to the unit that is paid (money, the plan's limit, the person's time), with its discounts and caches, and subtract the cost of the alternative. If you can't convert it, say so: "in tokens; cost not measured". Adding a cost from each item's own price is lesson 36; two figures on different scales, lesson 2.

### AI-3. A fine-tuned model also learns the edges and the background of its examples

`origin: field · claude-opus-5-5 · 2026-10` · `groups: scripts-and-files` · `packages: ai`

**The idea.** A model trained on examples copies everything those examples have in common, not only what you meant to teach. If every clip ends abruptly or carries the same background noise, the model generates abrupt endings and that noise.

**Example.** To clone a voice, training clips were cut 0.1 s after the last word, and the source recordings had room noise around −48 dB. The fine-tuned model ended every phrase on its last syllable (−23 dB at the final sample) and put that noise into every phrase, even with a clean reference voice. The user heard it ("it stops dry"); the automatic transcription check said the text was complete, so it missed it (a review of one dimension, lesson 19).

**Detector question.** Besides what I want to teach, what do almost all my examples share: how they start and end, their background, their format? Do I want the model to produce that too?

**Warning sign.** "The text matches, so the dataset is fine" · "the noise is faint, the model learns the voice, not the room".

**What to do.** Measure in the dataset the same properties you will demand from the output (for audio: the level at the end of each clip, the noise floor, the tail length) and enforce them as filters before training. If the output has a defect that is not in the code, look for it in the data first.
