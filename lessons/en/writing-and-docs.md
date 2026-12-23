# Writing and docs

What applies when you write for others: documentation, manuals, screen text, content, prompts.

### 11. Removing a chart doesn't remove the claim it made

`origin: field · ~opus · 2026-08` · `seen: ~opus 2026-10, claude-opus-5-5 2026-10`

**The idea.** If you remove something because the data wasn't reliable, that same claim probably still lives in other texts, written in other words.

**Example.** An unreliable chart was pulled, but a "key findings" card and an action plan still recommended what the chart had said.

**Another example.** A chapter plan was renumbered from 7 to 15. Two lists in another document still pointed to "7.4" and "7.7" from the old plan, which now were different topics. When you replace a plan, the old numbers are claims too.

**One more example.** A project kept its own list of lessons, and a library had adopted them into its own list. Both numbered the same up to 44 and differently from 45 on. The project's instructions and its reviewer agents kept citing "46", which in the library is a different lesson. It came out only when the owner asked for a second review.

**A fourth example.** While a story was being designed with a person, they changed a core premise of its world. In the same answer, a plot option drafted under the old premise was recommended, and it contradicted the new one; the person had to point it out.

**A fifth example.** A course's lessons moved from a step-by-step web player with audio into a game with no audio and no numbered steps. Hints and feedback were copied as they were: 73 of them said "listen again" or "check the calendar in step 5". No test noticed for four modules; a reviewer did, and then a test that searched every game text for those words found them all. In another project, a new course reused 10 of 12 modules of an existing one, and four reused lessons said "as you saw in module 4" or "module 6", which were not borrowed.

**Detector question.** What other texts say the same thing as what I just removed? When two numberings coexist, does each citation say which list it uses? When a premise changes, which options drafted on the old one am I still recommending? What did the move leave behind that kept texts still name?

**Warning sign.** "I already removed the chart." · "The numbers are the same." · "That option was already well thought out, I'm just adapting it." · "I copy it as is, it was already reviewed."

**What to do.** Search by topic, not by identifier. Echoes don't have a variable name. When two numberings coexist, cite with a prefix that names the list ("v2 #46", "library #46"), and search every citation of the changed range in every file, not only in the one you renumbered (see lesson 8). When the base of a proposal changes, write the new premise in one line and, under it, each piece built on the old one with "fits" or "doesn't fit"; recommend only the ones that fit, and rebuild the rest from the new premise. When content moves to another medium or into a new whole, list what the old one had and the new one lacks (audio, numbered steps, buttons, the modules left out), turn that list into a search over every text, and run it on what was already moved (see lesson 76). Whoever later cites a decision from a text the change missed is lesson 42.

### 37. Document what's there, not what you wish were there

`origin: field · ~opus · 2026-08`

**The idea.** A documentation review improves the document; it doesn't redesign the system. If the system has a limit, the document states it. It doesn't hide it or promise to fix it.

**Example.** A manual said data synced by itself. The system only synced when the app was opened. The review "fixed" the manual to promise it would soon be automatic, instead of stating the limit as it was.

**Detector question.** What I'm about to write, does it describe how it works today or how it should work?

**Warning sign.** "It should work this way" · "they're going to fix it".

**What to do.** Separate findings about the document ("it's badly written") from findings about the system ("it works differently than ideal"). The second kind gets declared as a limitation.

### 38. What you don't know gets marked, not invented

`origin: field · ~opus · 2026-08` · `groups: interface-and-design` · `seen: claude-opus-5-5 2026-10`

**The idea.** An official document states everything with the same authority. An invented detail, like an owner, a schedule, or a response time, reads the same as a real one.

**Example.** A procedure had a 24-hour response time that nobody had agreed to. It was written because it sounded reasonable, and once published it became a commitment.

**Another example.** A commit message said why two reviews had run nothing: the reviewer had typed certain commands. Nobody had seen those commands; the log only said "denied". The message was already public, and the next commit had to correct it.

**One more example.** Someone asked about a tool by a name that wasn't familiar. It was taken for a well-known one with a similar name, which was looked up and explained at length. They meant a new product with that exact name; searching for it as written would have found it at once.

**Variant.** The detail can be the current state of a tool, or what happened earlier. In two days, two statements about tools came from memory and were false: that an update command rebuilt a whole index (it reads only what changed), and that a plugin's automatic updates were "probably" off (the plugin's own `doctor` command said on). One look at each tool would have answered it. And when a project's rules were moved to a new format, several of their examples were rebuilt from memory and didn't match what had happened; one told of a mistake that never occurred. They were fixed by opening the old log.

**A fourth example.** A course page said "Starts: Monday the 14th", the day the first week opens, while the classes are on Wednesday and Saturday. The owner asked why it said Monday the 14th, if the date had changed. Every record said the 14th, with first classes on Wednesday the 16th and Saturday the 19th, as decided. Still, the agent offered "the date changed" as the cause and then an invented "Monday the 21st" as an option, which the owner picked, and the production calendar was moved a week. The owner: "we agreed on the 16th; why did you change it?". It was reverted.

**Detector question.** Do I know this detail, or am I assuming it because it sounds reasonable? A cause, a name, a figure, what a tool does, how a tool is set up: did I see it, or is it my best guess? Which record did I copy this example from? An option I offer: which record is its value from?

**Warning sign.** "Surely it's like that." · "That must be why." · "They must mean…" · "That's how it happened, more or less." · An option with a date or a figure I didn't read anywhere.

**What to do.** Mark what's missing in a visible way, like "Pending" in red, and ask whoever does know. Neutral wording is better than false wording. In a commit message, a cause nobody saw in an output is written as a guess ("likely"). A name you don't recognize is searched for exactly as written; if nothing matches, ask which one they mean. Before saying what a tool does or how it is set up, run the cheapest look (its `doctor`, its `--help`, its config, a search) and say what it showed, or mark the statement as unchecked (see lesson 29 and lesson 52). A reviewer's "correct" is a guess too unless they looked (see lesson 28). An example of what happened is copied from its record (the log, the commit), never rebuilt. Before changing a value someone asks about ("why do I see X?"), read its record and repeat it to them ("stored: first class Wednesday the 16th"); if it matches their last decision, what confuses is how it is shown (see lesson 2). Offer no option whose value comes from no record: ask for the new value in their words, and list what moves with it before applying it (see lesson 8).

**Not to be confused with.** The mark is for the person deciding, not for the final reader. A "pending confirmation" inside a published text is another piece of data that shouldn't be there. If the document goes out before it's confirmed, use neutral wording that doesn't claim what's missing, and leave the pending item in the report or the project record.

### 39. Version it in plain sight

`origin: field · ~opus · 2026-08` · `groups: git-and-process`

**The idea.** Every change carries a new version number on the cover and a line in the history, with the date, what changed, and who changed it. When two copies are circulating, the version is the only thing that says which one is the good one.

**Example.** Two copies of a manual were circulating by email. The old one said the tool "opens with a double click," which was no longer true, and nobody could tell which of the two was the good one.

**Detector question.** If someone has last week's copy, how do they know it's no longer the good one?

**Warning sign.** "It's a small change, it doesn't need a version."

**What to do.** Bump the version number and write the history line in the same change that modifies the document.

### 42. Work on the current version

`origin: field · ~sonnet · 2026-09` · `groups: git-and-process`

**The idea.** A review done on an old copy brings back errors that had already been fixed. The same goes for a decision: a text that still states the previous one is an old copy too, and whoever cites it states something false with full confidence.

**Example.** A reorganization of the manual was done on a version from weeks earlier. It said again that the tool "opens with a double click," which was no longer true.

**Another example.** Explaining why videos were missing from the live site, the agent said "they go to the streaming provider, in phase 2", read from the project instructions and a component comment. The technical plan had said for weeks "object storage, not the streaming provider", and the upload script already existed. The explanation was wrong and delayed the fix.

**Detector question.** The version I'm editing, is it the most recent one or the one I had open? A decision I cite: is the text I read its latest statement, and does the system match it?

**Warning sign.** "I've had the version open since yesterday." · A decision cited from one file, with no date.

**What to do.** Take the structure the review proposes and pour the most recent content into it, not the other way around. Before citing a decision, search every text that states it (docs, instructions, code comments), check which one the system matches (a script that exists, the running configuration), cite that one with its date, and fix the stale text then or note it for whoever owns it (see lessons 9 and 11).

### 43. Reread from start to finish after many corrections

`origin: field · ~sonnet · 2026-09`

**The idea.** After several rounds of spot fixes, a document can contradict itself. Each correction was true in its own section, but nobody reread the others.

**Example.** One section said that nothing is saved without a connection. The FAQ still said that whatever is captured is kept on the device.

**Another example.** A final project for a statistics module came in three parts. The second part accepted as correct "the second payment stayed the same" with a p-value of 0.875; the third taught that a high p-value does not prove there is no effect. After that was fixed, the same claim came back in three other places: a transition sentence ("when launched, it changed nothing"), a step title, and what a character said in a simulated meeting.

**Detector question.** How many corrections has this document had since someone last read it in full? Does any sentence, titles and dialogue included, break a rule this document teaches?

**Warning sign.** "I checked each fix where it was."

**What to do.** When you finish each round, search by topic for everything the document says about what you corrected. Then list the rules the document teaches and search for each one by topic, also in the parts that aren't about it: titles, transitions, examples and dialogue.

### 51. What looks obvious to you is the first thing to teach

`origin: field · ~opus · 2026-10` · `groups: interface-and-design, tests-and-checks` · `seen: claude-opus-5-5 2026-11`

**The idea.** Someone who already knows doesn't see the steps they take without thinking. So their first example brings several new things at once, and a beginner gets lost on the first line.

**Example.** A programming course for beginners opened with a cell that had six new things at once, and the plan never taught what a data type is or that `=` stores and reads right to left. The course owner said it in one sentence: "you assume a lot about the students." Later, three lessons said "like dragging a formula"; no lesson had taught dragging, only "copying the formula down".

**Another example.** In a beginners' module, the same small word named a spreadsheet cell in one step and the little square at its corner in another. A practice's own notices used a cell reference and the name of a screenshot tool before the text had introduced either of them.

**One more example.** A beginners' lesson asked, in one sentence, to select a column, click its letter and choose a sort command from a spreadsheet's Data menu, largest first: four actions, and no video or image of that menu anywhere in the course. The reviewer passed it: a written menu path counted as taught. The course owner found it; with the rule changed, the same reviewer flagged twelve more steps in that module.

**A fourth example.** Five prototypes of practice games for a beginners' data course were not understood by the course owner: each asked the learner to use an unfamiliar control to do a new calculation about a new idea. Rebuilt with a visible goal, one action per level, a slider with the result updating live, and a before-and-after view of the table, they were understood at once.

**A fifth example.** A beginners' video explained why two dates can be subtracted. It said the spreadsheet counts days from an origin date in the 19th century and showed that a date from this year is "day 45 thousand and something". Two reviewers approved it. The course owner watched it and said it answered one doubt by creating another. It was rewritten with the idea alone: inside, a date is a day counter; from the 15th to the 20th it goes up five times, so the subtraction gives 5.

**Detector question.** In my first example or level, how many things are new to a beginner, controls included? Has every symbol, every word, every button name and every action I ask for been taught (an action in a tool: seen) before? Does one word name two things? Does a notice name something not yet taught?

**Warning sign.** "Anyone gets that" · "it's just one line" · "it's the usual word." · "The notice explains it." · "It already gives the menu path." · "The instructions explain it." · A big, exact number that "looks real".

**What to do.** Before writing, list what your example takes for granted (symbols, words, clicks, things the learner should have built already) and teach those first: one new idea at a time, each symbol explained the first time it appears. Search for each word that matches a button's name, and each action you ask for, the way you search for a symbol. If possible, let an automatic check compare what each example uses with what was already taught. Read the interface's notices and hints in the order the learner meets them, and search for each name they use the way you search for a symbol. Give each thing one name and keep it (see lesson 2). An action in a real tool counts as taught only once the learner has seen it (a video, a drawing or an image of that screen): cite where, and ask for one action per line, with what they will see after it (see lesson 58). In an exercise or a game, count what is new on each level, the control included; if more than one thing is, add a level before it, keep the goal in view, and make every action change something on screen right away (see lesson 32). An exact figure or an internal detail (an origin date, a code) that the idea doesn't need is one more new thing: show the idea with small numbers the learner can check, and give the detail its own step with its reason, or leave it out.

### 52. Write about a fast-moving tool from today's practice, not from memory

`origin: field · claude-opus-5-5 · 2026-10`

**The idea.** A lesson or a guide about a tool that changes every few months goes stale while it's being written if it comes from what the author remembers. Its premise can be false before the first reader sees it.

**Example.** A plan for an "analysis with AI" module opened with "the AI can't see your data, so describe your table instead of pasting it". The course owner pointed out that agents now connect to the database, run the queries themselves and hand back the number. Research with sources and dates confirmed it: copying code out of a chat was how it was done two years earlier. Several lessons were rewritten around what still holds: defining the question, supervising the agent and checking the number.

**Detector question.** Which of this text's premises depend on what the tool can do today? When did I last check them, and against what source?

**Warning sign.** "That's how it works" · "everyone does it like this."

**What to do.** Before writing about a fast-moving tool, look up current practice with sources and dates: what the tool does now, what is free, what people actually use. Build the text around the skill that survives the next version (framing, supervising, verifying), and keep tool-specific steps in one place that can be updated. Mark what you couldn't verify, and try it by hand before publishing.

### 54. "The X at the start and the close": every translator picks the same wrong reading

`origin: field · claude-opus-5-5 · 2026-10`

**The idea.** A qualifier in front of two items joined by "and" can attach to both or to the first only. The writer knows which one is meant; a reader has to guess, and translators guess alike.

**Example.** A results page said "what changed it is the lessons at the start and the close", meaning two pieces of a tool: the lessons shown at the start, and a final check step. All six translations read it as one thing, lessons shown at the start and at the end. Two days later the same shape went into a new paragraph, and the translations misread it again.

**Another example.** A paragraph named a kind of mistake as "(the error path, keyboard focus, a damaged data file, a split written down before the runs)", meaning that the kind itself had been set before the runs. All six translations listed it as a fourth mistake. This lesson's question had been shown to the writer that same day.

**Detector question.** In this sentence, does any "the X at A and B" have two readings? Translated word by word, would the other reading come out? In a list, does a note about the list sit where it reads as one more item?

**Warning sign.** A list of two where one item is a thing and the other is a moment or a place. A note about a list written inside it, as its last item.

**What to do.** Make the split visible. Count it ("two pieces: …"), give each item its own article ("the lessons at the start, and the close"), or put the short item first ("the close, and the lessons at the start"). A note about a list goes outside it, in its own clause. Then read the translation of that sentence for the reading you meant.

### 58. An instruction made of many pieces is seen before it is assembled

`origin: field · claude-opus-5-5 · 2026-10` · `groups: interface-and-design`

**The idea.** When what you teach is assembled from several pieces (a formula with five arguments, a command with several options), dictating them one after another while they are typed loses the learner: they must understand each piece and the assembly at once. First each piece is shown doing its job in the data, with its name and meaning in view; then it is assembled.

**Example.** A tutorial video for a formula with two conditions dictated each range and each condition while it was typed. The owner: each parameter wasn't understood, and with many parameters one gets lost. Remade with the question in words, each piece painted in the data with its colour, the count done by hand, the formula built in pieces with the same colours, and the only new thing at the end, it worked much better.

**Detector question.** Before the first character is typed, has the learner seen in the data what each piece does? Does each piece carry its name and what it means in view, not only its colour?

**Warning sign.** "The voice names each argument as it appears."

**What to do.** First the question in words. Then each piece shown in the data, one colour each, with its name and what it means beside it. Then the result worked out by hand. Only then the instruction, built in parts with the same colours and a pause between parts, with the new thing last. Not the same as lesson 51: here every piece may already be known, and what fails is the order. Which channel carries the arithmetic, the screen or the voice, is lesson 99.

### 64. Anchor a concept in something the reader has already experienced, not in how it is computed

`origin: field · claude-opus-5-5 · 2026-10` · `groups: interface-and-design, numbers-and-data`

**The idea.** To introduce a hard concept to someone new to it (a learner, a manager reading a report, a user reading a tooltip), anchor the intuition in something they have already experienced, using the case's own real data. The procedure that computes it (a simulation, a reshuffle, the formula) comes later, or not at all (for a reader who will meet the concept elsewhere, its name and definition come later, not never: see lesson 98). The procedure is exact for someone who already understands the concept; a newcomer feels it as a trick and stops trusting the result.

**Example.** A lesson taught the p-value through a permutation test: shuffle the group labels of the same data 300 times and count how often the difference shows up. It also used a two-sided test for a one-sided question ("does it sell more?"). Three reviewers approved it over several rounds: it was correct and well built. The course owner rejected it, because nobody runs imaginary shuffles. The version that worked opened with the real days of sales (a day this high had happened before; one that high never had), added a comparison everyone has lived (running into your mother is normal if she lives a block away), derived the cutoff from the same data, and used one tail, because the real question only looked up.

**Detector question.** What does the intuition for this concept rest on: something the reader has already experienced, with real data, or the procedure that computes it? Is the question the example asks the one a person would ask in real life (its direction, its scale, its words), or the one convenient for the method?

**Warning sign.** "It's the most honest way to compute it" · "the reviewers say it's correct" · "imagine you repeat the experiment a thousand times".

**What to do.** Before the script or the text, write in one line the everyday experience that has the same shape as the concept. If none comes, ask someone who knows the audience. Build the opening from that experience and the case's data, and leave the method as "how it's computed" at the end. Ask a reviewer "what does the intuition rest on?" as well as "is it correct?". What the reader must already know is lesson 51.

### 81. Each piece is read alone: review in the unit the user lives in

`origin: field · claude-opus-5-5 · 2026-11` · `groups: tests-and-checks`

**The idea.** Whoever writes and whoever reviews read the whole document and, without noticing, fill each piece with what another piece said. The person using it lives one piece at a time (a step, a screen, a section) and does not remember the rest.

**Example.** In a step-by-step course, a step said "In «work», in this order…" without saying that «work» was a tab of a file downloaded in an earlier lesson. It took three rounds: first "each lesson offers its file", then "the file comes before the first prediction"; both rules went green and the gap was still there step by step. The reviewer's prompt already said "review it as the learner lives it, step by step", but it received the whole lesson. Given each step on its own, it found 184 gaps in 8 modules, five of them failures the learner would hit.

**Detector question.** Did I read each piece alone, as the user sees it, or the whole document? Does my rule check the piece or the document?

**Warning sign.** "It already said so two steps earlier" · "the lesson already has the file" · "review step by step" written in a prompt that receives the whole document.

**What to do.** Split the document into its pieces with a script and give the reviewer each piece alone, before the whole. Ask for a table per piece: where the work happens, what it takes for granted, whether the piece says it. Done means every piece read alone passes, not that a document-level rule turns green (see lesson 13). Rereading the whole after many corrections is lesson 43, the other half of this; seeing it on screen as the reader does is lesson 41, and whoever reviews is not whoever wrote it (lesson 28).

### 86. When showing progress, separate what can be used from what is only written

`origin: field · claude-opus-5-5 · 2026-11` · `groups: git-and-process`

**The idea.** "Done" means different things to the person who builds and to the person who will use it. If a progress report mixes what is written (plans, scripts, specs) with what is built (what opens and can be used), the person believes they can see something that does not exist yet, and gets lost when they cannot find it.

**Example.** After several days of work, a report said "all 16 chapters, approved". The owner asked to see the game for those chapters and was shown an old page and a single prototype level. They got lost ("how much have you worked? I want to see the game"): what was approved were scripts on paper, and only that one level had been built.

**Another example.** Twelve videos were approved, placed in their lessons, and the branch was merged; the report said "ready". The deploy command, run without options, had published to the test environment, and on the real site the section holding the videos was closed on purpose. The owner said: "if it isn't in production it doesn't help me; it isn't done, it goes to pending".

**Detector question.** Of what I call "done", what can be opened and used today, and what is only written? Did I say it in those words before being asked to see it? Did I open it at the address the person uses, in the environment my deploy printed?

**Warning sign.** "All 16 are done" · "it's approved" without saying what form it has · showing an old version to illustrate a new one · "ready" right after merging a branch · a deploy command with no environment name.

**What to do.** In each progress report, one row per layer: what is written, what is built and what can be used, with the link to what can be used. If an old version is shown to give an idea, say so before showing it. Describing a system as it works today is lesson 37; one word with two meanings is lesson 2; the verb that tells an intention from a measurement is lesson 19. For a published site, usable means seen working at the real address: read the environment the deploy printed and request the page there. Anything short of that is "partial", written down as pending that same turn, with what blocks it (see lessons 18 and 27). Files kept out of git that the deploy must carry are lesson 100.

### 98. Showing a concept is not explaining it: each central one gets its real name, its definition and when to use it

`origin: field · claude-opus-5-5 · 2026-12`

**The idea.** Something that shows or uses a concept (a story, a worked example, an exercise, a game, a demo) gets taken for its explanation. The learner does the calculation, or plays with the idea, without ever seeing its name, its formal definition, or when to use it and when not. The central concepts, which always have an exercise or a story, are exactly the ones left unexplained. The opposite mistake is just as real: the name and the definition go where the learner will use the concept, not into every piece that mentions it.

**Example.** A course for a technical audience had its story layer removed (characters with requests), but its rule "concept before definition" stayed. A clustering lesson taught how to measure the diagonal between two customers and never said "Euclidean distance" or showed the formula. The reviewer did not flag it because its checklist never asked for formulas; the owner saw it in the first screenshot and called it filler. The person names left in the course's data files and games are lesson 11.

**Another example.** The video plan of an 88-lesson technical course skipped the video for almost every model with "the game is already the visual" or "the simulator already shows it". About 22 distinct videos were left, half of them tool walkthroughs, and none for regression, decision trees, boosting, k-means or a full neural network. The owner noticed while reviewing the video list.

**One more example.** In the same course, a rule written after the first correction said, in effect, "every concept with its technical name and its formula". It was then applied to the introductory videos, which filled up with terms and formulas the learner could not use yet, and the owner's next complaint was the opposite one.

**Detector question.** For each central concept: where is it named and stated whole (its formula, schema or signature; what it solves; when not to use it), not only shown or used? If an explanation was left out, is the reason that an exercise or a story already shows it?

**Warning sign.** "I already removed the characters", said about the prose only · a math lesson with no formula · a "no video, and why" list whose most repeated reason is that another piece already shows the idea. · An introduction or a first video full of terms and formulas the learner can't use yet.

**What to do.** Write each central concept in four pieces: its real name, its formal definition (a formula with every symbol explained, a schema, a signature), a minimal example with neutral labels (Customer A, Customer B), and its trap. Leave an explanation out only if it answers a question the material raises later, and then move it there; never drop it for a central concept because an exercise already shows it. Before closing a plan, count the central concepts with no explanation and show the list to the owner. Put a missing name or definition in the reviewer's checklist (see lesson 91), and check that every formula renders. An intuition first is lesson 64; the name and the definition still come after it. The limit on the other side: a piece that only introduces a concept or shows why it matters names it at most, and the formula waits for the step where the learner uses it (see lesson 99).

### 99. What the screen shows, the voice does not read aloud: it says what it means

`origin: field · claude-opus-5-5 · 2026-12` · `groups: interface-and-design`

**The idea.** When a rule asks that every number show where it comes from, the easy way out in a narrated piece is to have the voice read every operation aloud ("seventeen times two plus twenty-seven times eight…"). Spoken arithmetic eats the time and attention the meaning needs. The calculation goes on screen, complete and quick; the voice says what is being computed, the result and what it means, and the time saved goes to interpretation and more examples. The same holds for a speaker reading every figure of a slide.

**Example.** A set of short videos on classification metrics was rewritten under the rule "every number shows its origin", already balanced with "one complete calculation, slowly; only results for the rest". The voice still dictated one full calculation per video. Watching them muted with subtitles, the owner said the videos spent more time on calculations than on meaning: one quick pass was enough, and they wanted more interpretation and more examples. The rule said "slowly" but not whether on screen or aloud. It was the second swing: two days earlier the complaint had been the opposite, numbers stated with no origin.

**Detector question.** In this script, does the voice read any operation number by number, or only say what is computed and its result? Does it spend more seconds on arithmetic than on what the result means and on examples?

**Warning sign.** A narration line with two operators in a row ("times… plus… times…") · a rule that says how a calculation is done without saying which channel carries it: heard or seen.

**What to do.** Split the channels: arithmetic is written on screen; the voice carries the idea, the result and its interpretation. This does not undo lesson VIDEO-1: the voice names what the frame shows, it does not read out what the frame already carries. When correcting a rule that overshot in one direction, write its limit in the other direction too, naming the channel, and have the review check for dictated arithmetic. The order in which pieces are seen is lesson 58.

### AI-1. If you restrict where the model may write, it writes wherever you let it

`origin: field · claude-opus-5-5 · 2026-10` · `groups: interface-and-design` · `packages: ai`

**The idea.** When the prompt or the code forbids an output field that the model does have something to say in, the model does not stay quiet: it puts it in the field you did allow, even if it does not belong there. Each field must say what it may contain and that leaving it empty is fine (see lesson 38).

**Example.** A live assistant had three zones: warnings, facts about the client, and the line to say next. The prompt said "in the first 2 minutes, only use warnings", and the code dropped everything else. The model wanted to suggest a question and put it in the warnings zone ("Don't explain more: ask 'what would you like to get out of this?'"). When it did send the line in its own zone, the code dropped it and the panel stayed empty. The person reported it with a screenshot.

**Detector question.** If the model has something to say and the right field is forbidden right now, where will it put it? Does each field say what fits and what doesn't, and that it may stay empty? Does the code drop something the prompt doesn't know gets dropped?

**Warning sign.** "In that phase, have it use only field X".

**What to do.** Define each field by its content ("warnings only; never a line to say"), not by the moment. If a phase should not show something, the prompt and the code must say the same thing (see lesson 9). Test with a case where the model does have something to say in the forbidden field.

### AI-2. A rule written as a checklist gets executed as a checklist, even after the other person answered

`origin: field · claude-opus-5-5 · 2026-10` · `packages: ai`

**The idea.** If the prompt lists what must be covered (the points of an opening, the fields of a form), the model asks for them one by one even when the person already gave them in other words, and stops responding to what they just said.

**Example.** A sales assistant had to cover four opening points in the first minute; one was "what they want to get out of the call". The client had just said "I'm in accounting and wanted to see what this data thing is about". The assistant suggested "If it's not for you, just tell me. What would you like to get out of today?": it ignored what the client said and asked something already answered. The person noticed ("it doesn't fit what the client is asking me right now").

**Detector question.** If the person already gave this point in other words, does the prompt tell the model to count it as covered? Does the reply build on the last thing the person said, or jump to the next item on the list?

**Warning sign.** "Have it cover the four points".

**What to do.** Next to every list, write: "a point said in other words is already covered", "whatever is missing goes in as a bridge inside the reply that follows the thread" and "never ignore the last thing they said". Test it with a real conversation where the person answers a point before being asked.

### AI-4. A model's instructions don't carry their own changelog

`origin: field · claude-opus-5-5 · 2026-10` · `packages: ai`

**The idea.** When you version a model's instructions, it's natural to note at the top "changes since the previous version". But that text travels to the model on every call: it costs tokens and time every time, and it describes rules that were already removed, which the model may follow again.

**Example.** The instructions of an assistant called on every turn of a conversation carried nine paragraphs of "changes since vN", about 4,800 characters (around 1,600 tokens per turn, estimated from the characters). Several described rules that the version had already removed because they made results worse.

**Detector question.** Does what sits at the top of these instructions help the model answer, or is it the file's history for people?

**Warning sign.** "Changes since v14…" at the start of a prompt that is sent on every call.

**What to do.** The history goes in version control or a decisions log, not inside the instructions. If an editor needs a note, put it in a comment that the code strips before sending the text. A document for people keeps its history beside it (lesson 39); a text sent to a model on every call keeps it outside.

### EDU-2. What learners see before answering can't contain the answer

`origin: field · ~opus · 2026-10` · `packages: education` · `seen: claude-opus-5-5 2026-10`

**The idea.** A question stops measuring once its answer has already appeared: in an image, in the key idea, in another exercise's explanation, in a step title or in an earlier lesson. Whoever answers right may have just read it.

**Example.** An illustration with the right figure sat above the practice that asked for it. A lesson asked what happens when you store a new value in a variable, in a step titled "Storing again replaces it". A summary placed under the final quiz was read before answering it. A feedback box that appears after the first attempt, even a failed one, gave the direction of the answer.

**Another example.** An exercise asked learners to type a formula sign by sign, with the formula shown right above the box and pasting allowed: it measured copy and paste.

**One more example.** In a course with drawn interfaces, four components carried in their source code the figures that a later exercise asked for. The automatic check for leaked answers never searched there; reviewers found them. In five of seven steps of one module, the question sat right under the text that answered it: a heading "Double click: open" over the question "what opens a folder?".

**Detector question.** Does the learner see this figure, image or phrase before answering, here or in an earlier lesson? Not only the exact number: also an approximation ("about 25"), the conclusion written in a caption, a title, a "you just saw that…", or what the most likely wrong answer of an earlier exercise shows on screen.

**Warning sign.** "It's just context" · "it's only the title" · "it's the caption."

**What to do.** Look for each answer in everything shown before its question, including what appears after a first failed attempt, what starting code prints when run, downloadable files and what can be counted in a drawing. Write the step title and the learning goals last, and read them next to the result of each prediction. An automatic check finds exact figures; approximations and paraphrases are found only by someone reading with the answer in mind. When an exercise asks learners to type what is on screen, block pasting and say why. Extend the check to every file that draws the learner's screen, the code of components included (see lesson 16). In a step that explains and then asks, the explanation that gives the answer comes after the question, or the question asks about a case the explanation doesn't cover.

### EDU-3. A question with two defensible answers measures nothing

`origin: field · ~opus · 2026-10` · `packages: education`

**The idea.** If, with what the prompt says, another option can also be defended, whoever picks the "wrong" one for a good reason is marked wrong, and whoever gets it right may have been lucky. The question measures the missing sentence, not the idea.

**Example.** A question asked what to do with an empty discount "when the sale had no discount". The lesson had taught that a blank that is a fact stays blank, so "leave it" was defensible; the expected answer, filling it with zero, depended on something the prompt never said: that the goal was the average over all sales. In another, "the main metric is the share who pay the second month" didn't say share of whom, and the two versions tied or differed depending on the reading.

**Detector question.** With what the prompt says and what the lesson taught, can I defend another option? What fact would I need to rule it out, and is it written?

**Warning sign.** "It goes without saying" · "obviously it means…"

**What to do.** For each wrong option, write one line on why it is wrong using only the prompt and the lesson. If ruling it out needs a fact that isn't written, add it to the prompt: the purpose of the calculation, the rule of the system, the denominator of a proportion, what is known about the data. In a sorting exercise, test every item against every category, not only its own.

### EDU-5. A hint points at the cause of the mistake, not at the answer

`origin: field · claude-opus-5-5 · 2026-10` · `groups: tests-and-checks` · `packages: education` · `seen: claude-opus-5-5 2026-11`

**The idea.** A hint shows up after a wrong attempt. If it gives the answer, the line that solves the exercise, or what separates the solution from the most likely mistake, the second attempt measures copying.

**Example.** A review of a course's 277 checked practices changed 82 hints in 49 files. Some gave the line that solves it ("the second one is the…"). Some dictated the order that separates the solution from its common mistake. In "check against an earlier result" exercises, the hint said "it should match what you got in lesson 2.2": whoever remembered the earlier number could type it without doing the step.

**Another example.** In three lessons of a language course, 16 feedbacks for wrong options named the right answer. They were written as explanations, without checking that the quiz lets the learner choose again after checking; a second review found it in the component's code.

**Detector question.** Could someone who reads this hint pass the next attempt without the skill? Does it name the answer, the solving line, the steps the exercise measures, or the earlier number it should match? Can the learner try again after reading it? Then it is a hint.

**Warning sign.** "It's only a nudge" · "they already tried once." · "It's the explanation, not the hint."

**What to do.** Write the hint about the cause of the likely mistake ("positions start at 0, not at 1"), and cite only what was already taught. Keep the "it should match the earlier number" for the explanation shown after answering, where it teaches that two methods giving the same number is a verification. Review hints against the exercise's most likely mistake, not on their own. Before writing a wrong option's feedback, open the component and check whether it lets the learner choose again: if it does, the feedback says where to look or listen, and the explanation goes with the right option or after the last attempt (see EDU-2).
