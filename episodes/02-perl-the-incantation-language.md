# Perl: The Incantation Language — Episode 2

*Podcast script, cleaned-up draft*

## Introduction

Welcome to episode two. Today's subject is Perl — a language that, for many people who met it in the nineties, felt less like programming and more like spellcraft: a few cryptic characters typed into a terminal that could unlock everything hiding behind the graphical interface. That feeling isn't an accident. Perl was designed by someone who thought of programming as language.

## Part 1: A Linguist Builds a Tool

Our story begins in 1987, with Larry Wall. Wall wasn't really a computer scientist by training. He'd studied linguistics, and at one point planned to go to Africa to help create a written form for a language that didn't have one. Health problems ended that plan, and he became a programmer and system administrator instead. But he never stopped thinking like a linguist — and that's the key to everything strange and wonderful about Perl.

Wall was already something of a legend. He'd written rn, a popular Usenet newsreader, and `patch`, the program that applies changes to source code and is still used everywhere. Then, at a defence contractor called System Development Corporation, he was handed a tedious job: producing reports from files scattered across a network of machines on two coasts.

The usual Unix tools were `sed` for editing text streams, `awk` for processing columns of data, and shell scripts to glue them together. Each did one thing well — the Unix philosophy — but chaining them for a messy real-world task was painful. Awk couldn't comfortably juggle several files or do serious system work; shell was clumsy with text; C was overkill for a quick job.

So Wall wrote a tool to fill that gap. He wanted to call it Pearl, but found a language by that name already existed, so he dropped the "a". Perl 1.0 was posted to the Usenet group comp.sources.misc in December 1987. The official expansion was "Practical Extraction and Report Language"; Wall's own favourite was "Pathologically Eclectic Rubbish Lister".

The eclecticism was deliberate. Perl borrowed shamelessly from C, sed, awk, the shell and anything else that worked. Purists hated it, but Wall's argument was linguistic: natural languages are messy because they grew to fit the needs of people, and a programming language should fit the programmer, not the other way round.

The linguist shows up everywhere:

- **Sigils.** A `$` marks one thing (a scalar), an `@` a list (an array), a `%` a set of named pairs (a hash). English marks singular and plural; so does Perl.
- **Context.** The same expression can mean different things depending on whether Perl expects one value or many — just as "fish" can be singular or plural.
- **`$_`, the default variable.** It works like the pronoun "it". Loop over some lines and you needn't name them: just say "print if it matches", and Perl knows what "it" is.

At the heart of it all were regular expressions. Perl made regexes first-class, woven into the syntax rather than tucked away in a library, and extended them so heavily that "Perl-compatible regular expressions" (PCRE) became the standard most other languages copied. Write a regex in JavaScript or Python today, and you're largely writing Perl.

This is where the sense of magic comes from. Perl let you say a great deal in very few characters. A single line typed into a terminal could rename a thousand files, rip through a log, or rewrite a config. Perl programmers even had a tradition called JAPH — "Just another Perl hacker" — signatures made of deliberately cryptic code that, when run, printed that phrase. The obscurity was half the fun. It also earned Perl its reputation as a "write-only language": code easy to write could be baffling to read a week later.

Wall gave Perl its culture, too. A great programmer, he wrote, has three virtues: **laziness**, which makes you write labour-saving programs; **impatience**, which makes you write programs that anticipate your needs; and **hubris**, which makes you write code others won't want to criticise. And the motto was "There's more than one way to do it" — TMTOWTDI, pronounced "Tim Toady" — the very line Python's Zen would later take aim at.

## Part 2: Perl 5 and the Duct Tape of the Internet

Perl 1 to 4 were superb at munging text, but still mostly a supercharged scripting tool. In October 1994 came Perl 5, practically a new language underneath. It added references, so you could finally build proper nested data structures — a hash of lists of hashes. It added modules and packages, so code could be shared and reused. And it added objects, in a very Perl way: no grand class system, just an ordinary data structure "blessed" into a package, after which you could call methods on it. Minimal, flexible and a bit hacky — about as Perl as it gets.

Modules opened the door to perhaps Perl's greatest legacy: **CPAN**, the Comprehensive Perl Archive Network, launched in 1995. It was a huge, mirrored, worldwide library of reusable modules, with a standard way to find, download and install them. Whatever you needed — parsing dates, talking to a database, scraping a web page — someone had probably already put it on CPAN. It sounds normal now, but it was revolutionary. CPAN is the ancestor of every package ecosystem we rely on: Ruby's gems, Python's PyPI, npm. Every `npm install` lives in a world Perl helped invent.

Meanwhile the web arrived, and Perl was in exactly the right place. Early dynamic pages ran through CGI, the Common Gateway Interface: the server receives a request, runs a program, and sends back whatever it prints. Web output is just text, and Perl was the king of text. The `cgi-bin` folders of servers worldwide filled with Perl scripts — guestbooks, hit counters, contact forms, message boards. Lincoln Stein's CGI.pm module made form handling easy, and sites like Matt's Script Archive handed out ready-made scripts that countless amateurs dropped onto their hosting. Later, mod\_perl embedded Perl inside the Apache web server, so it no longer had to start a fresh program for every request, and serious sites could run on it. Slashdot, Craigslist, IMDb and Booking.com all ran on Perl at various points.

Hence the nickname: **the duct tape of the internet**. Not glamorous, but it held everything together. System administrators used it to glue servers together, parse logs and automate chores; web developers used it to bring pages to life.

Perl's reach went further still — into science. In the nineties, the Human Genome Project faced a messy data problem: labs produced sequence data in different formats, and all of it needed sharing and processing. Text, from many sources, in incompatible formats — precisely the job Wall had built Perl for. In 1996 Lincoln Stein, the same person behind CGI.pm, wrote a well-known essay, "How Perl Saved the Human Genome Project". Bioinformatics grew up on Perl for years, with BioPerl a major toolkit.

The culture blossomed alongside. O'Reilly's *Programming Perl*, first published in 1991, had a camel on its cover; it became the Camel Book, and the camel became Perl's unofficial mascot. Perl Mongers user groups sprang up in cities everywhere, there was an annual Perl conference, and the community was playful, punny and slightly anarchic — very much in Larry Wall's image.

By the late nineties, Perl was everywhere: on the server, in the sysadmin's toolbox, in the lab, and on the family computers of curious teenagers trying to peek behind the curtain.

## Part 3: Coffee Mugs, Apocalypses and Raku

By 2000, Perl 5 was six years old and the community was restless. The core was hard to change, some old design decisions were awkward, and newer languages looked fresh. In July 2000, at the Perl conference in Monterey, California, there was a meeting about Perl's future. As the story goes, Jon Orwant — a prominent figure who edited *The Perl Journal* — grew so frustrated with the drift and timidity that he began throwing coffee mugs against the wall. It was less a tantrum than a provocation: Perl needs something big, or it will die. A few days later, Larry Wall announced Perl 6.

The plan was grand: a complete redesign that would fix Perl's mistakes, free of backwards compatibility. The community was invited to submit proposals and sent in 361 RFCs. Wall responded with a series of long design essays which, being Larry Wall, he called *Apocalypses* — as in revelations. Damian Conway, an Australian Perl wizard, wrote companion pieces called *Exegeses*, explaining them with examples.

And then it took years. A virtual machine called Parrot was built to run it, its name taken from a 2001 April Fool's joke announcing that Perl and Python were merging into a language called Parrot. Parrot was meant to host many dynamic languages, but it struggled and was eventually abandoned. In 2005 Audrey Tang kick-started progress by writing an implementation called Pugs in Haskell, in a burst of energy that proved the design could actually run and drew in a wave of newcomers. The main implementation eventually became Rakudo. The running joke was that Perl 6 would ship "by Christmas" — without saying which Christmas. It finally arrived on Christmas Day 2015, fifteen years after the announcement.

The design itself is genuinely ambitious:

- **Grammars** built into the language, so full parsers can be written as naturally as Perl 5 wrote regexes.
- **Gradual typing**, proper object orientation, and lazy lists.
- **Junctions**, which let a value be, say, "1 or 2 or 3" at once, and test against all of them.
- **Deep Unicode support** throughout.

It's arguably Larry Wall's linguistics taken to its fullest.

But here's the tragedy. Announcing Perl 6 in 2000 was like a company announcing a much better product years before it's ready: people stop buying the current one. The world heard "Perl 5 is about to be replaced" — so why start a new project in it? And Perl 6 was so different that it wasn't really a new version of Perl at all, but a sibling language. For fifteen years Perl lived under that cloud, just as the web moved into its PHP and then Rails era, and Python grew into science, teaching and eventually AI. PHP in particular ate Perl's web lunch: it was simpler to drop into a page, and cheap hosts supported it everywhere.

The resolution was largely about naming. In 2019, Perl 6 was officially renamed **Raku**, acknowledging it as its own language and freeing Perl 5 to simply be Perl. Perl 5 itself never stopped: since 2010 it has had regular yearly releases with steady improvements. A modernised "Perl 7" with better defaults was announced in 2020, but after much debate the plan was shelved. Today Perl 5 is still maintained and quietly runs a great many systems — Booking.com being the classic example — while Raku is a small, enthusiastic, rather beautiful niche.

## Closing

Perl's story is perhaps the clearest example of something that runs through the whole history of programming languages: a language's fate is shaped as much by community, timing and messaging as by its design. Perl wasn't killed by a better language. It was weakened by its own promise of a better future.

And the sense of magic many of us felt with Perl was real, not just nostalgia. Perl came from a moment when the machine underneath was exposed, the command line was the real interface, and a few cryptic characters really could make the computer do your bidding. That feeling is harder to come by now, with so much hidden behind apps.

That's episode two. Thanks for listening.
