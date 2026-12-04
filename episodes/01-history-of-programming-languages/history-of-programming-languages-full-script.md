# The History of Programming Languages — Episode 1

*Podcast script, cleaned-up draft*

## Introduction

Welcome to episode one. Today we're exploring the history of programming languages, and rather than marching through a timeline, we're going to dig into a handful of moments where someone had a strange idea that ended up shaping how all of us write code. Along the way we'll meet a compiler nobody believed in, a thought experiment that accidentally became a language, an operating system smuggled in as a word processor, and a language written in ten days that now runs the web.

## Chapter 1: The Compiler Nobody Believed In

We start in the early 1950s, with a problem that sounds absurd now. Programming a computer meant writing machine code — raw numbers — or at best assembly, which was those same numbers with short names attached. Every program was handcrafted for one specific machine.

Most experts thought it simply had to be that way. They saw programming as a craft, almost an art, and assumed no automatic translator could ever produce code as efficient as a skilled human could. Computer time was enormously expensive, so efficiency was everything.

Enter Grace Hopper. Working on the UNIVAC, she kept asking an awkward question: why can't the computer do the tedious translation work itself? In 1952 she built what she called a compiler, the A-0 system. It was crude by modern standards — more a way of stitching together prewritten routines — but the idea was radical. When she pitched it, she was reportedly told that computers couldn't do that, because computers only did arithmetic. Her answer, in essence, was that translation is just symbol manipulation, and symbols are exactly what computers are good at.

Meanwhile at IBM, John Backus had a more personal motivation. He later admitted he was simply lazy: he hated the slog of hand-coding. In 1954 he led a small team to build FORTRAN, short for Formula Translation. The sceptics' objection was clear: generated code would be slow, so nobody would use it. Backus took that seriously. His team spent about three years obsessing over optimisation, and when FORTRAN shipped in 1957, its compiled code was often nearly as fast as hand-written assembly. That's what won people over. Programs that took weeks to write now took days, and scientists and engineers could program without being machine specialists.

Here's the twist: the most important feature of FORTRAN wasn't really the language. It was the proof that a compiler could be trusted. Every language since — C, Python, TypeScript — rests on that bet.

## Chapter 2: Lisp, the Accidental Language

It's 1958. FORTRAN is the hot new thing, and over at MIT a mathematician called John McCarthy is working on something quite different: artificial intelligence — a phrase he had coined only a couple of years earlier. His problem was that FORTRAN was built for crunching numbers, and AI wasn't really about numbers. It was about symbols: lists of facts, rules and reasoning. So he designed a language around manipulating lists, and called it Lisp, for List Processing.

Here's where it gets strange. McCarthy wasn't initially trying to build a practical tool. He was writing a theoretical paper showing how you could describe computation itself with a tiny handful of operations. As part of it he wrote a function called `eval`, which could take a Lisp expression and work out its result — a Lisp interpreter, written in Lisp, on paper. A graduate student, Steve Russell, looked at it and said, more or less, "Why don't I just program that?" McCarthy reportedly told him he was confusing theory with practice. Russell did it anyway, hand-translating `eval` into machine code, and suddenly there was a working Lisp interpreter. A thought experiment had accidentally become a real language.

What makes Lisp remarkable is how much it got right decades early.

**Garbage collection.** In most languages of the era you managed memory yourself, asking for it and handing it back; get it wrong and your program crashed or slowly leaked. Lisp simply cleaned up memory that was no longer in use. People thought it was wasteful. Today practically every language you'd reach for — JavaScript, Python, Java, C# — does exactly that.

**Functions as values.** You could pass a function into another function, return one, or store it in a list. Every time you write a `map` or a `filter` with an arrow function, you're using an idea that's been in Lisp since the late fifties. Lisp also gave us the conditional expression — if-then-else as something that produces a value — and recursion as a natural way of thinking.

**Code as data.** Lisp code is written as lists, in the same form as its data. That's why it's famous for all those brackets. It sounds like a quirk, but it means Lisp programs can easily write and rewrite other Lisp programs. That gave rise to macros, which let programmers extend the language itself — and people still argue no mainstream language has fully caught up.

So by around 1960 we have two families. FORTRAN: practical, fast, close to the machine. Lisp: elegant, abstract, close to mathematics. Much of the history since is a tug of war between those two instincts.

## Chapter 3: Multics, Unix and C

### The road not taken: Multics

The story of C really begins with an operating system that usually gets brushed aside: Multics. Started around 1964–65 under Fernando Corbató at MIT's Project MAC, with General Electric building custom hardware (the GE-645) and Bell Labs as a partner, Multics had a grand vision: computing as a utility. You'd plug into a central machine the way you plug into the electricity grid, and it would run continuously, serve many people safely, and never go down.

Multics is often remembered as a failure, but many of its ideas weren't wrong — they were early.

**A single-level store.** In Multics there was no real difference between a file and memory. A file was a *segment*, mapped straight into your address space when you used it. You didn't open a file, read bytes into a buffer and write them back; you simply referred to the data, and the system paged it between disk and memory. Unix took the opposite path — a file is a stream of bytes you read and write through system calls — which is simpler, but it's why we still shuffle data between disk and memory by hand. The Multics idea survives today in memory-mapped files, but as an optional extra rather than the foundation.

**Dynamic linking.** Programs linked to shared code at the moment they first called it, while running. Update a shared routine and everyone got the new version. Early Unix linked everything statically; shared libraries arrived years later, essentially rediscovering what Multics already had.

**Serious security.** Multics had hardware-enforced protection rings — concentric levels of privilege, with code crossing between them only through controlled gates — and access control lists on every segment. Unix reduced this to two levels, kernel and user, and the familiar read/write/execute bits for owner, group and everyone else: far easier, but far coarser.

**A high-level systems language.** Multics was written in PL/I, years before Unix moved to C. The idea wasn't new; it was just painful, because PL/I was enormous and its compiler arrived late and slow — a major reason Multics ran over schedule.

And Multics didn't actually die. Honeywell sold it commercially, it earned one of the highest security ratings of its era in 1985, and the last Multics machine, at the Canadian Department of National Defence in Halifax, was only switched off in 2000.

But by 1969, Bell Labs had had enough of the delays and pulled out.

### A summer project called Unix

That left Ken Thompson and Dennis Ritchie without a project — and with a fondness for the comfortable environment Multics had promised. Thompson found a little-used, already outdated PDP-7 and started writing tools for it in assembly, partly so he could run a space travel game he'd written. Then came a famous stroke of luck: in the summer of 1969 his wife took their baby son to visit family for about three weeks. Thompson reckoned he needed a kernel, a shell, an editor and an assembler, and gave himself roughly a week for each. By the time she returned, he had the bones of an operating system. Multics had taken years and hundreds of people; Unix began as one person's summer project.

The name was a joke. Brian Kernighan suggested *Unics* — a pun on Multics, meaning one simple system rather than a sprawling multiple one. The spelling later became Unix.

The next problem was money. Having just been burned by Multics, management weren't keen to fund another operating system. So the team pitched a text-processing system for the patent department, and got a new PDP-11 in 1970. They delivered formatting tools for the patent lawyers — the ancestors of roff and troff — while Unix quietly grew on the new machine. In effect, Unix was smuggled in as a word processor.

In 1971 the first *Unix Programmer's Manual* appeared, and the system took recognisable shape: a hierarchical file system (borrowed from Multics), devices treated like files, terse commands, and a shell that was just an ordinary user program — another Multics inheritance. Then in 1973 came pipes. Doug McIlroy had pushed for years for programs to connect "like a garden hose", one program's output feeding straight into the next. Thompson finally implemented it, reportedly in a single night, and the Unix philosophy was born: small programs that do one thing well and work together, using plain text as the common language.

You could say Unix kept Multics's surface and cut its depth — and the industry spent the following decades bolting that depth back on.

### From BCPL to B to C

The language lineage has its own detour through Britain. BCPL, designed by Martin Richards in Cambridge, was beautifully minimal, with exactly one data type: the machine word. Numbers, characters and addresses were all just words. Thompson stripped BCPL down further to fit the PDP-7's tiny memory and called the result B, also typeless.

The PDP-11 broke that model. It could address individual bytes and had data of different sizes, so "everything is a word" no longer fitted the machine: characters were packed awkwardly and pointer arithmetic got messy. Around 1971–72, Ritchie began adding types — `char`, `int`, later `struct`. That's the real birth of C: not a blank-page design, but B gradually growing types until it became something new. For a while Ritchie simply called it "new B".

The pivotal moment came in 1973, when the Unix kernel was rewritten in C. Operating systems were written in assembly, because only assembly was thought fast enough and close enough to the hardware. It was FORTRAN's gamble again, but at the very bottom of the stack — and it worked. The payoff was portability: moving Unix to a new machine now meant writing a C compiler and adjusting a little code, not rewriting everything. Because antitrust restrictions stopped AT&T from really selling software, Unix spread to universities cheaply, source code included, and C spread with it. The language and the operating system carried each other around the world.

### The price of simplicity

The choices that made C successful are the same ones we're still paying for.

In C, a string is just a run of characters ending in a zero byte, with no stored length. It's lean, but finding the length means walking until you hit the zero — and if the zero is missing, or someone writes past the end, you run straight into whatever memory comes next. That single decision sits behind decades of buffer overflows and security holes; it has been called one of the most expensive one-byte mistakes in computing.

Arrays tell a similar story. A C array quietly turns into a pointer to its first element the moment you pass it anywhere, and its size is lost — a leftover from B, where an array was just an address. So the language can't stop you walking off the end.

Yet this was deliberate. C trusts the programmer: it doesn't check, doesn't hide the machine, and doesn't charge for anything you didn't ask for. Richard Gabriel later named this "worse is better": a simple design that's easy to implement and port spreads faster than a cleaner, more complete one — and once it has spread, it wins. Lisp was arguably the better design; C was everywhere.

In 1978 Kernighan and Ritchie published *The C Programming Language*, which served as the de facto standard for over a decade and gave us the "hello, world" tradition. C's syntax — curly braces, semicolons, `for` loops — lives on in C++, Java, C#, JavaScript and TypeScript, while languages like Rust are, in a sense, a long reply to its memory problems.

## Chapter 4: Smalltalk and the Living System

The early 1970s, Xerox's research lab in Palo Alto — PARC. Alan Kay has a wild vision called the Dynabook: a personal computer the size of a notebook that a child could use to learn, create and explore, at a time when computers filled rooms. To make it work he needed a language simple enough for children but powerful enough to build the whole system out of. That became Smalltalk.

Kay's core idea came from biology. A cell is self-contained, protects its insides, and cooperates with other cells purely by sending chemical messages. So he imagined a program as lots of little computers — *objects* — each with its own hidden state, talking only by sending messages. You never reach inside an object; you ask it to do something, and it decides how.

Smalltalk took this all the way. Everything was an object: numbers, classes, even `true` and `false`. Writing `3 + 4` really meant sending the message "+ 4" to the object 3. Even if-statements were messages sent to a true or false object. That uniformity is what made the language so small and so powerful.

Smalltalk didn't really have programs as files, either. It had the *image*: a snapshot of the entire living system — every object, every window, code and data together. You didn't edit source, compile and restart; you changed the running system while it ran, then saved the whole world. It's the Multics instinct again: one persistent space rather than streams of bytes on disk.

That contrast raises a question worth pausing on. The file — a named bag of bytes in a folder — was always a metaphor borrowed from paper: filing cabinets, folders, documents, the desktop, the wastebasket. Today it's quietly receding. Phone apps own their own data, cloud storage speaks of "objects" with keys and only pretends to have folders, and university lecturers have reported students who find the very idea of a directory unfamiliar. The file may turn out to be a bridge for a particular era of computing. But it was also a kind of independence: a file can be moved, backed up, remixed and kept, whereas data that lives only inside an app exists on the app's terms. Smalltalk and Multics glimpsed the world after files; we're still deciding whether we want it.

The environment Dan Ingalls and Adele Goldberg built around Smalltalk was astonishing: overlapping windows, a mouse, menus, and a browser for inspecting live code — broadly the graphical interface we all use now. In 1979 Steve Jobs famously visited PARC and came away with the inspiration for the Lisa and the Macintosh.

The twist is that the object orientation most of us learned isn't really Kay's. An earlier strand came from Simula, created by Ole-Johan Dahl and Kristen Nygaard in Norway in the 1960s, which introduced classes and inheritance for simulations. Bjarne Stroustrup brought that into C as "C with Classes", which became C++, and Java followed. That lineage put the emphasis on classes, type hierarchies and inheritance. Kay, who coined the term "object-oriented", later said he didn't have C++ in mind: for him the big idea was always messaging. Arguably the languages closest to his vision today are things like Erlang, with isolated processes passing messages.

Once again the pattern repeats: the bold, unified design inspires everyone, while a more pragmatic, C-shaped version conquers the world.

## Chapter 5: 1995 — Java, JavaScript, and the Inheritance Hangover

1995 was a strange year: two languages with almost the same name were born, and they're barely related.

### Java: write once, run anywhere

Java's story starts in 1991 at Sun Microsystems, with a secret team called the Green Project, led by James Gosling. They weren't thinking about the web at all. They were betting on consumer electronics — set-top boxes, interactive TV, handheld controllers. Those gadgets ran on different chips, and C++ code had to be recompiled and often rewritten for each one; it was also easy to crash, which is unacceptable in a television. Gosling designed a new language, first called Oak, reportedly after a tree outside his office. A trademark clash forced a rename, and after a long brainstorm they settled on Java, after the coffee.

The key trick was the virtual machine. Java compiles not to a real chip's instructions but to bytecode for an imaginary computer, the Java Virtual Machine; each real device just needs a JVM. Hence the slogan "write once, run anywhere". Java also took garbage collection — Lisp's idea from 1958 — and finally made it mainstream, while deliberately removing C++'s sharp edges: no pointer arithmetic, no manual freeing of memory, no multiple inheritance.

The set-top box market flopped. But the web was exploding, and a safe, portable language was exactly what browsers seemed to need. Java applets made Java a sensation in 1995. Applets themselves eventually died, but Java found its true home on servers, in enterprise software, and later on Android.

### JavaScript: ten days in May

Netscape wanted something lighter: a scripting language web designers could sprinkle into pages. In 1995 they hired Brendan Eich, whose dream was to put Scheme — a tidy dialect of Lisp — in the browser. Management had other ideas. Thanks to a partnership with Sun, the new language had to "look like Java", and it was needed almost immediately. Eich built the first prototype in about ten days.

The result is a fascinating hybrid. Its curly-brace syntax is Java's costume. Underneath, it has Scheme's soul: first-class functions and closures, which is why functional style feels so natural in JavaScript and TypeScript. Its object system came from a third source, a research language called Self, which had no classes at all — objects inherited directly from other objects through prototypes. First called Mocha, then LiveScript, it was renamed JavaScript purely as a marketing move to ride Java's hype, and the confusion has never ended. The quirks of those ten days — odd type coercion, `typeof null` being `"object"` — were frozen forever, because once code is on the web you can never break it. TypeScript, as we'll see, is essentially a long patch over that.

### Was class-based OOP a mistake?

There's a strong movement in programming today arguing that Java-style object orientation was a grand misstep. The critics are right about something real, but "grand mistake" overshoots.

What went wrong wasn't objects; it was **inheritance as the main way to organise code**. The nineties dream was to model the world as a taxonomy — Animal, Mammal, Dog — and reuse code by extending classes. In practice, deep hierarchies became brittle: change a base class and things break in far-off places (the "fragile base class problem"), and real domains rarely fit a neat tree. It bred the stereotype of enterprise Java — the `AbstractSingletonProxyFactoryBean`, layers of indirection, and design patterns that partly existed to work around the language's limits. Yet even the famous "Gang of Four" *Design Patterns* book of 1994 advised, early on, to favour composition over inheritance. The warning was there from the start.

The core, though, deserves defending. Encapsulation — hiding state behind an interface — is simply good engineering. Interfaces and polymorphism — depending on what something can *do* rather than what it *is* — are genuinely valuable. Those ideas thrive in Go, Rust and TypeScript, which tellingly keep interfaces or traits while dropping class inheritance. Seen this way, classes remain a useful tool, and inheritance becomes a niche feature: right for a deliberate extension point or a genuinely stable, well-understood hierarchy, and not much else.

There's a human dimension too. In 1967 Melvin Conway observed that organisations design systems mirroring their own communication structures — Conway's law. Enterprise Java arrived alongside big vendors, UML diagrams, certification programmes and deep corporate hierarchies, and it's hard not to see the org chart in all those layers of managers, factories and abstract proxies. Many of programming's problems have social roots.

So the mistake was a historical accident of emphasis. Simula's lineage made classes and hierarchies the headline, where Kay put messaging and isolation first, and the industry adopted the most taxonomic version. The modern backlash is a correction back towards what worked: small composable pieces, immutable data, plain functions and interfaces. In a way, it's the Lisp and Smalltalk ideas finally winning.

## Chapter 6: The Revenge of the Scripting Languages

By the end of the nineties, serious software meant Java or C++: big compilers, type declarations everywhere, lots of ceremony. Scripting languages like Perl, Python and Ruby were seen as toys for gluing things together. Over the next decade, that flipped.

Python goes back to Christmas 1989. Guido van Rossum, a Dutch programmer at the CWI research institute in Amsterdam, wanted a hobby project for the holidays. He'd worked on a teaching language called ABC, elegant but closed and hard to extend, so he kept its readability and made something practical and open. He named it after *Monty Python's Flying Circus*, not the snake — which is why the documentation is full of spam-and-eggs jokes.

Its boldest decision was making indentation the syntax: no curly braces, no begin and end. How the code looks is how it's structured. Programmers found that outrageous at first, but it embodied Python's core belief that code is read far more often than it's written. Tim Peters later captured the philosophy in the Zen of Python, including "There should be one — and preferably only one — obvious way to do it": a deliberate dig at Perl, whose motto was "There's more than one way to do it."

Ruby came from Japan in 1995. Yukihiro Matsumoto — "Matz" — designed it for programmer happiness, borrowing heavily from Smalltalk: everything an object, and blocks you pass around. It stayed fairly niche until 2004, when David Heinemeier Hansson extracted a web framework from his company's project-management app and released it as Ruby on Rails. His demo of building a blog in fifteen minutes shocked developers used to weeks of Java configuration. Rails' principle of "convention over configuration" — sensible defaults instead of endless XML — shaped nearly every web framework since.

Why did dynamic languages win that decade? Hardware got cheap and fast, so developer time became the expensive resource rather than CPU time — the exact reverse of the FORTRAN era. The web rewarded shipping fast, and startups had no enterprise baggage.

Python's real triumph came quietly, through science. Libraries like NumPy wrapped fast C and Fortran code in friendly Python, giving researchers speed without the pain. So when machine learning took off in the 2010s, Python was already there, and it's now the default language of AI — orchestrating heavy lifting done underneath in C++ and GPU code. FORTRAN's descendants are still doing the arithmetic, seventy years on.

There's a cautionary tale too. Python 3, released in 2008, fixed real flaws — such as how text and bytes were handled — but broke compatibility. The migration took over a decade, and Python 2 was only officially retired in 2020. It's a big reason language designers today are terrified of breaking changes.

## Chapter 7: The Return of Types

By around 2010, dynamic languages had won developers' hearts, but codebases had grown enormous. A startup's tidy app was now a million lines maintained by hundreds of people, and "move fast" had become "afraid to touch anything". Meanwhile hardware had shifted: processors stopped getting much faster per core and added more cores instead, so concurrency suddenly mattered.

**Go.** In 2007 at Google, three engineers were waiting for an enormous C++ build — reportedly around 45 minutes. They were Robert Griesemer, Rob Pike and Ken Thompson — the same Ken Thompson from Unix and B. They used the wait to sketch a new language. Go is almost deliberately boring: fast compiles, one standard formatter so nobody argues about style, and no class inheritance at all, just structs and interfaces. For concurrency it borrowed Tony Hoare's 1978 work on communicating sequential processes: lightweight goroutines talking over channels. Its slogan, "Don't communicate by sharing memory; share memory by communicating", is eerily close to Alan Kay's message-passing cells. Go became the language of cloud infrastructure; Docker and Kubernetes are both written in it.

**Rust.** Rust began in 2006 as a personal project by Graydon Hoare at Mozilla. The story goes that he came home to find the lift in his building broken by a software crash, and found it absurd that critical code was still written in languages that let memory bugs through. Mozilla later sponsored it as a safer way to build a browser engine. Its central idea is *ownership*: every piece of memory has exactly one owner, and when the owner goes out of scope, the memory is freed. You can lend references, but the borrow checker enforces the rules — many readers or one writer, never both. You get C's speed without a garbage collector, yet whole classes of bugs, like use-after-free and data races, simply won't compile. Rust 1.0 arrived in 2015, and it's now in the Linux kernel — unthinkable a decade earlier.

**Swift and Kotlin** followed a quieter pattern. Apple's Swift (2014) replaced Objective-C; JetBrains' Kotlin modernised Java and became Google's preferred language for Android. Both absorbed the same lessons: null safety, type inference, and less ceremony.

**TypeScript** came from Microsoft in 2012, led by Anders Hejlsberg, who had previously created Turbo Pascal and C#. Its genius was not replacing JavaScript: any JavaScript is valid TypeScript, and you add types gradually. Its type system is *structural* — if two things have the same shape, they're compatible, whatever they're called — which fits JavaScript's loose, object-literal world perfectly, and echoes Kay once more: what matters is what something can do, not its family tree.

The big insight of the decade is that people never really hated types; they hated *writing* types. Type inference made types cheap, delivering safety without the Java-era ceremony. Even Python joined in, with type hints.

## Chapter 8: Programming in Plain English

The final chapter is still being written — and, as the narrator of this script is itself an AI, it's an odd one to tell.

When FORTRAN appeared in 1957, it was marketed as "automatic programming": scientists would simply write their formulas, and programmers would be largely unnecessary. In 1959 came COBOL, drawing heavily on Grace Hopper's work and deliberately English-like, so managers could supposedly read and even write business programs. The 1980s brought "fourth-generation languages" promising the end of coding. Every step up in abstraction has come with the prediction that programming is over. Each time, the number of programmers grew instead, because cheaper programming meant people wanted far more software.

AI-assisted programming is the next rung on Grace Hopper's ladder: the computer taking on more of the translation work. Plain English is simply the highest-level language yet.

But Edsger Dijkstra spotted the catch in 1978, in a short essay titled "On the foolishness of 'natural language programming'". Formal languages, he argued, aren't a burden we tolerate: their precision is the point. Natural language is ambiguous, and that ambiguity has to be resolved somewhere. With AI, it's resolved by the model guessing — and a guess can be fluent and confidently wrong.

So the interesting shift isn't away from code, but towards what surrounds it. If a machine writes much of the code, the valuable work becomes specifying what you actually want and verifying that you got it. Types, tests and good interfaces become the contract between human and machine — a quiet win for the typed-language revival, since TypeScript and Rust give an AI rails to run on and catch its mistakes.

The skill shifts, too, from writing to reading and judging. A programmer starts to look like an editor, or an architect reviewing a team's work — demanding in its own way, because spotting what's subtly wrong requires real understanding. That raises an open worry: if newcomers never write the low-level code, do they ever build the intuition to judge it? It's the file question again. The abstraction is convenient, but does anyone still understand what's underneath?

## Closing

The history of programming languages is a long series of bets about what humans should have to say and what the machine can work out for itself. FORTRAN bet on the compiler. Lisp bet on abstraction. C bet on trusting the programmer. Java bet on the virtual machine. Rust bet on the compiler again — this time as a strict proofreader. And now we're betting on a model that guesses our intent. Each bet freed people up, and each one hid something they then had to learn to manage.

That's episode one. Thanks for listening.
