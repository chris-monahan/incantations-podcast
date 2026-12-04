# Microsoft: From BASIC to C# — Episode 3

*Incantations — podcast script, cleaned-up draft. Needs workshopping: see the structure notes at the end.*

## Part 1: A Language Company

Microsoft began as a programming language company.

It's late 1974. Paul Allen is walking through Harvard Square and spots the January 1975 issue of *Popular Electronics*, with the Altair 8800 on the cover: a build-it-yourself microcomputer kit with no keyboard and no screen, just switches and blinking lights. Allen rushes it over to his friend Bill Gates, a Harvard student, and they both see the same thing. This machine needs a language, and whoever provides it gets in on the ground floor.

They called the Altair's maker, MITS, in Albuquerque, and claimed they had a BASIC interpreter ready. They didn't. They didn't even have an Altair. Allen wrote an emulator of the Altair's Intel 8080 chip on Harvard's PDP-10, and they wrote BASIC on that, with a student called Monte Davidoff helping on the maths routines. The whole thing had to fit into about 4 kilobytes of memory. Allen flew to Albuquerque with it on paper tape — and on the plane realised they'd forgotten the small bootstrap loader needed to load the tape, so he wrote it by hand in the air. At MITS they fed it in, and on the first try the machine printed "MEMORY SIZE?" It had worked on real hardware neither of them had ever touched.

That became Altair BASIC, and in 1975 they formed a partnership called Micro-Soft, for microcomputer software. The hyphen soon went.

The next defining moment was a letter. Hobbyists at clubs like the Homebrew Computer Club were freely copying the paper tapes. In 1976 Gates wrote "An Open Letter to Hobbyists", arguing that this was theft, and that if software wasn't paid for, nobody could afford to write good software. It made him plenty of enemies in a culture that shared everything, but it set out the idea that software itself is a product you sell. That idea is Microsoft's whole business model — and the opposite pole to the Unix and free-software culture of the earlier episodes.

Through the late seventies, Microsoft BASIC spread to almost every home computer: the Commodore PET, the TRS-80, the Apple II's Applesoft BASIC, and many more. For a generation, switching on a computer meant landing at a BASIC prompt, very often written by Microsoft.

Then came 1980, and the deal that made the company. IBM was rushing to build a personal computer and, unusually for IBM, using off-the-shelf parts and outside software. It came to Microsoft for BASIC, and it also needed an operating system. The obvious choice was CP/M, from Gary Kildall's Digital Research, the standard for 8-bit machines. The meeting with Digital Research famously didn't come together. Exactly why is disputed, and the popular story that Kildall was off flying his plane is probably unfair to him. Either way, IBM came back to Microsoft.

Microsoft didn't have an operating system either. But Seattle Computer Products did: Tim Paterson had written a CP/M-like system for the 8086, nicknamed QDOS — the Quick and Dirty Operating System. Microsoft licensed it, then bought it outright for a reported sum of around $75,000, and adapted it for IBM, which shipped it as PC DOS in 1981.

Here's the masterstroke. Microsoft didn't sell DOS to IBM exclusively. It kept the right to license it to other manufacturers as MS-DOS. Soon Compaq and others legally reverse-engineered IBM's BIOS and built compatible clones — and every clone needed an operating system. IBM had created a hardware standard and lost control of it, while Microsoft owned the software layer everyone needed.

A twist for our Unix thread: at the same time, Microsoft also sold a Unix, called Xenix. For a while in the early eighties it was one of the most widely installed versions of Unix around. Microsoft seemed to see Unix as the future and DOS as a stopgap. History went the other way.

## Part 2: The Long Road to Windows

Microsoft saw the graphical future early, partly because it was writing applications for the Macintosh, including what became Excel. It announced Windows in 1983 — and then took two years to ship it, making Windows one of the original examples of "vapourware". Windows 1.0 arrived in November 1985 and wasn't much loved. Its windows couldn't even overlap; they tiled side by side, partly for technical reasons and, it's often said, partly to stay clear of Apple's lawyers. It was really a graphical shell sitting on top of DOS.

Windows 2, in 1987, did allow overlapping windows, and in 1988 Apple sued, claiming Microsoft had copied the Mac's look and feel. The case dragged on for years and Apple lost — largely because of a 1985 licence agreement covering some Mac elements, and because many of the ideas weren't Apple's to own anyway. Remember Xerox PARC from episode one? Xerox sued Apple at one point too, and that case was dismissed. Everyone had borrowed from Smalltalk.

Meanwhile a strange marriage was under way. In 1985 Microsoft and IBM agreed to build DOS's successor together: OS/2, the serious, protected, multitasking future. For a while Microsoft publicly treated Windows as a stepping stone towards it. But the partnership was miserable. The cultures clashed. IBM famously measured programmer productivity in thousands of lines of code, which drove Microsoft's engineers mad, since good engineering often means writing less code. IBM also insisted OS/2 run on its older 286 chips, which held the design back.

Then, in May 1990, Windows 3.0 came out, and it was a hit. It looked good, could use more memory, and ran DOS programs reasonably well; millions of copies sold in its first year. The balance of power flipped. Microsoft put its weight behind Windows, and the partnership with IBM fell apart around 1990–91. IBM carried on with OS/2, technically admired but never catching up. Windows 3.1, in 1992, consolidated the win. A nice detail: Solitaire was included partly to teach people to use a mouse by dragging and dropping cards, and Minesweeper did the same for left and right clicking.

But Windows 3 still sat on creaky, unstable DOS. Microsoft needed a real operating system. In 1988 it hired Dave Cutler from Digital Equipment Corporation, where he'd led VMS, a rock-solid operating system for DEC's minicomputers. Cutler brought a team of DEC engineers with him, and was famously gruff, with little patience for PC hackers. His project began as the next OS/2, but after the split it became Windows NT — New Technology. A cheeky and probably apocryphal joke: shift each letter of VMS one step along the alphabet, and you get WNT.

NT, released in 1993, was a completely different beast: a proper modern kernel with protected memory, preemptive multitasking, a hardware abstraction layer so it could run on different processors, and a secure file system, NTFS. It owes far more to VMS — and, in its ambitions, even a little to Multics — than to DOS. It was heavy for home PCs of the day, so it lived on servers and workstations.

For years, then, there were two Windows families. The consumer line still sat on DOS, and in August 1995 it gave us Windows 95, one of the biggest launches in tech history: the Start button, the taskbar, long file names, TV adverts set to the Rolling Stones' "Start Me Up", and people queuing at midnight to buy an operating system. Underneath it was still a clever hybrid with DOS in its foundations — which is why it crashed so memorably.

The two lines finally merged in 2001 with Windows XP, which brought NT's solid core to everyone. Every Windows since, right up to Windows 11, descends from Cutler's NT.

## Part 3: Visual Basic and the Democratisation of Windows

Windows had a problem, and the languages were Microsoft's answer to it.

By 1990 Windows was winning, but programming for it was brutal. The standard bible was Charles Petzold's *Programming Windows*, in which the Windows equivalent of "hello, world", written in C, ran to dozens of lines. You registered a window class, created the window, then wrote a message loop pulling events from a queue, plus one giant function — the window procedure — a long switch statement handling every message the system threw at you: clicks, key presses, repaints, resizing. A simple form with a few buttons could be hundreds of lines before it did anything useful.

That matters because an operating system is only as valuable as the software people write for it. Microsoft understood that better than anyone — it had started as a language company. So the real question was how to get millions of ordinary people building on Windows. The answer took Microsoft back to its roots: BASIC.

The story starts with an outsider, Alan Cooper. In the late eighties he built a prototype called Tripod, later Ruby: a kind of customisable shell where you could draw interface elements and wire them to behaviour. He showed it to Bill Gates in 1988; Gates was impressed, and Microsoft bought it. Rather than use it as a shell, Microsoft paired Cooper's visual form designer with its own BASIC engine. The result was Visual Basic 1.0, released in 1991, and Cooper is often called the father of Visual Basic.

The magic was in how it felt. You opened a blank form and dragged a button onto it. Double-click the button, and a little box of code opened, labelled with that button's click event. You typed what should happen and pressed run. All the message-loop machinery from Petzold's book was simply hidden; you wrote only the bits that mattered. It was event-driven programming made easy, and it opened programming to a huge new crowd — accountants, scientists, small-business owners, office workers — people who'd never have touched C. By the late nineties, Microsoft talked about millions of VB developers.

Visual Basic also spawned an ecosystem. Its custom controls — VBXs, later OCX and ActiveX controls — created a market of ready-made components such as grids, charts and calendar widgets you could drop onto a form. It's the CPAN idea from the Perl episode, except you were buying components rather than downloading modules.

Then Microsoft did something even more far-reaching: it put Visual Basic inside Office, as Visual Basic for Applications, starting with Excel in 1993. Suddenly every spreadsheet was programmable. VBA is probably the most widely used programming language most people have never heard of, and a great deal of the world's finance still quietly runs on VBA macros.

There's a darker side that fits our theme. Programmable documents meant documents could carry spells — not always friendly ones. In 1999 the Melissa virus spread through Word macros, emailing itself to people's contacts. A year later came the ILOVEYOU worm, written in VBScript, another member of the family: it arrived as a love-letter attachment and infected millions of machines. The same power that let office workers automate their day let attackers automate their mischief.

Visual Basic peaked with VB6 in 1998, and then came a twist familiar from the Perl episode. With its new .NET platform, Microsoft replaced VB6 with VB.NET — familiar-looking, but really a different language on new foundations, and old code didn't carry over cleanly. Many VB developers felt betrayed. One well-known critic nicknamed it "Visual Fred": if it wasn't really Visual Basic, it deserved a different name. It's the lesson of Perl 6 and Python 3 again — break compatibility, and part of your community walks away. VB6 code, meanwhile, refused to die, and still runs inside businesses today.

So why build a new platform at all? That's the story of C#.

## Part 4: C# and a Different Microsoft

It's 1995, and Java is taking the world by storm. Microsoft did what it often did with a threatening technology: it embraced it. In 1996 it licensed Java from Sun and built its own tools, Visual J++, along with its own Java virtual machine — a good one, among the fastest around. But Microsoft added Windows-specific extensions and left out some standard pieces, so Java written with Microsoft's tools tended to run best, or only, on Windows. For Sun, that struck at the heart of "write once, run anywhere". In 1997 Sun sued, arguing Microsoft had broken the licence by shipping an incompatible Java. The case dragged on until 2001, when Microsoft settled, paid $20 million, and agreed to wind down its Java.

But Microsoft had already planned its way out, and the key figure is Anders Hejlsberg. As a young Danish engineer he wrote a remarkably fast, compact Pascal compiler that Borland sold as Turbo Pascal in 1983 — cheap, lightning quick, and it brought real compiled programming to ordinary PC owners. He then became chief architect of Delphi, Borland's answer to Visual Basic: the same drag-and-drop forms, but with a proper compiled, object-oriented language underneath. Microsoft wanted him badly, and in 1996 lured him away, reportedly with a very generous offer. Borland was furious and sued over the poaching of its engineers.

At Microsoft, Hejlsberg first worked on Visual J++. Then, after the Sun dispute, he led a team designing a new language, codenamed Cool — "C-like Object Oriented Language". It was unveiled in 2000 as C#, a musical joke: a note one step higher than C. Some also point out that the sharp sign looks like four plus signs stacked together. It came as part of a whole new platform, .NET: a common runtime with garbage collection and a common type system, so several languages could share the same libraries. C#, VB.NET and others all compiled to the same intermediate language.

At first the verdict was blunt: it's a Java clone. And version one was very close. But then something interesting happened. Java was governed by a slow, committee-driven process; C# had one design team, led by Hejlsberg, that kept moving.

- **Generics (C# 2.0, 2005)** — arguably done better than Java's: Java erases generic types at runtime, while C# keeps the type information all the way through.
- **LINQ (C# 3.0, 2007)** — queries over any collection in a functional style, alongside lambdas, extension methods and type inference with `var`. Suddenly a mainstream enterprise language was full of ideas straight out of Lisp and functional programming.
- **async and await (C# 5, 2012)** — with roots elsewhere, notably Microsoft's own functional language F#, but C# made it the mainstream way to write code that waits without blocking. Python adopted async/await in 2015, JavaScript in 2017, and Rust later still. Every `await` in TypeScript uses syntax C# made famous — and Hejlsberg released TypeScript itself in 2012, so in a sense he gave us both halves.

That leads to the final twist. In 2001, Steve Ballmer called Linux a cancer. Then Satya Nadella became CEO in 2014 and stood on stage in front of a slide reading "Microsoft loves Linux". That same year .NET was open-sourced, and in 2016 came .NET Core, running on Linux and macOS. Miguel de Icaza's Mono project had carried .NET beyond Windows for years, and Microsoft bought his company, Xamarin. Then came VS Code in 2015, GitHub in 2018, and the Windows Subsystem for Linux, running a real Linux environment inside Windows.

So the company that built its fortune on DOS, and once shipped Xenix before abandoning Unix, ended up putting Linux inside Windows. The two traditions we've followed through every episode finally met in the middle.

That's episode three. Thanks for listening.

## Addendum: How C Went Commercial

*A less-documented angle, stitched together from several separate histories rather than one written account. Verify before publishing — see the sources below.*

In the Unix story, C looks like a bold upstart. In the Microsoft story, it's already the workhorse language of a commercial software industry. How did a language from the Unix world become the engine of software-as-a-product?

**C was never really academic.** It came from Bell Labs, the research arm of AT&T, a giant telephone monopoly. It only *looked* free and academic because of a 1956 antitrust consent decree barring AT&T from the computer business. Unable to sell Unix properly, AT&T licensed it to universities for next to nothing, source code included. A generation of computer science students learned C and Unix, then graduated into industry carrying C in their heads.

**The book made C portable beyond Unix.** Kernighan and Ritchie's 1978 *The C Programming Language* gave C a definition anyone could implement, and people did. P. J. Plauger's Whitesmiths sold what's often called the first commercial C compiler from outside Bell Labs. On microcomputers came BDS C for CP/M machines, and Small-C, which Ron Cain published freely in *Dr. Dobb's Journal* in 1980. Then Lattice C — and here's the Microsoft link: Microsoft's first C compiler, in 1983, was essentially Lattice C sold under Microsoft's name. Its own home-grown compiler followed a couple of years later.

**Portability was what the product industry needed.** The early micro world was chaos: dozens of incompatible machines and chips. Write a product in assembly and you rewrote it for every machine. C was a portable assembler — nearly as fast, but movable. The very feature that let Unix escape the PDP-11 was exactly what a software product company needed.

**Microsoft as the example.** Its early spreadsheet, Multiplan, was written in C by a team including Charles Simonyi, formerly of Xerox PARC, and compiled to a compact intermediate code so it could be ported cheaply to a huge range of machines. Simonyi went on to lead Word, also in C; his naming habits became Hungarian notation, all over the Windows API. Windows itself was written mostly in C, with assembly for speed-critical parts. And Microsoft used Xenix internally, so its own engineers lived in a Unix-and-C world.

**The counterexample.** Lotus 1-2-3, the killer app of the IBM PC, was written in hand-tuned assembly: fast, but stuck. When Lotus rewrote it in C for Release 3 to make it portable, the project ran very late, and by 1989 the market was moving towards Excel and Windows.

**The final irony.** In 1984 AT&T was broken up and freed from the decree. It began selling Unix commercially, with expensive licences — part of what pushed Richard Stallman's GNU project and Berkeley's BSD to build free alternatives. So C didn't betray the Unix philosophy. It was always a corporate language that happened to be given away, and once it was loose in the world, both the product people and the free-software people adopted it for the same reason: portability.

### Suggested sources to verify

*Not yet checked: these are leads for an independent research pass, not confirmed citations.*

- Dennis M. Ritchie, "The Development of the C Language" (History of Programming Languages conference, 1993) — C's origins and early spread.
- Brian Kernighan and Dennis Ritchie, *The C Programming Language* (1978).
- Peter H. Salus, *A Quarter Century of UNIX* (1994) — Unix licensing to universities and the effect of the 1956 consent decree.
- The 1956 *United States v. Western Electric* consent decree, and accounts of the 1984 AT&T divestiture and the commercialisation of Unix System V.
- Histories of Whitesmiths and P. J. Plauger's early commercial C compiler.
- Ron Cain, "A Small C Compiler for the 8080s", *Dr. Dobb's Journal* (1980); Leor Zolman on BDS C.
- Histories of Lattice C, and of Microsoft C 1.0 as a rebadged Lattice compiler.
- Accounts of Multiplan's portable p-code design, and Charles Simonyi's "Hungarian Notation" paper.
- Accounts of the delayed Lotus 1-2-3 Release 3 rewrite in C.
- Microsoft's use of Xenix internally in the early 1980s.
- Richard Stallman's 1983 GNU announcement; histories of BSD.

## Notes: Stitching the Two Halves Together

The draft tells two separate timelines — Windows from 1985 to 2001, then a rewind to tell the languages from 1991 onwards — so the episode feels like two halves. Ideas for a more cohesive version:

1. **One throughline: the war for developers.** Steve Ballmer's famous "developers, developers, developers" chant captures what Microsoft understood: owning the platform means owning the layer developers build on. BASIC, DOS, the Windows API, Visual Basic and .NET are all the same story — Microsoft's bid for that layer. Windows is the land; the languages are the roads Microsoft built to bring settlers onto it.
2. **Tell it chronologically and interleave.** Visual Basic (1991) arrived right after Windows 3.0 and is a big part of why Windows 3 gained so many applications — so it belongs in that chapter. C# and .NET landed alongside Windows XP, when Microsoft was rebuilding its operating system and its developer platform at the same moment.
3. **A hinge event that belongs to both halves: the US antitrust case (filed 1998).** Mainly about bundling Internet Explorer with Windows, but Microsoft's handling of Java formed part of the evidence. It's where the Windows story and the language story meet in a courtroom: the fear that a cross-platform layer — the browser or Java — could make Windows irrelevant. That fear is arguably why .NET exists.
4. **Recurring characters.** Thread BASIC through the whole episode: Altair BASIC at the start, Visual Basic and VBA in the middle, VB.NET as the tragedy. Introduce Hejlsberg early, with Turbo Pascal as a DOS-era rival, and bring him back as the hero of the C# chapter.

Preferred direction: the developers framing, told chronologically, with the antitrust case as the turning point.
