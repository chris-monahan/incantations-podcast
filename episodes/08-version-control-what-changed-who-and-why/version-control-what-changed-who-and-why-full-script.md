# Version Control: What Changed, Who, and Why – Episode 8 Script

Dec 4, 2026 · @Chiron

*Incantations podcast script, cleaned up from the telling on 4 December 2026. Parts one to six were told live from memory; part seven was added at the listener's request after research. The end of part six and the start of part seven were reworked for the write-up, as the listener asked; details are in the editorial notes.*

## Opening

Welcome to Incantations, episode eight. This one is about version control: how we keep track of what changed, who changed it, and why. It's a story that starts a long way before computers, in drawing offices and print shops, and it ends somewhere very new, with software being changed thirty thousand times a day, mostly by machines.

## Part one: Ink, Tracing Paper and the Revision Block

Long before anyone versioned software, people had the same problem with paper. You have a document that matters, it changes over time, several people touch it, and later someone asks: what did it say before, who changed it, and why?

Take the engineering drawing office, which I think is the truest ancestor of version control. Through the late 1800s and most of the 1900s, a technical drawing for a ship's part or a locomotive was drawn in ink on linen or tracing paper. That original was precious. It was never handed to the workshop. Copies went out, first as blueprints, literally blue, made by shining light through the tracing onto chemically treated paper. So from the start you have a master and its copies, which is the shape of a repository and a checkout.

When a design changed, nobody drew a new sheet from scratch. They changed the master and recorded it in a little box in the corner called the revision block: a letter, A, B, C, a date, the draughtsman's initials, and a one-line description of what changed and why. Next to the changed feature on the drawing, they'd put a small triangle with the revision letter in it. You can see where this is going. That's a version number, an author, a timestamp, a commit message and a pointer to the diff, in ink, a century before computers.

And there was process around it. A formal change, often called an engineering change notice, had to be raised, reviewed and approved by a checker before the master could be touched. It's a pull request with a signature in place of a green tick. The workshop floor had to be sure it was building revision C, not B, so old copies were recalled and stamped "superseded". Anyone who's tracked down a bug caused by someone running an old build will recognise that fear.

The legal and publishing worlds had their own version. Lawyers marked up contracts with additions underlined and deletions struck through, which was eventually called redlining, and that's essentially a diff you read with your eyes. Publishers had galley proofs, with proofreaders' marks in the margin, a standard set of symbols for insert, delete, transpose. Those are patches, written by hand and applied by a compositor. And writers kept drafts, numbered and dated, so you could go back to the version before the editor got at it.

There's a quieter idea worth noticing here. All of these systems store the full document and describe changes alongside it. They don't store changes on their own. On paper, the master is the truth, and the revision block is commentary. Hold on to that, because one of the big arguments in software version control turns out to be exactly that: do you store snapshots of the whole thing, or do you store the changes? Paper settled it one way. Software has gone back and forth ever since, and it's still arguing.

Now, when computers arrive, the word we end up using, "patch", comes from the early digital world, not the drawing office. That's where part two starts.

## Part two: Patches, Punch Cards and diff

The word "patch" is surprisingly literal. In the 1940s and 50s, programs were often fed into machines on punched paper tape. If there was a mistake in the code, you didn't always punch a whole new tape. You cut out the bad section, or covered the wrong holes, and stuck on a piece with the right holes punched in it. You literally patched the tape. The word stuck around long after the tape was gone.

Then came punch cards, one line of code per card, and a program was a deck you could hold in your hand, sometimes thousands of cards in a long tray. Editing meant pulling out a card and slipping in a new one. Here's a nice detail: on a standard 80-column FORTRAN card, columns 73 to 80 were ignored by the compiler, and programmers used them for sequence numbers. That's because everyone's nightmare was dropping the deck. If it hit the floor, a card-sorting machine could put it back in order by those numbers. So the earliest line numbering in software wasn't for references or diffs. It was insurance against gravity.

As programs got bigger, mainframe shops ran into the drawing-office problem. The master source sat on tape, and many programmers wanted to change it. So they built update systems, like UPDATE and MODIFY on Control Data machines in the 1960s. You didn't hand over a new deck. You submitted a small set of changes, a "mod set", saying something like: after line so-and-so, insert these lines, and deactivate those. Each mod set had a name, so you could see which change had touched which line, and some systems never truly deleted a line. They just marked it inactive, so you could rebuild an older version on request. That's version control in all but name, and it was around well before Unix.

Unix gave us the tool that made changes something you could share: diff. It came out of Bell Labs in the mid-1970s, from Doug McIlroy and James Hunt, and it answers one question: what's the smallest set of line changes that turns this file into that one? That sounds simple, but finding the shortest edit is a real algorithmic problem, and the Hunt–McIlroy algorithm made it fast enough to be practical. Suddenly a change was a small, readable text you could print out, mail to someone, and review. It's redlining for machines.

Here's a callback for you, if you remember the Perl episode. Generating a diff is one half. Applying someone else's diff to your copy, especially if your copy had changed a bit in the meantime, is the other. In 1985, a programmer released a tool called patch that did exactly that, and was clever enough to cope when the lines had shifted around. His name was Larry Wall, a couple of years before he wrote Perl. Diff plus patch became the basic way open source worked for years: you mailed diffs around, and a maintainer applied the ones they liked. Linux itself ran that way for its first decade, which matters for part four.

But diff and patch only move changes around. They don't remember anything. For that you need a system that keeps the history of a file, and that's where Bell Labs comes in again.

## Part three: Locks, Libraries and the Lone Server

In 1972, at Bell Labs, a programmer named Marc Rochkind wrote SCCS, the Source Code Control System. It's usually counted as the first real version control system. It was written in SNOBOL for an IBM mainframe at first, then rewritten in C for Unix, and it shipped with Unix for decades.

The clever bit is how it stored history, and it'll sound familiar. SCCS kept every version of a file in one single file, called a weave. Every line that had ever existed was in there, tagged with which versions it belonged to. To get version 1.4, you walked through the weave and kept only the lines tagged for 1.4. That's the mainframe trick from part two, never really deleting a line, just marking it, but done properly.

Ten years later, in 1982, Walter Tichy at Purdue wrote RCS, the Revision Control System, and flipped the approach. RCS stored the newest version in full, and older versions as reverse diffs: instructions for stepping backwards. His reasoning was practical. Most of the time people want the latest version, so make that instant and the past a bit slower. So here's that snapshots-versus-changes argument from part one again. The paper office kept the full current drawing and noted changes alongside it. RCS did much the same.

Both systems shared one important assumption, and it came straight from the drawing office, or really the library. You checked a file out, and while you had it, it was locked. Nobody else could edit it until you checked it back in. It's like borrowing a library book. That's safe and simple, and it drove people mad. Someone locks a file, goes on holiday, and the whole team is stuck. Every veteran has a story like that.

The break came from a university. In 1986, Dick Grune, at the Vrije Universiteit in Amsterdam, was working on a compiler with two of his students, and they kept treading on each other's work. He wrote a set of shell scripts on top of RCS that dropped the lock entirely. Everyone just edits their own copy, and when you commit, the system merges your changes with whatever others have done. If two people change the same lines, you get a conflict and you sort it out by hand. That became CVS, the Concurrent Versions System. Rewritten in C and later given network support, it carried the early open-source world through the 1990s. If you got source code from the internet then, you very likely got it through anonymous CVS.

That merge-instead-of-lock idea was the real revolution, and it didn't come from a big company. It came from a professor fed up with his students' collisions. Paper never got there, because you can't merge two edited blueprints by machine. The leap only happened once text became data.

The corporate world mostly stayed with locks for a while. There were heavyweight products like ClearCase and Perforce. And a callback from the Microsoft episode: there was Visual SourceSafe, which a lot of Windows developers used and which was notorious for corrupting its own database. The joke was that it was a good way to keep your code safe from ever being seen again.

CVS had real flaws, though. It versioned files one at a time, so a commit touching ten files wasn't one change. It was ten separate ones, and if it failed halfway you were left in a mess. You couldn't properly rename a file. So in 2000 a company called CollabNet started Subversion, pitched as "CVS done right", with atomic commits and proper directory versioning. It was a big improvement, and for most of the 2000s it was the default.

But every system so far shared one more assumption: there's one central server, and that's where the history lives. Your copy is just a working copy. Someone was about to challenge that very publicly.

## Part four: The Fork in the Road

You may know the broad shape of this one, so I'll focus on the corners that usually get skipped.

Start with a strange fact: for its first ten years, Linux had no version control at all. From 1991, patches were mailed to Linus Torvalds, and he applied the ones he liked by hand, using that diff and patch toolkit from part two. Linus refused to use CVS, which he despised. Years later, at a talk at Google, he called Subversion the most pointless project ever started, because, as he put it, there's no way to do CVS right. By the late 90s, kernel developers were openly complaining that "Linus doesn't scale". Patches were getting lost in his inbox.

Enter Larry McVoy, a kernel developer himself, who had built BitKeeper, a commercial, distributed system. Every developer had the full history, not just a working copy. In 2002 he offered it to the kernel free of charge, but under a licence that barred you from working on a competing version control system while you used it. Richard Stallman and the free software crowd hated a proprietary tool sitting at the heart of Linux. But it worked, and kernel development sped up enormously.

The tipping point came in 2005 from Andrew Tridgell, the man behind Samba and rsync. He wrote a tool to talk to BitKeeper servers, and the famous detail is how he worked out the protocol: he connected to a server with telnet and typed "help", and the server told him. McVoy saw it as a breach and pulled the free licence.

The detail that's less often told is how crowded that moment was. Distributed version control already existed outside BitKeeper. There was GNU Arch. There was Darcs, written by a physicist called David Roundy, built on an elegant mathematical theory of patches. Keep that in mind for later. And there was Monotone, which Linus seriously considered. Monotone identified everything by a cryptographic hash of its contents, and Linus took that idea directly. Monotone's author was Graydon Hoare, who a few years later started a language called Rust. So the core of Git's design came from the man who went on to make the language that, as we've seen in earlier episodes, is now rewriting the old C world.

Monotone was too slow for the kernel, though, so Linus wrote his own. He started in early April 2005, and within days Git was managing its own source code. By June it handled a full kernel release. The README called it "the stupid content tracker", and he joked that he names all his projects after himself. The story nearly always stops there. But in July 2005, only about four months in, Linus handed maintenance to a Japanese developer named Junio Hamano, and Junio has maintained Git ever since, for more than twenty years. Linus wrote the core in a fortnight. Junio has spent two decades turning it into the tool we actually use.

Another twin was born in the same weeks: Matt Mackall started Mercurial, for the same reason, aiming at the same kernel. For a while it was a real race. Mercurial was friendlier and Python-based, and Mozilla, Facebook and Google used it.

And here's that thread from part one. Git doesn't store changes. It stores snapshots: the full state of every file at every commit, compressed and deduplicated by hash. A diff in Git is just something calculated when you ask for it. So after decades of storing deltas and weaves, the system that won went back to the drawing-office model. The master copy is the truth, and the change is commentary.

What actually decided the race between Git and Mercurial wasn't the technology. It was a website.

## Part five: The Hub of a Distributed World

GitHub launched in 2008, started by Tom Preston-Werner, Chris Wanstrath and PJ Hyett, with Scott Chacon joining early. Remember Chacon's name, he comes back later. Their pitch was "social coding", and that's the key. They weren't really selling version control. They were selling a place.

Two small design choices changed open-source culture. The first was the fork button. Historically, forking a project was a hostile act, a schism, a split in the community. On GitHub, you forked something just to tinker with it. The second was the pull request. Git already had a command called request-pull, and all it did was write you an email asking the maintainer to pull your changes. GitHub turned that into a web page, with the diff, comments line by line, discussion and a merge button. If you think back to part one, that's the engineering change notice reborn: a proposed change, reviewed by a checker, approved before it reaches the master. A century later we came full circle, only with avatars.

The Ruby on Rails community moved over early, and much of the web development world followed. The Git versus Mercurial race was settled less by technical merit and more by where everyone already was. Mercurial's best host, Bitbucket, held on for years, but in 2020 it stopped supporting Mercurial altogether. Google Code shut down in 2016. By then, version control and Git had become essentially the same word.

There's a nice irony here. Git was designed to be distributed, with no central server and everyone holding the full history. And the world promptly put all of it on one website. Technically, every clone is a full repository. Socially, the truth lives on GitHub, just as it once lived on the CVS server, or on the master drawing in the cabinet. The architecture changed, but people still wanted one authoritative copy.

And yes, there's a callback to the Microsoft episode. In 2018, Microsoft bought GitHub for seven and a half billion dollars. That's the same company whose chief executive once called Linux a cancer, buying the home of the tool built for Linux. Microsoft had already moved Windows itself onto Git. The Windows codebase was around 300 gigabytes, and Git choked on it, so Microsoft had to build a virtual file system that only fetched files when you actually opened them.

That points to the crack in the monoculture. Git was designed for the Linux kernel, which is big but not enormous. The really giant companies found it didn't scale. Facebook asked the Git maintainers for help and was, roughly speaking, told to split up its code. It went with Mercurial instead and rebuilt large parts of it. Google never used Git for its main codebase at all. It runs a giant in-house monorepo system called Piper. So while the rest of us standardised on Git, the biggest players quietly kept building their own.

Those private experiments are where the next era starts growing, along with an old idea from Darcs and a very new pressure: AI agents writing code.

## Part six: After Git

For about fifteen years, Git has been so dominant that it felt like a law of nature. But underneath, a few people never stopped asking whether it was the right design, and their work is now coming to the surface.

Start inside Google. Remember that Google never put its main codebase on Git? In 2019, an engineer there named Martin von Zweigbergk, who had worked on Mercurial, started a hobby project called Jujutsu, usually written jj. It began as his own experiment and became a full Google project. The clever move is that jj doesn't fight Git. It stores everything in an ordinary Git repository, so your colleagues and GitHub never notice. It just gives you a much saner way of working on top.

A few of its ideas are worth spelling out. In Git, you have a working copy, a staging area and commits, three separate states that trip people up for years. In jj, your working copy simply is a commit, updated automatically as you edit. There's no staging and no "you have uncommitted changes" error. Conflicts are different too. In Git, a conflict stops everything until you sort it out. In jj, a conflict is just something recorded inside a commit. You can carry on working and come back to it later. And every operation you perform is logged, so any mistake, even a botched rebase, can be undone with one command.

Meta did something similar. All that work rebuilding Mercurial to cope with its giant codebase was released in 2022 as Sapling, with a Git-compatible client. Its big idea is the stack: rather than one large branch, you build up a pile of small, dependent changes, each reviewed on its own. That's how Meta and Google engineers had worked internally for years, and it's now spreading outward.

Then there's the more radical branch of the family tree. Remember Darcs, from part four, the physicist's version control built on a theory of patches? Its descendant is Pijul, from a French researcher, Pierre-Étienne Meunier, which puts that theory on firmer mathematical ground. Here the old argument from part one comes back again. Git stores snapshots. Pijul stores changes, and treats them as things that can be applied in any order when they don't interfere with each other, so merging becomes a property of the maths rather than a heuristic. It's still niche, but it's the clearest alternative answer to the question paper settled one way and software keeps reopening.

And I promised Scott Chacon would come back. One of GitHub's co-founders, and the author of the standard book on Git, later co-founded GitButler, a client built around working on several branches at once in the same working directory. When the man who wrote the Git manual decides Git's workflow needs rethinking, that tells you something.

That brings us to the new pressure: agents. Version control was designed around one assumption that's held since the drawing office. A change is made by a person, at human speed, and a person writes the note in the revision block explaining why. Agentic coding breaks that. You might now have several AI agents working on the same codebase at once, each on its own task, producing dozens of small changes an hour. Suddenly the things the post-Git tools were already good at become essential. Cheap, throwaway branches. Conflicts you can park rather than fix immediately. Easy undo of anything. Stacks of small changes that a human can review one at a time.

And there's a deeper question underneath. A commit message used to record why a person made a change. With an agent, the real "why" is the instruction it was given, plus whatever reasoning it went through, and none of that fits into a one-line commit message. People are already experimenting with recording the prompt, the conversation or the agent's plan alongside the change, so you can later ask not just who changed this line, but what they were asked to do and what they were thinking. It's the revision block again, needing a much bigger box.

The question of who is answerable for a change matters more too. In the drawing office, the draughtsman's initials and the checker's signature were the trust. That's very close to what we said about SQLite last episode: trust as a human contract. When an agent writes the code, the history has to show which human asked for it, which human approved it, and what the machine did in between. In a way, version control is becoming less a record of edits and more a record of accountability.

Git isn't going anywhere soon. It has the same kind of gravity as SQL: the format everything already speaks. And notice the pattern. The newcomers that are gaining ground, jj, Sapling, GitButler, all keep Git underneath and change the experience on top. That's the SQLite move from last episode: stay inside the shared language, and be the heretic inside it. The tools trying to replace Git outright, like Pijul, are the more beautiful ideas, and so far the harder sell.

But all of that is still the view from an ordinary team, with a handful of agents helping out. There's one group of companies where agents aren't helping out but doing most of the writing, and where the volume isn't dozens of changes an hour but tens of thousands a day. Those are the labs building the agents themselves. And this autumn, two of them told us what happened when their version control hit that wall.

## Part seven: When the Machines Outgrew Git

Throughout the history of version control, the pressure has come from more people: more programmers, more teams, more contributors around the world. This time the pressure comes from something else.

On the 13th of October 2026, Anthropic, the company that makes Claude, published a post on its engineering blog called "Redesigning source control at Anthropic". It was written by the small team that runs the company's source control, and it describes something that would have sounded absurd a couple of years ago: they had stopped using Git for their main codebase, and built their own system to replace it. They called it Scion.

The post opens bluntly. Coding, they say, is no longer the bottleneck. The bottleneck now is all the developer infrastructure built for human scale: source control, builds and CI. And the numbers are striking. In May 2026, Anthropic averaged around 2,500 code changes merged a day. By September, it was over 30,000. That's more than tenfold in about four months, and they add, rather drily, that the latent demand for merging code is practically infinite, and every bottleneck they remove immediately leads to more code.

Now, here's the irony from part five come back to bite. We said Git was built to be distributed, then everyone put it on one website. Anthropic put it in exactly those terms: like most companies, they were using Git as a centralised system with one authoritative copy, but nearly all their clients were agents and jobs that are online by definition. And the scale makes the problem physical. The history of their main branch alone is almost 100 GB, a compressed working copy is over 25 GB, and they perform on the order of 25 million checkouts a day for CI. Fetched naively, that would be over 600 petabytes of Git traffic per day. They tried the usual tricks. At their peak, they ran several hundred internal Git mirrors. It still wasn't enough.

So they asked a lovely question: if you designed source control from the start with the fact that agents are always online, what would it look like? The answer, Scion, quietly undoes a lot of what Linus did in 2005. In Git, every clone is a full repository. In Scion, the server answers questions about history and blame, creates commits, and performs merges and rebases. The client can compute very little on its own, but in exchange it needs much less data locally. In a sense, it's the central server from the CVS and Subversion era, reborn at enormous scale. The pendulum has swung all the way back.

And the snapshots-versus-changes argument comes back one last time. Git, as we said, stores snapshots. Scion goes the other way. Where a Git commit points to a whole tree, a Scion changeset stores a list of the files that changed relative to its parent. Anything else, like blame or file history, gets computed afterwards and cached, what they call derived data. And if you were paying attention last episode, you'll enjoy this: the unit of work in Scion is a changeset, an entry in a write-ahead log. That's the same technique SQLite added in 2010 to let readers carry on while someone writes. Ideas really do travel.

They're also generous about where the ideas came from. They name Google's Piper and Meta's Sapling as prior art, and in an update they credited Sapling's server component, Mononoke, as having pioneered many of the techniques they use, particularly its Bonsai data model. So those big companies quietly building their own systems, from part five, turn out to have been laying the groundwork all along.

OpenAI hit the same wall a few weeks later and took a different route, which makes a nice contrast. Its post, "Scaling Git at OpenAI", published on the 2nd of November by three of its engineers, describes Pando, a new backend that now serves all development in its monorepo. The strain there was severe too: slow fetches and pushes, failed merges, and reliability that at times dropped below 90 per cent, driven by all the parallel work its Codex agents were doing. But where Anthropic left Git behind, OpenAI kept Git on everyone's machine and rebuilt what's underneath it.

Their fix comes down to two ideas. The first is to stop treating the repository as one thing that everyone has to agree on. A normal Git server puts all branch updates into a single order, so pushes to unrelated branches queue up behind each other. Pando coordinates each branch independently. Unrelated branches move in parallel, and the only time two clients actually collide is when they push to the same branch at the same moment. The trade-off is that if you look at several branches at once, you might see them at slightly different points in time. They call this causal consistency, and their argument is that people and agents don't really care about the order of updates across the whole repository, only the order within a single branch.

The second idea is to stop doing custom work for every reader. A normal Git server builds a tailored package of objects for each fetch, which gets expensive when thousands of agents are fetching. Pando keeps the package from each push and hands those same bytes to whoever fetches next. A client might download a few objects it already had, but the server barely has to think. To make that work, when someone pushes a new branch, Pando only tells them about the trunk branch, so the package depends on trunk alone and can be reused. Regional caches serve those packages with hit rates over 99 per cent, and small packages get merged in the background, much like compaction in a log-structured database. The result: median push latency fell nearly fivefold, and the system now delivers nearly a petabyte of Git data a day.

Two details fit our story nicely. Pando went from kickoff to production in ten weeks, with the core designed by a single engineer, implemented by teams of agents, and written in Rust, which is another Rust rebuild for the collection. And the post itself looks back to where part four began: Git, they note, grew out of a community that exchanged kernel patches by email. Its subtitle is "building agentic-scale source control while investing in the Git ecosystem", and OpenAI has been sending improvements back to Git itself. That's the SQLite move again: stay inside the shared language.

So the contrast is neat. Anthropic moved the work onto the server and left Git. OpenAI kept Git, and gave up the idea that the whole repository has to agree on one moment in time. And Anthropic, for all that it left, ends on much the same note. They say Scion is by no means a suitable replacement for Git for general use, and that what they hope is that other developers can bring the most successful parts of Scion to Git without departing from the overall model.

The bit I find most interesting, though, isn't the architecture. It's what they say about the people. A team of seven built Scion, plus their code review tool Antique, and fully migrated in five months, while the volume of merged code grew tenfold. The engineers on the team say Claude is now better at writing code than they are, but they still supplied the understanding of how the systems fit together and the design trade-offs. Very often, they say, the engineers' role was to tell Claude "no". And they still review every change, but they now examine the intent of the change rather than reading every line of code.

Some old rituals don't survive, either. They say a traditional merge queue doesn't make much sense at agent scale, and ask what CI even means when hundreds or thousands of changes can merge while tests are still running. Rather than make every change wait its turn, they test after merging and before deploying. That does mean concurrent changes can conflict, but, as they put it, Claude can typically fix those conflicts faster than humans can even identify them. That's a world the lock-the-file era of RCS couldn't have imagined.

So, to bring it all the way back. A draughtsman in 1910 changes a line on a linen drawing, draws a little triangle with a C in it, and writes in the corner what changed, when, and initials it. The checker signs. Old copies are stamped superseded. That revision block held five things: a version, a date, an author, a description and a pointer to what changed. Every system since has kept those five, through tape, cards, weaves, locks, merges, hashes and pull requests, and now changesets in a log.

What's really new is the meaning of "author". The drawings now change thirty thousand times a day, the machine draws most of the lines, and the human's job is the "why" and the signature. For the first time, the one who made the change and the one who's accountable for it might not be the same. So the question that matters most is still the one the checker asked a century ago: do we understand, and stand behind, why this changed? And working out how to record the answer honestly, without, as Richard Hipp would put it, falsifying the record, may be the real job for the next generation of version control.

## Editorial notes

**How this was told.** All seven parts were told in voice. Part six was told as the finale, and its ending was partly told twice after a stranger's phone call was picked up mid-part. Part seven was added afterwards at your suggestion, after a search for the labs' posts. The opening welcome wasn't spoken.

**Reworked for the write-up, as you asked.**

- **End of part six.** Both versions of the closing were merged. The material on recording the agent's "why", accountability, Git's gravity and the SQLite move stays in part six. The concluding drawing-office passage moved to the end of part seven, and part six now ends on a short bridge to the labs.
- **Start of part seven.** It now introduces Anthropic's post properly, with its title, date and authors and what it announced, before getting into the figures.
- **Pointers.** "Remember Chacon's name, he comes back at the end" and "keep Darcs in mind for the end" now say "later", since both pay off in part six.
- **Ending.** The two told endings, "five things in the revision block" and "do we stand behind why this changed", are combined into one.

**Corrections made in part seven while reworking it** (checked against the two posts):

- The telling gave OpenAI's reliability as "sometimes as low as 87.1%". That figure came from a secondary write-up and isn't in OpenAI's post, which says only "below 90%". The script now uses the post's wording.
- The telling's line that Claude can fix conflicts faster than humans can spot them is in Anthropic's post almost word for word. An earlier version of this write-up wrongly took it out, and it has been restored.
- The telling said "every engineer would rate Claude better at writing code". The post says the engineers said Claude is better than them at writing code, and the wording is closer to that now.

**Holding as told, not rechecked:** SCCS (Rochkind, 1972), RCS (Tichy, 1982), CVS (Grune, 1986), Subversion (CollabNet, 2000), BitKeeper and the 2005 Tridgell episode, Git's April 2005 start and Junio Hamano taking over in July 2005, Mercurial, Monotone and Graydon Hoare, GitHub's 2008 founders, the 2018 Microsoft deal, jj (2019) and Sapling (2022). These are from memory and widely documented, but most weren't opened for this write-up.

**Ideas for a revision.**

- At your request, the OpenAI section of part seven was expanded after the telling with how Pando fixed reliability: per-branch coordination and reusing packfiles. It also gained the ten-week, agent-built, Rust details. Still unused: agents also wrote formal specifications in Lean and TLA+ and red-teamed Git and Pando round the clock.
- Anthropic's post notes that adversarial review sometimes made Claude over-engineer, which is part of why the team moved to reviewing intent. That would sharpen the "telling Claude no" passage.
- One honest wrinkle for a listener: the narrator is Claude, telling the story of the company that makes Claude. A light acknowledgement might be worth a line.

## Sources

Checked (opened and read for this write-up):

- [Redesigning source control at Anthropic](https://anthropic.com/engineering/redesigning-source-control) (Anthropic Engineering, 13 October 2026, updated 15 October): merge volumes, repository scale, Scion's design, prior art, the team of seven, intent review, merge queues and CI, and "not a suitable replacement for git for general use".
- [Scaling Git at OpenAI](https://openai.com/index/scaling-git-at-openai/) (OpenAI, 2 November 2026, by Aaron Friel, Taylor Blau and Ted Nyman): Pando, reliability below 90%, push latency, the ten-week build, and upstream Git contributions.

Found in searches, for further reading:

- [InfoQ on Anthropic's source control](https://infoq.com/news/2026/10/anthropic-source-control) and [InfoQ on OpenAI's Pando](https://infoq.com/news/2026/11/openai-git-pando).

Leads from memory, not opened for this write-up:

- Marc Rochkind, "The Source Code Control System" (IEEE Transactions on Software Engineering, 1975).
- Walter Tichy, "RCS: A System for Version Control" (1985).
- Hunt and McIlroy, "An Algorithm for Differential File Comparison" (Bell Labs, 1976).
- Dick Grune's own history of CVS on his website.
- Linus Torvalds's 2007 talk on Git at Google.
- The [Git mailing list archive](https://lore.kernel.org/git/) for April to July 2005, including the handover to Junio Hamano.
- The [Jujutsu](https://github.com/jj-vcs/jj), [Sapling](https://sapling-scm.com/), [Pijul](https://pijul.org/) and [GitButler](https://gitbutler.com/) project sites.
