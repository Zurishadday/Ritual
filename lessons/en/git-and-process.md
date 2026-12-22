# Git and process

What applies when you save, close, hand off, or coordinate: commits, states, pending items, parallel work.

### 8. List the consumers, don't remember them

`origin: field · ~opus · 2026-08` · `groups: interface-and-design` · `seen: ~opus 2026-10`

**The idea.** When you change a piece of data that others read by its name, the list of who reads it has to be written down. Memory always leaves one out.

**Example.** The labels on three screens were updated after a model changed. The fourth, which nobody remembered, kept offering options from the previous model.

**Another example.** When writing a chapter, it was stated from memory that the reader already knew three functions from an earlier chapter. A search showed that the chapter taught only one, and that another chapter had already explained the topic presented as new.

**One more example.** A change was saved with the list of files written from memory, and one was left out: the one that made the new thing work. The list of pending changes, reviewed afterward, showed it. Another time, a commit said a copy of some files was "up to date" while three of them were missing; another reviewer found it.

**A fourth example.** A whole conversation was about a site's home page. A screenshot of a list of program blocks arrived with "improve this". Searching the list's text found only the file of a past event's page: the home page did not contain the text, it imported the list from that file. The event page was changed and published, and the home page stayed as it was. The person: "this was for the home page; that event is long over". A search for who imported the list would have shown the home page at once.

**Detector question.** Where did I get the list of who uses this: from a search or from memory? A text the person points at: which screens show it, and which one are we talking about?

**Warning sign.** "I already covered the three places where it's used" · "they already saw that" · "I already added everything." · A search that finds the text in one file, and it is not the screen of the conversation.

**What to do.** Keep a written map of impacts by type of change. Go through it in full, saying "changes" or "doesn't apply because…", and if the change creates a new consumer, add it in the same change. Before citing a source, copy the sentence you're asserting from that source: what someone says another person did or saw also needs to be checked. Before writing that a copy is "complete" or "up to date", diff the list of what it should have against the list of what it has. When the person points at something ("this", a screenshot), the screens that import its text are its readers: search who uses the text, not only where it is written, open the screen the conversation is about and see the element there before changing it, and ask if two fit (see lessons 41 and 38).

### 9. One state lives in several records: move them together

`origin: field · ~opus · 2026-08` · `groups: interface-and-design, console-and-tools` · `seen: claude-opus-5-5 2026-10`

**The idea.** Closing a pending item usually involves three places: the pending-items list, the test that watches it, and the document that describes it. If you move one, the others contradict it.

**Example.** A pending item was marked closed in the list, but the test watching it was still marked "expected to fail" and the document still described it as open. Three places, three versions.

**Another example.** A text box was filled by voice dictation, which kept the text in a separate variable, and the send button sent that variable. The person deleted the first half by hand while still dictating, and the whole text was sent, deleted part included. Later, sending cleared the box but not the variable, so the next dictation started with the previous message.

**One more example.** A question box asked whether to publish a text, and showed the saved draft as its preview. The script that published built its own body from that draft: a prefix on the title, fields the draft didn't have. The person would have said yes to a text that was not the one that went out; a reviewer caught it before the first use, and the preview now comes from the same function that publishes.

**A fourth example.** To store three API keys, a person was given only the command for the staging environment. The keys landed only there, and they had to go back to the provider's page to copy them again for production.

**Detector question.** What other places assert this state? Name them before saving. And what I send or save: does it come from the copy the person sees, or from one kept on the side? A value the person hands me: how many places does it go to?

**Warning sign.** "I'll update the other side later." · "The variable already has the text, I'll send that." · "Staging first, production later."

**What to do.** The unit of work is the complete set, in the same change. What gets sent or saved comes from what the person sees, and every send or reset clears every copy at once, in one line of code. A value that goes to several environments gets every environment's command together, while the person has the value in view.

### 30. Explain before acting, and wait for the yes

`origin: field · ~opus · 2026-08` · `seen: claude-opus-5-5 2026-10`

**The idea.** Moving fast in the wrong direction is not progress.

**Example.** The folder structure of an entire project was reorganized without notice. The change was correct in itself and was fully undone, because another person had already decided that structure for reasons that weren't in the code.

**Another example.** A person was asked to choose between turning an automatic check off by default and keeping it on. The question gave only the gains, and called the check by its name in the code. They said yes; it was done and published. Then they asked what it would hurt, and four more explanations went by before they could say what had been turned off.

**Detector question.** Is this block big, hard to undo, or does it change something another person already decided? If yes, explain and wait. If not, say what you'll do and go ahead: asking permission for every step also has a cost. When I ask for a yes: did I say, in their words, what could go wrong?

**Warning sign.** "I already know what they want." · "Option 1 (recommended)" with only its upsides.

**What to do.** Before each large block of work, explain in plain language what you'll do and why, and wait for confirmation. When you offer options, give each one a line on what could go wrong and how easy it is to undo, and name things by what they do, not by their name in the code. If the answer is a question, the decision isn't made yet.

### 35. A to-do list written in passing goes stale

`origin: field · ~opus · 2026-08`

**The idea.** What you noted as "for later" while doing something else may no longer exist, or may have been a deliberate decision.

**Example.** A note said "remove the date filter." When it was finally worked on, the filter was already a written team decision, and removing it broke a report.

**Detector question.** Did I check this item today, or am I going to work on it just because it's written down?

**Warning sign.** "It was on the list."

**What to do.** Before working on a pending item, check it today and look for a written decision saying it was left that way on purpose.

### 40. The log says what was left and why, not a chronicle of missteps

`origin: field · ~opus · 2026-08`

**The idea.** A change history is for understanding the product, not for narrating the already-resolved mistakes of whoever made the change.

**Example.** A history said "A was tried and failed; B was tried and failed; C was left." Someone reading it months later only needed C and its reason, and had to read three paragraphs to find it.

**Detector question.** Does this line help someone understand the product or avoid repeating a mistake, or does it just record what happened to me?

**Warning sign.** "Let's keep a record of everything that happened."

**What to do.** Write the final state and its reason. What was tried and failed only goes in if it teaches something someone needs in order not to repeat it.

### 47. What's worked on in parallel collides in what's shared

`origin: field · ~sonnet · 2026-09` · `groups: console-and-tools, tests-and-checks, writing-and-docs, interface-and-design` · `seen: claude-opus-5-5 2026-11`

**The idea.** When several people work at once, each sees their own piece clearly. What they share (the tests, the data, the documents for the whole project) combines their changes: names that clash, copies that fall behind, tests that read someone else's half-finished work. Integrating is work, not a paste.

**Example.** Four people were each writing one piece at the same time and leaving the shared parts as the deliverable. When integrating, two deliverables used a name that already existed in the shared test, and the test stopped running. Another test kept a copy of what it checked; the piece changed and the copy didn't. One test run failed because of an image another person was still drawing. And in the end, each piece couldn't be saved separately: the shared files already carried changes from everyone.

**Another example.** Two conversations worked in the same folder, which shares more than files: one checked-out branch, one build output, one test server port. One conversation switched the folder to another branch; the other conversation's next commit landed on that branch, and its push to main said "everything up to date" without pushing anything. Switching the folder back to main then carried the first conversation's uncommitted changes along.

**One more example.** A branch's tests got "404" on a new page that did exist. The test port, fixed in the configuration, was held by the main folder's server, which was running its own tests; waiting did not free it. The fix was a port each folder can choose with an environment variable, the usual one as the default.

**A fourth example.** Six lessons of one story were written at once, each author deciding from memory what a character had or did. One said a character "has no hammer" after the previous lesson had her looking for it in her toolbox; another had a character too tired to row and a quiz whose right answer was that he rowed. Reviewers found both as quiz questions with two defensible answers. In the same kind of work, six agents drew one module's illustrations at once, each inventing its own conventions: one character's frame came out dotted while a lesson's legend said dotted means an arrow. And a new course that reused modules of another named its mentor after a character one of the reused modules already had.

**Detector question.** What are two pieces touching at the same time (a file, shared facts), and who integrates it? Is my test reading another person's half-finished work? Which branch is this folder on before the commit, and who else uses it? What fixed resource (a port, a database) do separate copies still share?

**Warning sign.** "Each of us tested our own" · "the failure is in another piece" · "each one touches different files, they don't collide." · "It fails with 404, but it loads in my browser." · "Each one gets their own lesson, we unify later."

**What to do.** Have one person integrate what's shared, with a step that stops if a name clashes. Have the tests read the original, not a copy. Run the full test suite once everyone is done, or without the pieces that are still changing, and say which ones were left out. And save pieces that share files together, so each saved version works in full. Give each session its own folder (`git worktree`), read `git status -sb` before every commit, and after a push check that the remote branch has the commit. Separate folders still share what the configuration fixes: make each fixed resource choosable with a variable, the usual value as the default, and when a test fails with "not found", find who holds the port before touching the code (see lesson 27). What the pieces share without a file (a story's facts, a legend, the names already taken) goes on one sheet written before the work is split: each author reads it first and adds what they create, and before using a name searches for it there and in every borrowed part (see lesson 6).

### 65. A rule about how to work has no exception for small steps

`origin: field · claude-opus-5-5 · 2026-10` · `groups: console-and-tools`

**The idea.** A standing instruction about how to work (who does what, where it runs, with which tool) has no size exception. "It's just a quick check" is exactly the case the rule was meant to cover.

**Example.** The user had asked, and it was saved in memory, that all mechanical work (installs, running scripts, transcribing) go to a cheaper subagent model, with the main model only reasoning. Given three long audio files, the main model wrote and ran a sample transcription itself "to see what they contained"; it failed on a missing library, it retried, and the user stopped it to point out the rule.

**Detector question.** Before the first command of a request: is there a standing rule (memory, project instructions, what the user said) about who does this kind of step, or how? Am I skipping it because the step is "small"?

**Warning sign.** "I'll take a quick look first and delegate after" · "this is too short to be worth delegating".

**What to do.** Classify the step by its kind, not its size: if it is mechanical, it goes the way the rule says from the first command. If an exception really makes sense, say so before doing it and let the user decide.

### 70. An open-ended brief drifts to what is easiest to criticize: the goal and the scope belong in the brief

`origin: field · claude-opus-5-5 · 2026-10` · `groups: tests-and-checks`

**The idea.** When you ask a reviewer (a person or an agent) "what are we missing?" or "where is the biggest lever?", they answer what is easiest to see or criticize from where they stand, not what you wanted to improve. If the goal only lives in your head, the reviewer has no way to know they left it.

**Example.** The owner of a live assistant for sales calls wanted to improve what the seller says during the call. Four reviews were launched with the open question "where is the biggest lever to sell more?". Three of them went to what happens before and after the call (scheduling, follow-up, payments): valid advice, but not what was being sought. The owner said so: they focused on everything except what the owner wanted to improve. A second round, with the scope written down ("only what to say inside the call; nothing about the funnel or follow-up"), brought exactly what was missing.

**Detector question.** If this reviewer brings me ten excellent ideas about something else, would my brief have prevented it? Did I write what is out of scope?

**Warning sign.** "I'll give them total freedom so they see what we haven't."

**What to do.** Write in the brief the goal of whoever asked for the work, in their words, plus one line of what is out of scope. If you want freedom to find blind spots, grant it inside that scope, and leave a single line for anything found outside it. Telling the brief where each business fact lives is lesson 6; a "find all" turned into "top N" is lesson 16.

### 76. An approval covers the piece it was given for

`origin: field · claude-opus-5-5 · 2026-11` · `groups: interface-and-design, writing-and-docs`

**The idea.** An owner's "yes" approves one piece, with its job and its audience. Carrying that text or that pattern into another piece with another job does not make it approved: ask, or decide again from that piece's own references.

**Example.** A signup page for a free class (an ad landing page: one action, no menu, the expert at the top) and the headline of a sales page were approved. While building the site's home page, both were copied in "because they were already approved". The owner rejected it: the approval was for the class page only. A home page needs navigation, the list of what the site offers and a way in for people already enrolled.

**Detector question.** What I am reusing: which piece was it approved for, and does this one have the same job and the same audience?

**Warning sign.** "This was already approved."

**What to do.** Before reusing an approved text or pattern, name the piece it was approved for. If the new piece has another job, treat the reuse as a proposal: decide from that piece's references and say in one line what you reuse and why. Ask only what belongs to the owner (data, prices, promises).

### 92. What the owner approves in the conversation is written down as a task the same day

`origin: field · claude-opus-5-5 · 2026-12`

**The idea.** When the owner says yes to something as what to build (a demo, a mockup, "yes, like that", how often each piece should appear), that is an agreement, not a passing idea. If it is not written down as a task with what proves it done, the work drifts toward what was written down, and the agreement is lost without anyone deciding to drop it. An approved document (a syllabus, a plan, a production standard) is such an agreement too, whatever day it was approved.

**Example.** In one round the owner approved, through clickable demos, five redesigns of existing exercise types in a course (a multiple-choice question asked by a character who reacts, a prediction shown as big cards with a token, a sorting exercise as a deck of cards, a more visual drag-to-boxes, and a "?" with an example of how each game is played), and agreed that the prediction exercise would appear in only one course lesson of every three. The written brief only covered shortening the course lessons and the new games. 140 course lessons were shortened and published, and the owner found the old exercises in production: none of the five redesigns was built, and the prediction exercise was in 81 places.

**Another example.** Asked what came next in a course, the answer came from the progress log: approve videos, take photos, publish. The syllabus approved eleven days earlier ended with a job-search module that was never built, and the production standard required a guided reading in every lesson, which 2 of 88 had. The owner had to ask twice before these came out.

**Detector question.** What did the owner say yes to in this conversation, and where is each one written down as a task? Before closing or publishing: is each one done, or stated as pending? Asked what's next: did I count what exists against each approved document, or read only the log?

**Warning sign.** A brief or progress log that does not name something the owner approved · a "done" checked only against the written brief, not against the conversation. · A "what's next" that names only the owner's pending items.

**What to do.** The day the owner approves something to build, write it in the progress log as a task, with the property that proves it done ("checkout: one page, saved card first; done when it looks like the approved mockup at the real address", see lesson 86). A brief for whoever builds carries every one of those tasks (see lesson 70). Before publishing, walk the conversation's agreements one by one, from the conversation and not from memory (see lesson 8), and mark each done, pending, or dropped by the owner. A written item that went stale is lesson 35; what an approval covers is lesson 76. Asked what comes next, list the pieces of each approved document and count how many exist today; whatever is missing goes first in the answer, with the date it was approved.

### 100. Deploying ships only what the build folder has: files outside git need their own upload and check

`origin: field · claude-opus-5-5 · 2026-12`

**The idea.** A deploy packs whatever is in the folder it runs from. Files kept out of git (videos, audio, generated images, data) live on one machine and have their own upload path. If nobody uploads them and checks them on the live site, the site ships without them and nobody notices until a user does.

**Example.** A course was deployed and the owner confirmed "yes, I see it" by opening its pages. Its 64 videos lived only in the folder of one branch: they were never uploaded to the video storage, and the deploy was packed in another folder that did not have them. Every video showed a "coming soon" placeholder, and an outside reviewer criticized the course without having seen any of them.

**Detector question.** What does the user see that is not in git (videos, audio, generated images, data)? Does the folder that packs the deploy have each of those files, and did I open one of each kind on the live site, or only see the pages load?

**Warning sign.** "It's live" said because the routes return 200, without having played a video or opened a file of the kinds that are not in git.

**What to do.** Before deploying, list what is not in git, which folder holds it and the command that uploads it, and make sure the folder that packs has those files (see lessons 47 and 79). After deploying, open one page of each new kind on the live site and confirm the asset loads, not the placeholder (see lessons 18 and 86). If something was not uploaded, say so in the same message that says it is live. A warning in the packing step that lists published pages whose asset is missing catches it before anyone sees it.
