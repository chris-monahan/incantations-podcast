# SQLite: The Database That Competes with fopen – Episode 7 Script

Dec 4, 2026 · @Chiron

*Incantations podcast script, cleaned up from the telling on 4 December 2026. Told live from memory, then fact-checked against the main sources; corrections are listed in the editorial notes.*

## Opening

Welcome to Incantations, episode seven. This one is about SQLite, the little database that's probably running in more places than any other piece of database software in the world, and that almost nobody notices. It's a quieter story than Oracle. There's no boardroom drama. It's really the story of one stubborn, principled man and a handful of colleagues, and how a side project written for a warship ended up in your pocket.

## Part one: A Database on a Destroyer

Picture the year 2000, a man named D. Richard Hipp, who goes by Richard, and a United States Navy destroyer. Hipp isn't a database person. He has a PhD in computational linguistics, and he runs a small consultancy out of Charlotte, North Carolina. He's doing contract work for General Dynamics on damage-control software for a guided-missile destroyer: the system that helps the crew track what's happening on a ship that might be on fire, flooding, or under attack.

The software ran on top of a proper database server, Informix. Now and then that server would go down. When it did, the damage-control program couldn't start, and the operator just got an error dialog. You can see the problem. On a warship, in the middle of a crisis, "please contact your database administrator" is not a useful message.

Hipp's thought was disarmingly simple. Why does this program need a separate server at all? All it wants is to store some structured data and query it with SQL. Why not have the database be a library, compiled straight into the program, reading and writing an ordinary file on disk? Then there's no server to fail, no administrator, and nothing to configure.

So that's the seed, and he wrote the first version over the spring of 2000, while the government contract was paused during a budget gap. He later put the whole idea in a single line that's become the project's creed: SQLite doesn't compete with Oracle or Postgres. It competes with fopen, the humble C function you use to open a plain file.

Which leaves the question of how a side project like that ended up on billions of devices.

## Part two: The Blessing and the Amalgamation

When Hipp wrote SQLite, he wasn't really aiming it at C programmers. He was a big fan of Tcl, the scripting language, and SQLite started life as a Tcl extension. Even now, the huge test suite that keeps it honest is written largely in Tcl. That's a nice little echo of the scripting versus application languages thread from earlier episodes. A tool built to serve a scripting language ended up quietly underneath almost everything.

Then he did something unusual with the licence: he didn't use one. SQLite isn't under GPL, MIT or BSD. It's in the public domain. Instead of a licence, the top of every source file carries a short blessing, something like: may you do good and not evil, may you find forgiveness for yourself and forgive others, may you share freely, never taking more than you give. That isn't a legal clause. It's closer to a prayer, and it tells you a lot about the man.

The public domain choice mattered more than it looks. If you were a company lawyer at Apple, Nokia or Adobe, there was nothing to vet, no attribution rules, and no copyleft to worry about. You just took the file and shipped it. And Hipp made taking it ridiculously easy with what's called the amalgamation: the whole database engine, around a quarter of a million lines of C, combined into one giant source file. You drop it into your project, compile it, and you have a SQL database.

Now, if you've been following along, one of the early big adopters will ring a bell. Around 2004, PHP 5 shipped with SQLite bundled in, so plenty of web developers met it there first, back in the era we covered in the PHP episode. After that it spread fast. Firefox used it to store bookmarks and history. Apple put it into macOS and then the iPhone, under Core Data, Mail and Messages. Symbian and Nokia used it. And when Android arrived, SQLite became the default way for an app to store anything.

That's how you get to the claim the project makes, quite believably, that SQLite is the most widely deployed database engine in the world, and possibly one of the most widely deployed pieces of software of any kind. There are likely several copies in the phone in your pocket right now, and probably more than one in your browser.

The interesting question is how a three-person outfit in North Carolina keeps code like that trustworthy when it's running on billions of devices and inside aircraft. That's where the story gets genuinely unusual.

## Part three: Tested Like an Aircraft

It began with an aviation customer. Around the late 2000s, a company building avionics wanted to use SQLite, and software that flies on aircraft has to meet a standard called DO-178B. Its toughest level asks for something called MC/DC coverage, short for modified condition/decision coverage. In plain terms, every condition in every branch of the code has to be shown, by an actual test, to independently affect the outcome. A test that merely runs a line doesn't count. You have to prove each decision can go each way and that it matters.

Most open-source projects never come close to that. Hipp decided to go all the way. He has said it took about a year of grinding, mostly unglamorous work, and that he expected it to be pure compliance box-ticking. What surprised him was that it changed the project. Once they had full branch coverage, bugs that once slipped into releases mostly stopped appearing. They could restructure and optimise deep internals with real confidence, because the tests would catch anything they broke.

So today the testing dwarfs the product. Next to the library code sit test suites hundreds of times larger. One of them, TH3, is proprietary, and it's part of how they make a living. They also run tests that simulate running out of memory at every possible allocation, I/O failing at every possible point, and the power being cut in the middle of a write, then check that the database comes back intact. That traces straight back to the destroyer. The whole point was software that keeps working when everything around it is going wrong.

Which raises the money question. If the code is public domain, how do three people pay the bills? Mostly through the SQLite Consortium, a membership where big users pay serious annual fees for support and a direct line to the developers. Over the years it's included names like Mozilla, Adobe and Bloomberg, and they also sell support contracts and some proprietary extensions. The developers have publicly committed to supporting SQLite through the year 2050, and they keep the file format stable and backwards-compatible with that in mind. Archives take it seriously too: the US Library of Congress lists the SQLite file format as a recommended format for preserving datasets.

That brings us to the opinionated part. SQLite is open source, but it isn't open contribution. They don't take outside patches. You can report bugs and suggest ideas, but the code is written by the core team. Part of the reason is that public domain status only holds if every line is genuinely free of anyone else's copyright. The other part is control: you can't hold that testing standard if strangers are merging code.

And the independence goes further. They don't use Git. They wrote their own version control system. They don't use yacc or bison. They wrote their own parser generator.

## Part four: Building Everything Yourself

Let's start with the version control system, because it shows the SQLite mindset nicely. Around 2006, the project was on CVS, like a lot of open source back then, and Hipp wanted something better. Git had only just appeared and Mercurial was brand new. So he wrote his own, called Fossil.

Here's the twist: a Fossil repository is a single SQLite database file. The tool for managing SQLite's source history is itself stored in SQLite, and the two have kept each other honest ever since. Fossil is also more than version control. In one small program you get the code history plus a bug tracker, a wiki, a forum and a built-in web interface. It's essentially your own self-hosted GitHub in a single executable, years before GitHub was a household name.

Hipp has strong views on Git, and he's written about them at length. His main objection is philosophical. Git lets you rewrite history: rebase, squash and tidy it so it looks like you never made a mistake. Fossil deliberately makes that hard. To Hipp, the history of a project is a record of what actually happened, and you don't falsify a record. You can probably see the same instinct that produced the testing regime: what matters is reliability and an honest account of events, not looking polished.

The parser generator story is similar. Most SQL engines build their parser with yacc or bison, the classic Unix tools. Hipp wrote his own, called Lemon, which he'd started back in his graduate school days. It produces parsers that are thread-safe and reentrant, and it avoided some headaches the standard tools caused. It still parses every SQL statement SQLite handles. So if you've run a query on your phone today, it went through a parser built by a tool made by one man.

You might suspect it's not-invented-here syndrome, plain stubbornness. But there's a logic to it. If you've promised to support something until 2050 and you're testing every branch, every outside dependency is a promise someone else has to keep for you. Owning the whole stack means nobody can break it out from under you.

That same independence led to the oddest episode in the project's history. In 2018, a client's procurement process required SQLite to have a code of conduct, the kind that by then was standard on open-source projects. Hipp didn't adopt the usual Contributor Covenant. He reached back about fifteen hundred years to the Rule of Saint Benedict, the guide written for monks in the sixth century, and took its list of "instruments of good works". It included lines like not murdering, not committing adultery, and loving chastity, along with a lot about humility and not grumbling.

You can imagine how that went over on Hacker News and Twitter. Some people were baffled, some were angry, and some thought it was a deliberate provocation. Hipp's position was fairly calm: the project takes no outside contributions, so it's a statement of how the core developers themselves try to conduct themselves, not a rulebook for a community. It was later relabelled a code of ethics, and a more conventional code of conduct was added for the forums. It fits the man, though: the blessing in the source code, the monk's rule, the refusal to rewrite history. It's a consistent worldview, whatever you make of it.

## Part five: A Heretic Inside the Church

There's a nice contrast in this man. He holds some things very sacred, in a human and even spiritual way, while committing a kind of tech heresy of his own in his work. And that's really the theme of this part.

Ask a database veteran what makes a proper SQL database, and you'll get a familiar list. A server that manages connections. Strict data types, so a column declared as an integer only ever holds integers. Lots of users writing at the same time. Careful administration. SQLite rejects nearly all of it while still speaking SQL fluently.

Take types, which is the heresy that upsets purists most. In Postgres or Oracle, if you declare a column as an integer and try to store the word "banana", the database refuses. SQLite will usually store the banana. Each column has what it calls a type affinity, a preference. If you put the text "42" into an integer column, it helpfully converts it to the number 42. But if the value can't be converted, it keeps it as it is. The type belongs to each individual value rather than to the column. Hipp has defended this for years, arguing that it's closer to how scripting languages like Tcl treat data, and it suits the programs that embed it. Fittingly, it was only in 2021 that he added an opt-in STRICT mode for people who want the traditional behaviour, and true to form it's opt-in, not the default.

Then there's concurrency. A big server database lets hundreds of users write at once. SQLite, for most of its life, allowed exactly one writer at a time, locking the whole file. To a database person that sounds absurd. But think about the actual job: a phone app, a browser's history, a desktop program's settings. There's usually only one writer anyway. In 2010 a mode called write-ahead logging arrived, letting readers carry on while someone writes, which removed most of the remaining pain without abandoning the simplicity.

And remember the creed about competing with fopen? Hipp pushed that further with an idea he calls SQLite as an application file format. Instead of every program inventing its own custom binary format for its saved documents, or zipping up a folder of XML files the way office documents do, why not just make the document a SQLite database? You get transactions, so a crash halfway through saving doesn't corrupt your file. You can update one small piece without rewriting the whole thing. And any programmer with any language can open it and look inside. The project even published measurements showing that, for lots of small blobs, reading them from SQLite can be faster than reading them as separate files from the filesystem. Faster than the filesystem, which the filesystem people did not enjoy hearing.

Now, if you heard the databases episode, you'll remember where MongoDB came in. Around 2009, the NoSQL movement looked at the same heavy relational world and decided to throw it all out, SQL included. MongoDB stored loose documents with no fixed schema and no joins, and promised developers freedom. It was a revolution from outside the church. SQLite had already been doing a quieter version of the same thing from the inside: loose typing, no server, no administrator, a database that's just a file. But it kept the shared language. It kept SQL, so every developer already knew how to use it, every tool understood it, and every skill transferred.

And you could argue history sided with the quiet heretic. MongoDB spent the following decade gradually adding back much of what it had thrown out: transactions, schema validation, a kind of join, even SQL-ish query layers. SQLite, meanwhile, just kept spreading. Which brings it back to the man. He's deeply conservative about the things he considers sacred: an honest history, a promise kept until 2050, a blessing at the top of every file. And he's completely irreverent about the things the industry considers sacred. That combination is really the whole story of SQLite.

## Part six: The Second Life

For most of its life, SQLite was the database you used on a device. The serious web work went to Postgres or MySQL on a server. Over the last few years that has shifted in some surprising ways.

Start with the browser, where there's a lovely irony. Back around 2009, browsers shipped a feature called Web SQL, which let web pages use a real SQL database. Every browser that implemented it simply used SQLite underneath. That turned out to be the problem. Web standards need at least two independent implementations, and the W3C's view was that the standard would effectively be "whatever SQLite does, bugs included". So around 2010 they abandoned it, and the web was steered toward a different storage API, IndexedDB. SQLite was too successful to become a standard.

It came back in through a side door anyway. With WebAssembly, you can compile C to run inside a browser, and in 2022 the SQLite team released an official WebAssembly build. Paired with a newer browser storage feature, it lets a web page run real SQLite with persistent storage. The database thrown out of the standard now runs in the browser more or less on its own terms.

Then there's the server side, the place SQLite was never meant to go. In 2021, a developer named Ben Johnson released Litestream, a tool that continuously streams SQLite's changes, that write-ahead log from part five, to cloud storage like Amazon S3. Suddenly a single-server app could use SQLite with real backups and recovery. Fly.io hired him and built more along those lines. Cloudflare built its D1 database on SQLite. And the Ruby on Rails world, with Rails 8 in 2024, put a lot of effort into making SQLite a proper production option rather than just a development toy. Part of the reason is that servers got very fast and disks got very quick, so for a lot of apps one machine and one file is genuinely enough, and you skip the network trip to a database server entirely.

Now, the fork. Remember the closed-contribution model, the fact that nobody outside the core team can get code in? In 2022, a company now called Turso forked SQLite as libSQL, explicitly an open-contribution version, adding features for replication and server use that the core team wasn't going to accept. And then in 2024 they went further, starting a full rewrite of SQLite in Rust. Here's a nice callback, if you caught it in the PHP episode: that's the same pattern as Laravel Rust, an old, beloved C-world foundation being rebuilt in Rust for a new era. Whether either rewrite earns the trust the original has is a long story yet to be told. That trust took twenty-five years and a test suite hundreds of times the size of the code.

And through all of this, the original just carries on, run by the same handful of people in North Carolina, releasing steadily, with a blessing at the top of each file and a promise that runs to 2050.

So, to come back to where we started: a destroyer, a database server that went down, and a damage-control program showing an error dialog at exactly the wrong moment. Richard Hipp's answer was to take the server away, so there was nothing left to fail. A quarter of a century later, that idea is sitting in your phone, your browser, your car, and very likely in an aircraft overhead. Not because it won a war with Oracle, but because it never tried to. It only ever set out to beat fopen.

## Editorial notes

**How this was told.** Parts one and two were told live in the text chat. Parts three and four were read back in voice mode after two cut-offs, and part four was told twice; the script keeps the version read in voice. Parts five and six were told live in voice. The opening welcome was not spoken and was added for the write-up.

**Tangent woven in.** Your remark, during the telling, that Hipp holds some things sacred in a human and spiritual way while committing a tech heresy of his own, now opens part five, and the episode's closing thought rests on it.

**Corrections and refinements from the fact-check** (not applied to the script, which is as told):

- Part one: Hipp's contract was with Bath Iron Works, the shipbuilder (a General Dynamics company), and the ship was the USS Oscar Austin (DDG-79). The program helped crews work out which valves to close after a pipe burst. Naming the ship would add texture.
- Part two: "a quarter of a million lines" is roughly right for the amalgamation file with comments. The project's own count for the library is about 156,000 lines of actual code (as of version 3.42, 2023).
- Part three: the avionics customer was Rockwell Collins. The project's figure for the test code is about 590 times the library code, so "hundreds of times larger" holds. Hipp has said TH3 has sold no copies, so "part of how they make a living" overstates it: it's mainly a tool for consortium members and the team's own use.
- Part three: the Consortium's founding members were Mozilla, Symbian and Adobe. It was Symbian's idea, to reduce the risk of everything resting on Hipp.
- Part four: SQLite's official page says the code was adopted to fill in the "code of conduct" box on supplier forms, then renamed a code of ethics. The "more conventional code of conduct for the forums" is a lead to verify; the page doesn't mention one.
- Part four: Fossil was started around 2006 to 2007, and SQLite moved from CVS to Fossil in 2009.

**Ideas for a revision.**

- Earlier adopters missing from the telling: Motorola paid for SQLite in a phone OS around 2001 to 2002, Hipp's first big contract, and Symbian picked it after a bake-off against nine other engines. Hipp tells these well in the CoRecursive interview, and they would give part two a human moment.
- Hipp's own view of Git is more generous than the telling suggests: he calls it perfectly designed for the Linux kernel, just not for a small team like his. Worth a sentence for balance.
- Version control is still on the shortlist as its own episode. Fossil versus Git, and rewriting history versus keeping an honest record, would make a natural bridge.

## Sources

Checked (opened and read for this write-up):

- [CoRecursive #066: The Untold Story of SQLite, with Richard Hipp](https://corecursive.com/066-SQLite-with-richard-hipp/): the destroyer, Informix, the 2000 funding gap, Motorola, Symbian, the Consortium, Rockwell Collins and MC/DC, Fossil.
- [How SQLite Is Tested](https://www.sqlite.org/testing.html): library and test-code sizes, the four test harnesses, 100% MC/DC.
- [SQLite Code of Ethics](https://sqlite.org/codeofethics.html): the history of the Benedictine code and its renaming.

Found in searches, worth opening to verify specific lines:

- [SQLite Long-Term Support](https://sqlite.org/lts.html): the commitment to 2050.
- [LoC Recommended Storage Format](https://sqlite.org/locrsf.html) and the [Library of Congress format description](https://www.loc.gov/preservation/digital/formats/fdd/fdd000461.shtml).
- [Church Times, October 2018](https://www.churchtimes.co.uk/articles/2018/26-october/news/uk/software-firm-pastes-the-rule-of-st-benedict-into-its-code-of-conduct): press coverage of the code of conduct.
- [Web SQL Database (W3C note)](https://www.w3.org/TR/webdatabase/) and [Chrome's deprecation post](https://developer.chrome.com/blog/deprecating-web-sql/): why Web SQL was abandoned.
- [Introducing Limbo: a complete rewrite of SQLite in Rust](https://turso.tech/blog/introducing-limbo-a-complete-rewrite-of-sqlite-in-rust) (Turso, December 2024).

Leads from memory, not yet checked: [When to use SQLite](https://www.sqlite.org/whentouse.html) (the fopen line), [SQLite as an application file format](https://www.sqlite.org/appfileformat.html), [35% faster than the filesystem](https://www.sqlite.org/fasterthanfs.html), [Datatypes in SQLite](https://www.sqlite.org/datatype3.html) and [STRICT tables](https://www.sqlite.org/stricttables.html) (3.37, 2021), [write-ahead logging](https://www.sqlite.org/wal.html) (3.7.0, 2010), [the official WebAssembly build](https://sqlite.org/wasm) (3.40, 2022), Litestream's 2021 launch, Cloudflare D1, and Rails 8's SQLite work.

## Further ideas

**Trust as a feature, held by people rather than the machine**

- Your idea, raised after the telling: trust is one of SQLite's real features, and the interesting part is how it's achieved. Rust, or a strictly typed database, builds trust into the machine: the compiler or the database won't let you do the wrong thing. SQLite does nearly the opposite. It will store a banana in an integer column, and its trust rests on a human contract instead: a small team who answer for every line, a promise to support it until 2050, and a test suite only they hold.
- TH3 is the key example, and it corrects the telling's line that it's part of how they make a living. TH3 (Test Harness 3) is written in plain C rather than Tcl, so it can run on the actual embedded device against the exact compiled binary that ships. In avionics you have to show that the code that flies is tested, not just the source, and TH3 is what gives 100% branch and MC/DC coverage of that shipped code. Hipp has said it has sold no copies. It's kept proprietary because it's the team's edge: anyone can copy the public domain code, but without TH3 nobody else can vouch for a modified version to that standard. So it isn't a product. It's the reason customers trust the team and keep funding the Consortium.
- It ties back to the blessing and the code of ethics: the whole project runs on people keeping their word.
- Where it could go: a thread through parts three to five in a revision, or an angle for a later episode on trust in software, set against Rust and type systems.
