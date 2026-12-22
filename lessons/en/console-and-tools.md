# Console and tools

What applies when you run commands, servers, tests, or captures, and when the tool gets between you and the system.

### 27. Doubt the instrument before you doubt the system

`origin: field · ~opus · 2026-08` · `groups: tests-and-checks` · `seen: claude-opus-5-5 2026-10, claude-opus-5-5 2026-11`

**The idea.** If a number didn't change when it should have, or changed just as you were looking at it, suspect these in order: the cache, another process writing to the same table, the tool you're looking through, and only at the very end the system itself.

**Example.** A table "lost half its columns." A few minutes later it was complete: you were looking at it while another process was rebuilding it.

**Another example.** A new image "wouldn't load" on the page. The file was fine: the test server couldn't see folders created after it started. A server that was being measured kept answering with the old code: stopping its task had left the previous process alive on the same port. And a `git log` between two versions of an installed plugin failed with "unknown revision": the local copy was shallow and held a single commit, and the history was only on the remote.

**One more example.** A script "computed a text pattern wrong." The script was fine: the console the code was passed through turned every `\n` into a real line break before the script read it. And in a notebook where cells share memory, an error that should have shown up didn't: the variable was still stored from an earlier cell.

**A fourth example.** Right after a page was deployed to a staging server, an automated check reported 528 px of horizontal overflow and accessibility warnings; seconds later everything passed. The site was still serving the previous stylesheet. It happened twice before the check waited for the new file.

**A fifth example.** The morning after a build chain was stopped mid-way, every build failed with "module not found" about downloaded fonts, which looked like a network problem. Three runs were lost before the build cache folder was renamed and everything compiled again: the stop had left it half-written.

**A sixth example.** The owner sent a screenshot: "Step 3 of 7" and the Next button disabled. On the local server that lesson had 8 steps and Next enabled, and the answer was "reload, your tab is stale". The owner had just opened it. The screenshot lacked the "review mode" banner the local server always shows: it was the published site, two days behind. The instrument at fault was the copy it was checked against.

**Detector question.** Am I looking at the system, or at a cache, a copy, or a tool that kept an old snapshot of it or changed it along the way? What did I cut half-way just before this started failing? Someone's screenshot: which mark in it says which copy it is, and is mine that copy?

**Warning sign.** "I already fixed it and it's still the same" · "this time I really did type it right." · "I just deployed it, I can check now." · "Your tab is stale" or "works for me", said without comparing one mark of their screenshot with my copy.

**What to do.** Take a second snapshot a few minutes later before you declare a disaster. If an instrument has already failed you the same way, replace it instead of watching it: a repeated slip isn't bad luck, it's the wrong tool. A console that transforms `\n` or `\\` along the way is no good for passing it code: the code goes in a file, written with a tool that doesn't touch it, and runs from there. And anything mechanical (a command that has already failed three times) gets blocked by a guard, not remembered. Before measuring a server, check which process holds its port. Before reading the history of a copy, check whether it is shallow (`git rev-parse --is-shallow-repository`), and if it is, ask the remote. After a deploy, wait until the site serves a marker only this version has (a class, a text, a `?v=` query), in a loop with an attempt limit, before measuring. After cutting a build, move its cache aside before the next run (it can be rebuilt); faced with a strange build error, compare the cache's time with the last time something was cut. When someone sends a screenshot of a failure, find in it what tells the copies apart (the address, an environment banner, the version, a count that changed recently); if nothing does, ask for the address before diagnosing, and say which copy they see and what each copy has (see lessons 8 and 86). A tool's report that an action worked is lesson 97.

### 29. Check the command before handing it to someone else

`origin: field · ~opus · 2026-08` · `seen: claude-sonnet-5-5 2026-10, claude-opus-5-5 2026-11`

**The idea.** Whoever runs someone else's command does it blind. Every broken command spends the trust they'd give the next one.

**Example.** A deploy command had a branch name typed from memory. The branch had a different name, and whoever ran it lost half an hour before asking.

**Another example.** To see a change, a person was given `cd folder && npx next dev -p 3001`. Their terminal was Windows PowerShell 5.1, which rejects `&&`. Fixed and started from their own terminal, the server answered "not found": the pages under review only show with an environment variable the command didn't set.

**One more example.** To publish to production, a person was given two commands that had worked in the assistant's session. In their window both failed: a certificate the machine's antivirus required was set, through two environment variables, only in the assistant's session.

**Detector question.** For each name in this command, did I read it from the system today, or did I type it from memory? In which shell and folder will they run it, and did I run it that way? Does it depend on something only my session has set (a variable, a certificate, a flag)?

**Warning sign.** "It's the same command as always." · `&&`, `export` or `$VAR` in a command for Windows PowerShell. · "It ran for me."

**What to do.** Run it yourself before passing it on, and copy each name (script, path, branch) from the system, not from memory. Write it in their shell (in PowerShell 5.1: `;` and `$env:NAME = 'value'`), and before handing over a link, request that exact address and see the answer you expect. If you start it for them, start it in their own terminal, not as a child of your tool call (lesson 69). Write in the same block everything your session had set for it, and run it once in a fresh window that has none of your variables.

### 44. What you cut from the output can be the verdict

`origin: field · ~sonnet · 2026-09` · `groups: tests-and-checks` · `seen: claude-fable-5-1 2026-10, claude-opus-5-5 2026-11`

**The idea.** Looking only at the last lines of a result, or piping it through another command, can throw away exactly the part that said "failed." A trimmed output from a failing test looks just like one from a test that passed.

**Example.** A page was marked as reviewed because its test "finished without errors." The result went through a command that showed only the end, and the notice that the test had failed got lost along the way.

**Another example.** A test suite automatically retried every test that failed. Tests that passed on the second try didn't count as failures, only as "flaky," and the cause stayed hidden: each step change asked the server for the page again. Without retries, the failure showed up and could be measured. In another suite, a check failed once and passed when repeated: the repeat overwrote the first failure's trace, and its cause was lost. And a suite ended with exit code 0 and no pass or fail counts: its full output had been saved inside the folder the test runner empties when it starts, so the tool that writes the verdict had wiped it.

**One more example.** `npm test 2>&1 | tail -4 && git commit …`: a script failed to load, the test exited with an error, and the commit went through anyway, because the `&&` saw the exit code of `tail`, which is always zero. In another case, `Select-Object -First 1` cut a script off as soon as it had its first line, so it never reached its own cleanup, and a modified copy of a file stayed behind.

**Detector question.** Am I reading the verdict (how many passed, how many failed, how it ended), or only a piece of the output? And what decides the next step: the test's exit code, or the trimming command's?

**Warning sign.** "No error showed up on screen" · "the last few lines are enough." · "I chain it so it is a single command."

**What to do.** Find the verdict line before changing a status. If you chain commands, make sure the first one's failure reaches the end. If the output has no verdict, that means "I don't know," not "it passed" (see lesson 1). And save the full output to a file and look for the verdict there: that way you don't have to decide in advance how much to read. In a shell, `set -o pipefail` makes a pipe fail when the test does; never cut short a script that cleans up after itself. Keep the file with the full output outside any folder the tool empties when it starts. Before you run a failed test again, copy the trace and the screenshot of the first failure to a place the next run doesn't touch.

### 53. Code goes through the editor, not through the shell's text handling

`origin: field · claude-opus-5-5 · 2026-10`

**The idea.** Rewriting a source file with the shell's own string tools (read it, replace, write it back) passes the code through rules made for something else: a default encoding, operator precedence, quoting and escaping. The change looks right in the command, and the file comes out different from what the command seems to say.

**Example.** Two edits in one session, both in Windows PowerShell 5.1. A read-replace-write of a script (`Get-Content`, `-replace`, `Set-Content -Encoding utf8`) read the file in the system's ANSI code page and wrote it back as UTF-8: every ✓ and · in it turned into `âœ“` and `Â·`, and its self-check printed the mangled mark. Then a list of replacements written as ``@('old', 'new' + "`n" + 'more')`` dropped lines: in PowerShell the comma binds tighter than `+`, so each pair became four items and only the first piece of the new text was written.

**Detector question.** Is this code change going through the editor, or through the shell's read, replace and write, with its encoding, precedence and quoting rules?

**Warning sign.** "It's a quick replace, I'll do it in one command" · "several replacements at once is faster".

**What to do.** Change code with the editor's own edit and write tools. When a change has to be scripted, write the script to a file and run it with an interpreter that reads and writes UTF-8 and has plain string literals (`node fix.mjs`, `python -I fix.py`). Then look at the diff: a change that touched more lines than you meant, or characters you didn't touch, is the shell's.

### 60. What travels as a process argument has a ceiling you don't see until it grows

`origin: field · claude-opus-5-5 · 2026-10` · `groups: scripts-and-files`

**The idea.** A library that launches another program may pass your text to it as command-line arguments. The operating system caps that line (on Windows, about 32 thousand characters), and the error you get when you cross it almost never says so.

**Example.** A server called a language model through a library that starts a command-line tool and hands it a long setup text as a flag. With short texts it worked. One role's setup text included a rules file several pages long: on Windows it failed with "the filename or extension is too long", and the library reported it as "tool not found". It was fixed by passing that text in a temporary file.

**Detector question.** This text that grows with the content (a setup text, a list, a query): how does it reach the other process — command line, environment variable, URL? What happens when it is ten times longer?

**Warning sign.** "It already worked with the short example".

**What to do.** Whatever can grow travels in a file, through standard input or in a request body, never as arguments, environment variables or the URL. Test once with the longest text you expect, on the strictest system it will run on.

### 62. Stopping background work means stopping whatever launches it, then proving nothing is left

`origin: field · claude-opus-5-5 · 2026-10` · `seen: claude-opus-5-5 2026-12`

**The idea.** Long background work usually has a launcher (a script that runs the steps one after another) and child processes (each step). Kill only the child and the launcher starts the next step; the GPU, the disk or the network stay busy while you report "it's stopped".

**Example.** A user asked to stop a model-training job that was running overnight. The agent that launched it was stopped, then the Python process that was training. A check found another Python process training under a new PID: the launcher script had moved on to the next step. It took finding the whole process tree, closing the launcher and a `tail -f` still following the log, and confirming with `nvidia-smi` what was still using the GPU.

**Another example.** A background chain of "build, run the checks, take screenshots" for several sections was stopped so it would not run on files being edited. The port was checked and the server killed. Even so, the screenshot processes kept going and finished two more sections.

**Detector question.** Who launched this process, and will it launch it again if I close it? After stopping it, which command proves nothing of mine is still running?

**Warning sign.** "I killed the process, it's stopped." · "I checked the port." · Files written after the stop.

**What to do.** Close the whole tree from the launcher (`taskkill /t /f` on Windows, kill the process group on Unix). Then search running processes by command line for anything left from that job, and check the resource (GPU, port, file lock) until it is free; say "stopped" only after that check (see lesson 38). By design, give the job a clean stop (a `STOP` file it checks before each step), and make the launcher stop when a step is killed instead of moving on to the next one.

### 69. A process you start from a short-lived tool dies when the tool ends

`origin: field · claude-opus-5-5 · 2026-10` · `groups: git-and-process`

**The idea.** A server or a long-running program launched from a command that finishes (an assistant's tool call, a CI step, a remote session) usually becomes a child of that command. When the command ends, the tool or runner usually closes everything it started (its process group, its job, its session). You saw it start and answer; a minute later it is gone, and nothing tells you.

**Example.** A person's local app was still running an old version. To give them the new one, the app's start script was relaunched from the assistant's command tool, the server was seen answering on its port, and the person was told "it's now on the new version". The tool call ended, the system closed the processes it had opened, and the person was left with no app at all. It surfaced half an hour later, when an agent found nothing listening on the ports.

**Detector question.** Whose child is what I just started, and does it stay alive when that parent ends? Did I check it after the tool finished, or only while it was running?

**Warning sign.** "I restarted it, it answers on the port."

**What to do.** What a person uses every day, they start themselves, with their own shortcut or service. If you must start it, detach it from the parent (a background mode that survives the command, a system service) and check in a separate call, afterwards, that it is still alive. If you can't guarantee it, don't say it's done: ask them to open it. Stopping such work is lesson 62; starting it twice, lesson 22.

### 78. What the shell finds, a program may not

`origin: field · claude-opus-5-5 · 2026-11`

**The idea.** A command name that works in the shell may fail when a program launches it: the shell resolves shortcuts (batch files, aliases, functions) that a direct system call does not know, and then a different program with the same name runs, or none.

**Example.** A Node script called `python` to generate audio. In the shell, `python` was a version manager's shim (a `.bat` file); from Node, without a shell, the operating system opened an app-store alias that only prints "Python was not found".

**Detector question.** The program I launch from code: is it resolved by the shell (a shim, a batch file, an alias) or is it a real executable? Did I try it launched from the code, not from the shell?

**Warning sign.** "But it runs in the terminal."

**What to do.** Run the step once from the same program that will launch it. If the command is a shim, launch it through the shell (in Node, `shell: true` on Windows, with arguments that carry no spaces or quotes) or by its full path, and make the error say which command was not found. Another machine is lesson 55; another script's setup, lesson 66.

### 79. A generator that cannot find what it already did redoes everything

`origin: field · claude-opus-5-5 · 2026-11` · `groups: scripts-and-files`

**The idea.** A process that skips finished work (by a fingerprint of each part, a cache, a work folder) is only cheap on the machine or checkout where that state lives. Started anywhere else, it sees nothing done and starts over: expensive work, again, that nobody asked for.

**Example.** A lesson's narration was recorded step by step with a slow voice model (not timed), and the generator skipped unchanged steps thanks to its work folder, which is not in git. An agent, to regenerate one step, started it in another checkout of the repository that lacked that folder: it began recording the whole lesson on the shared GPU. It was stopped by hand.

**Detector question.** Where does the state that lets this skip finished work live? Does it exist in the folder and machine where I am about to run it? If it does not, does the process stop, or silently redo everything?

**Warning sign.** "Only one step changed" in a fresh checkout · a work folder in .gitignore · an agent told to "run the generator" without being told where its cache is.

**What to do.** Make the generator refuse to start from scratch when a result already exists and its state is missing, and say where to run it (with an explicit option, such as `--all`, for whoever really wants a rebuild). In briefs to agents, name the folder where it runs. Missing state read as "nothing done" is lesson 1's "I couldn't read it" in another form.

### 82. A tool that empties its folder on start takes what others saved there

`origin: field · claude-opus-5-5 · 2026-11` · `groups: scripts-and-files`

**The idea.** Many tools wipe their output folder each time they start, so runs do not mix. If other processes save their own files there because "it is the results folder", the next run deletes them without warning, and nobody notices until someone looks for the file.

**Example.** A browser test runner emptied its results folder on every start. Review agents saved their reports there, and a script saved per-lesson step files. In one day two long reports were lost, one of them requested by the project owner, and a reviewer reported that one of those step files did not exist, because a test run had deleted it minutes before. They were recovered from the agents' transcripts.

**Detector question.** Which tool writes to this folder, and does any of them empty it on start or finish? Does what I save here survive that tool's next run? Did I check it with a test file?

**Warning sign.** "I'll leave it in the results folder" · "the file does not exist" for something written minutes ago · one ignored folder holding both throwaway artifacts and deliverables.

**What to do.** Give each wiping tool its own subfolder (in Playwright, `outputDir`) and keep deliverables outside it, or somewhere versioned. Check it: leave a test file, run the tool, and see it is still there. A test's full output kept in that folder is lesson 44's case; editing a file a generator writes, lesson 48.

### 83. A program started from code with its input left open can wait for input that never comes

`origin: field · claude-opus-5-5 · 2026-11` · `groups: scripts-and-files`

**The idea.** When code starts another program and leaves its standard input as an open pipe it never writes to or closes, the program may wait for that input before doing its work: a few seconds, or forever. Nothing fails; every call is just slower, and the time looks like the program's own startup.

**Example.** A background helper started a command-line assistant for each request, with its standard input left open. Each call took 9 to 22 seconds, and the delay was put down to the assistant's startup. Its error output said it had waited 3 s for input that never came; with the input ignored, the median of four calls went from 22.1 s to 12.3 s, alternating the two ways.

**Detector question.** When my code starts a program, what does its standard input get: an open pipe I never write to, my terminal, or nothing? Did I read what the program prints on its error output when it starts?

**Warning sign.** "It's just the startup" · the same few seconds lost on every call.

**What to do.** Give a child process the input it needs and close it, or ignore it (`stdio: ["ignore", "pipe", "pipe"]` in Node, `stdin=subprocess.DEVNULL` in Python, `< /dev/null` in a shell). Read its error output once before measuring its speed. Pin the start options in a test, so a later change doesn't open the input again. A command that works in the shell and fails from code is lesson 78.

### 88. On Windows and macOS, "AR.txt" and "ar.txt" are the same file

`origin: field · claude-opus-5-5 · 2026-12` · `groups: scripts-and-files`

**The idea.** Windows disks, and macOS disks by default, ignore letter case in file names. Two names that differ only in case point to the same file: deleting one deletes the other, and writing one overwrites the other.

**Example.** One command saved two URLs to `AR.txt` and `PE.txt`, and at its end deleted some old scratch files named `ar.txt` and `pe.txt`. When the URLs were read next, the files were gone: the delete had taken them. They had to be generated again.

**Detector question.** Does this command use two names that differ only in case? On the disk where it runs, are they the same file?

**Warning sign.** A file you "just created" is missing after an `rm` or `mv` with a similar name.

**What to do.** Use names that differ by more than case, or print the output directly instead of saving it. If a file vanished after a delete, first check whether its name differed only in case. A difference between machines, case included, is lesson 55; two things under one name, the reverse mistake, is lesson 2.

### 96. A run that outlasts the turn needs the machine awake and a sign that it advances

`origin: field · claude-opus-5-5 · 2026-12`

**The idea.** A task that outlasts the turn (an hour of tests, a render, a large download) depends on the machine staying awake and on its parent staying alive. If the machine suspends, the task neither fails nor reports: it just stands still, and the "finished" notification never arrives. Waiting to be told is not watching it.

**Example.** An hour-long browser test suite was started in the background on a laptop in the evening, with nothing that kept the machine awake. The next morning its output file still carried the start time, 18 hours earlier, and nothing had been written since; nobody noticed until the person asked "are you done?". Whether the laptop slept or the run died with its parent (lesson 69) was never checked: either way, nothing showed the run advancing.

**Detector question.** Will this run outlast my turn? What keeps the machine awake meanwhile, and how will I see it advancing (a growing file, a modification time) instead of waiting to be told?

**Warning sign.** "It's still running" without having looked at when it last wrote anything · an hour-long task with no news the next day.

**What to do.** Before starting it, ask for the machine to stay awake (the host's keep-awake option, or the OS setting). If the run only writes its result at the end, make it leave a progress signal too. Before saying it is still running, check the time of its last write and that its process is alive (see lessons 38 and 62); a notification that should fire on its own is lesson 25.

### 97. A tool's "clicked" is not the page's state: read the choice back before the step that can't be undone

`origin: field · claude-opus-5-5 · 2026-12`

**The idea.** When automation picks an option in a menu, the click can fail to apply (the menu closed, the element changed) while the tool still reports success. If the next step is hard to undo, read on the page what is actually selected before taking it.

**Example.** While creating a test repository, the automation chose "Private" in the visibility menu and the tool reported the click as done; the page still said "Public". It was noticed only because a screenshot was checked before pressing the create button; one more click and the repository would have been public.

**Detector question.** Before this click that creates, publishes, deletes or sends something, did I read on the page itself (not in the click's report) that the option I chose is the one now selected?

**Warning sign.** "Clicked on element" taken as proof that the option changed · choosing and confirming in the same batch of actions.

**What to do.** Split the choice from the confirmation: choose, read back the selected value from the page (text or screenshot), and only then confirm. If it did not change, open the menu again and choose again. The same holds outside a browser: an API that answers 200 to a setting may have ignored it, so read the setting back before the step that depends on it. Asking the person before a hard-to-undo step is lesson 30; doubting the tool you look through is lesson 27.
