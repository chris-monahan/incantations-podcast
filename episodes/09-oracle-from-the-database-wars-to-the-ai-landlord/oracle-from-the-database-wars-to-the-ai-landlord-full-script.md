# Oracle: From the Database Wars to the AI Landlord – Episode 9 Script

Dec 4, 2026 · @Chiron

*Incantations podcast script, cleaned up from the telling on 4 December 2026. Told live in voice, mostly from memory, then checked against sources. The few corrections made to the script are listed in the editorial notes.*

## Opening

Welcome to Incantations, episode nine. This one picks up a thread from the databases episode and follows it all the way: Oracle, from the moment it nearly destroyed itself in 1990 to its strange new life at the centre of the AI boom. Fair warning, this is a much less cosy tale than the SQLite one. Richard Hipp writes blessings into his code. Larry Ellison is a rather different kind of man.

## Where we left off

A quick recap, in case your memory of the databases episode is as fuzzy as mine would be. Oracle's story started in the mid-1970s with three men at Ampex: Larry Ellison, Bob Miner and Ed Oates. They'd worked on a CIA project codenamed Oracle. In 1977 they set up on their own as Software Development Laboratories, with about $2,000 between them.

The key moment was reading IBM's published research on System R, IBM's prototype of Codd's relational model, with the query language that became SQL. IBM was in no hurry to sell it, so Ellison's crew built their own. They even tried to match IBM's error codes, and IBM wouldn't tell them what they were. They shipped in 1979 on Digital minicomputers, cheekily calling it version two, since nobody trusts a version one. Then they rewrote it in C so it could run almost anywhere.

IBM finally arrived with DB2, which ended up endorsing SQL, and SQL became the official standard in 1986. Meanwhile Ingres, the Berkeley rival and arguably the better-engineered product, lost out partly because it had backed a different query language. Oracle won on SQL, portability and a ferociously aggressive sales force. It went public in 1986, a day before Microsoft.

Then came 1990. Those aggressive sales habits caught up with it, the accounts had to be restated, and the share price fell about 80 per cent. The databases episode jumped quickly from there to Oracle's solid 1992 release and to being the biggest database company by the mid-90s. That gap, how a company nearly brought down by its own behaviour pulled itself back together, is where this episode starts.

## Part one: The Grown-ups Arrive

When we left Oracle, it was 1990 and the company had hit a wall at full speed. For years, Oracle's sales force had worked on a simple rule: hit the number, whatever it takes. Deals were booked before they were really done, and revenue was counted before it had really arrived. Then the numbers stopped adding up. Oracle reported its first ever loss, the shareholders sued, and for a while people genuinely wondered whether the company would survive.

The comeback is usually skipped over, but what interests me is how it happened. It wasn't Ellison changing his nature. It was Ellison doing something he rarely does, which was letting other people run things.

The first was Jeff Henley, a calm, experienced finance man who came in as chief financial officer in 1991. His job was the unglamorous one: make the numbers mean something again. Proper accounting, proper controls, and an end to the end-of-quarter frenzy.

The second was Ray Lane, who arrived in 1992 from the consultancy Booz Allen Hamilton. Lane was everything Ellison wasn't: patient, polished, and good in a room full of corporate buyers. He rebuilt the sales organisation around long-term customer relationships rather than squeezing every quarter, and he grew the consulting side, so Oracle sold not just software but help to make it work. He eventually became president, and for much of the 90s, if you were a big company buying from Oracle, you were really dealing with Ray Lane's Oracle, while Ellison played the visionary out front.

But the real foundation was the product, and that brings us to the third person, the one who'd been there all along: Bob Miner. If Ellison was the voice of Oracle, Miner was its hands. He was the son of Assyrian immigrants from Iran, born in Illinois, and he wrote much of the early Oracle code himself. He ran engineering in a way that's almost the opposite of the company's reputation. He was quiet and modest, kept reasonable hours, and was protective of his engineers against the sales department's promises. People who worked for him describe him as the conscience of the place.

That mattered, because Oracle's software had sometimes been as aggressive as its sales force. Oracle version 6, in 1988, was famously rushed out and unreliable, and plenty of customers had a rough time with it. What really turned the company round wasn't the accountants. It was Oracle 7, in 1992, a solid, well-engineered release that customers could trust with serious work. It added stored procedures, triggers and proper integrity rules, so a lot of business logic could live inside the database itself. Henley fixed the books, Lane fixed the selling, and Miner's engineers built the thing that was actually worth selling.

There's a sad end to that thread, though. Miner stepped back from running development at the end of 1992, and he was diagnosed with cancer the following year. He died in 1994, aged just 52. Without him, the balance inside Oracle tipped back towards its louder instincts. Lane would leave too, in 2000, after falling out with Ellison. So the grown-ups were there for a while and steadied the ship, but it stayed Larry Ellison's ship.

And by the mid-90s, that ship was heading into battle. Oracle was on top, but in a crowded field, and Ellison didn't just want to win. He wanted the others gone.

## Part two: The Database Wars

By the mid-90s, the relational database market had settled into a handful of big players. Oracle was on top, but two rivals in particular were snapping at its heels, and both of them ended up in a ditch. How they got there says a lot about the era, and about Oracle.

First, Sybase. It was founded in Berkeley in 1984 by Mark Hoffman and Bob Epstein, and it was technically excellent, especially at handling huge numbers of small, fast transactions. That made it a favourite on Wall Street, where trading systems needed exactly that. And here's a callback to the Microsoft episode. In the late 80s, Microsoft wanted a database for its server ambitions, so it partnered with Sybase and licensed its engine. The product that came out of it was called Microsoft SQL Server, and for its first few years it was essentially Sybase's code with a Microsoft badge on it.

That arrangement didn't last. By the early 90s, the two companies wanted different things. Sybase saw itself as a partner, and Microsoft saw a component it would rather own. They went their separate ways around 1994, with Microsoft keeping a copy of the code and then gradually rewriting it, until SQL Server 7 in 1998 was largely its own product. So Sybase had effectively trained up a competitor, and one that came free with the Windows ecosystem. Add a costly acquisition of the tools company Powersoft and a messy, delayed release of its own server, and Sybase lost its momentum. It carried on for years as a respectable, profitable company, especially in finance, and SAP bought it in 2010. But by the late 90s it wasn't a real threat to Oracle any more.

The second rival is the one with more drama: Informix. It was founded in 1980 by Roger Sippl, and by the mid-90s, under a hard-charging chief executive called Phil White, it was the fastest-growing of the big database companies, and openly gunning for Oracle. The two traded insults in public. The best-known moment was in 1996, when Informix put up a billboard on the motorway near Oracle's headquarters with the words "Warning: Dinosaur Crossing". Oracle wasn't amused.

Informix also made a genuinely bold technical bet. Around the turn of 1996 it bought Illustra, a company started by Michael Stonebraker, the Berkeley professor behind Ingres, whom we met in the databases episode. Illustra had built an object-relational database, one that could handle richer kinds of data like images, maps and time series, not just rows of numbers and text. It was a smart idea, a little ahead of its time, and Informix spent a lot of effort trying to merge it into its own engine.

But Informix had the same disease Oracle had suffered in 1990, only worse. To keep up with its growth story, it had been booking revenue that wasn't really there. In 1997 it all came out. The company had to restate several years of results, wiping out hundreds of millions of dollars in revenue it had already claimed. The share price collapsed, executives left, and Phil White eventually pleaded guilty to a securities charge and served a short prison sentence. In 2001, IBM bought Informix's database business for about a billion dollars, and folded its customers into its own line-up.

Now, if you were paying attention a couple of episodes ago, you'll remember an Informix server already turned up in this series. It was the database that kept going down on Richard Hipp's destroyer, the one that prompted him to write SQLite. So Informix's lasting legacy might partly be that its unreliability inspired the most widely deployed database in the world. History has a sense of humour.

There's one more weapon from this period that's worth mentioning, because it shows how Oracle fought. It's known as the DeWitt clause. In the early 80s, a computer science professor at the University of Wisconsin, David DeWitt, ran a careful set of database benchmarks, and Oracle came out looking rather slow. The story, and it's partly folklore, so take the details lightly, is that Ellison was furious and tried to get DeWitt fired. What's certainly true is that Oracle's licence ended up banning customers from publishing benchmark results without Oracle's permission. Other vendors copied it, and the industry still calls that kind of clause a DeWitt clause. So for decades, you often couldn't find independent, published measurements of how these commercial databases actually compared. The fight wasn't only about who built the best database. It was about who controlled what anyone could say about it.

It's worth setting that beside the SQLite story. Hipp built trust by exposing everything to testing: hundreds of times more test code than product, every branch proven. Oracle protected its reputation by forbidding anyone from testing it in public. Two completely different ideas of what earns a customer's confidence.

By the end of the 90s, the dust had settled. Sybase was diminished, Informix was swallowed by IBM, and the serious database market came down to three: Oracle, IBM and Microsoft. And of the three, the one Ellison really cared about beating wasn't IBM. It was Bill Gates.

## Part three: Larry Versus Bill

To understand Ellison in the 90s, you need to know that his rivalry with Bill Gates wasn't only business. It was personal, and pretty openly so. Gates was the richest man in the world, the face of the software industry, and the man who sat on the desktop of practically every office worker on the planet. Ellison sold the database underneath the world's biggest companies, which was enormously profitable but invisible to ordinary people. He wanted to be at the centre of computing, and the PC, Microsoft's territory, was in the way.

So in 1995, Ellison made his move. He announced what he called the Network Computer. The idea was a cheap, simple box, around $500, without a big hard drive or a complicated operating system. It would boot up, connect to the network, and fetch the programs and data it needed from servers. Servers that, naturally, would run Oracle. No Windows, no endless upgrades, no IT department reinstalling things. Sun Microsystems was a big ally, with its slogan "the network is the computer", along with IBM, Apple and others. A few years later, Java was meant to supply the programs that would run on it.

It flopped. Partly it was too early: networks in the mid-90s were slow, and most homes were on dial-up. But mostly it was beaten by the very thing it was attacking. PC prices kept falling, until you could buy a full Windows machine for not much more than a network computer, and people would rather have the real thing. By the end of the decade the Network Computer had quietly faded away.

But look at it from today. A cheap device that does almost nothing locally, gets everything from the network, and keeps your work on someone else's servers. That's a Chromebook. It's also roughly how most people use a phone, and how almost all business software works now. Ellison was wrong about the timing and wrong about who'd win, but in a broader sense he was right about where computing was going. That's a pattern with him. He tends to be early and loud, and sometimes the world catches up.

He kept pushing the same idea through the database. In 1999 Oracle released Oracle 8i, and the "i" stood for internet. Ellison's pitch was that the database should be the centre of the web, and that companies should run their business through browsers talking to central servers, not through software installed on thousands of PCs. He backed it with the company's own story. Oracle moved its internal systems onto its own web-based business software and claimed it had saved around a billion dollars a year. It was a sales pitch as much as anything, but it was a persuasive one at the height of the dot-com boom, and Oracle's share price soared. For a brief moment, as the bubble peaked in 2000, Ellison's paper fortune was reported to rival or even pass Gates's.

The rivalry produced one genuinely bizarre episode, though, and it's often forgotten. During the US government's antitrust case against Microsoft, around 1999 and 2000, several supposedly independent groups were speaking up in Microsoft's defence. Oracle suspected they were really funded by Microsoft. So it hired a private investigation firm to find out. And in 2000 it came out that investigators had tried to buy the rubbish from one of these groups' offices, offering cleaning staff money for their bins. The press called it "Garbagegate". Ellison didn't apologise. He said that bringing hidden information into the light was a public service, and offered to ship Oracle's own rubbish to Redmond so Microsoft could go through it too.

And that's very much the Ellison of this period. Rival executives were called names in public. He flew his own jets, raced yachts with an almost military intensity, and built a vast Japanese-style estate in the hills of California. He was colourful, combative and, to many people, rather unlikeable. But underneath the theatre, the business was doing something very serious.

Because by the early 2000s, the database market had matured. Oracle couldn't easily grow by selling more databases, so it changed strategy. Instead of beating its rivals, it would buy them, starting with one of the nastiest takeover battles in the history of the software industry.

## Part four: Buying the Neighbourhood

In June 2003, PeopleSoft announced it was buying a smaller rival, JD Edwards. PeopleSoft made business software for big companies, things like payroll, human resources and accounts. It was a natural market for Oracle, which already sold that kind of software and was struggling against both PeopleSoft and the German giant SAP. Just a few days after PeopleSoft's announcement, Oracle launched a hostile bid for PeopleSoft itself, at around $5 billion, in cash, and directly to its shareholders.

PeopleSoft's leadership was outraged. Its chief executive, Craig Conway, had once worked at Oracle and loathed Ellison. He called the bid diabolical, and he fought back with everything he had. The cleverest weapon was what PeopleSoft called a customer assurance programme. It promised customers that if PeopleSoft were bought within a few years and the new owner dropped support for its products, the customers would get refunds of between two and five times what they'd paid. The idea was to make PeopleSoft so expensive to buy and break up that no one would want to.

Oracle kept raising its offer, and then the US Department of Justice sued to block the deal, arguing that it would leave too few suppliers of that kind of software. Oracle went to court and won in September 2004. A few weeks later, PeopleSoft's board fired Conway, and the fight was effectively over. Oracle paid around $10 billion, double its opening bid, and closed the deal at the start of 2005. Thousands of PeopleSoft staff were laid off.

There's a nice coda. PeopleSoft's founder, Dave Duffield, had come back to run the company in its final weeks. After losing it to Oracle, he started again from scratch, and the company he founded was Workday, a cloud-based rival that went on to take a big share of exactly that market from Oracle. So the hostile takeover ended up creating one of Oracle's strongest competitors.

That deal set the pattern for the next five years. Oracle bought Siebel, the customer relationship software company, for about $6 billion. It bought Hyperion, the financial planning firm, and BEA Systems, which made the middleware that sits between databases and applications. And dozens of smaller ones. Rather than winning customers one by one, Oracle was buying them by the company, and then collecting the maintenance fees they paid every year. Those fees, roughly a fifth of the original licence price, paid every single year, were the real gold mine. Oracle's business model increasingly looked less like selling software and more like owning a toll road.

And now, to the thread left hanging at the end of the databases episode: how Oracle ended up owning MySQL. It didn't happen in one move. It happened in a slow pincer movement, and to see why it worked, you need to understand one quirk of MySQL's design.

MySQL was split into two layers. The top layer understood SQL: it took your query, worked out what you meant and decided how to answer it. The bottom layer, called the storage engine, actually stored the data on disk and read it back. And MySQL let you swap engines. The default one, MyISAM, was simple and very fast for reading, which suited early websites. But it had serious weaknesses. It didn't support proper transactions, so you couldn't group several changes together and have them all succeed or all fail. It locked the whole table whenever someone wrote to it, and after a crash it could be left damaged.

For serious work, people used a different engine called InnoDB, which handled transactions properly, locked only the rows being changed, and recovered cleanly after a crash. InnoDB was the reason businesses could trust MySQL. But here's the catch: InnoDB didn't belong to MySQL. It was made by a small Finnish company called Innobase, run by a developer named Heikki Tuuri, and MySQL licensed it.

In October 2005, Oracle quietly bought Innobase. Overnight, the engine that made MySQL dependable belonged to MySQL's biggest commercial rival. A few months later, in early 2006, Oracle bought Sleepycat Software, the maker of Berkeley DB, which was the other transactional engine MySQL could use. Oracle was polite about it all and promised to keep supporting InnoDB, and to be fair, it did. But the message was clear.

MySQL's company, MySQL AB, scrambled to build its own replacement engine, called Falcon, led by a veteran database designer named Jim Starkey. Then, in early 2008, before Falcon was ready, MySQL AB was sold to Sun Microsystems for about a billion dollars. That seemed like a safe home. Sun was a friendly, engineering-led company with a strong open-source streak.

And then, in April 2009, Oracle announced it was buying Sun. In one move, Oracle got the company that owned MySQL itself, adding the top layer to the engine it already held. Falcon was quietly dropped.

MySQL's original creator, Michael "Monty" Widenius, had left Sun shortly before. He campaigned hard against the deal, lobbying the European Commission to block it or force Oracle to sell MySQL, and he had thousands of people sign a petition to save MySQL. Europe held the deal up for months, until Oracle made a set of public promises to keep developing MySQL and keep it open. The deal finally closed in January 2010.

Monty had already done what open source lets you do when you don't trust the owner: he took the code and started his own version. He called it MariaDB, after his younger daughter, just as MySQL had been named after his elder daughter, My. In its early years MariaDB didn't even use Oracle's InnoDB directly. It used XtraDB, an improved fork of InnoDB maintained by a company called Percona, and only later went back to InnoDB itself.

That's the fork story in miniature, and it turns out MySQL was only the first of many. Sun came with a lot of other things, including Java, Solaris and OpenOffice, and almost everywhere Oracle went, the community walked out and took the code with them.

## Part five: Everything Oracle Touched Forked

If you've ever heard developers talk about Oracle, you'll know it has a reputation for being hostile to community development, and that note is remarkably consistent. So this part is really about why.

When Oracle bought Sun in 2010, it didn't just get a hardware company. Sun had spent years as the friendliest big company in open source. It had released its operating system, Solaris, as OpenSolaris. It looked after OpenOffice, the free alternative to Microsoft Office. It ran Java and had put it under an open licence. Sun's culture was engineering-led, a bit idealistic, and frankly not very good at making money, which is partly why it was for sale. Then all of those communities woke up one morning with a new landlord. Within about a year, several of them had packed up and left.

OpenOffice went first. Most of its outside developers had long been frustrated by how tightly Sun controlled the project, and Oracle gave no sign of loosening that. In September 2010 they set up an independent foundation and forked the code as LibreOffice. Nearly every Linux distribution switched to it. Oracle eventually gave OpenOffice away to the Apache Foundation, where it has mostly been left to fade.

OpenSolaris went next, and more bluntly. Oracle simply stopped publishing the source code, and the news reached the community through a leaked internal memo rather than any announcement. A group of former Sun engineers forked the last open version as illumos. One of them, Bryan Cantrill, later gave a talk about it that's become famous. His advice, roughly, was that you shouldn't think of Larry Ellison as a person with feelings or motives. Think of him the way you'd think of a lawnmower. A lawnmower doesn't hate you, but if you put your hand in it, it'll take it off.

Then came Hudson, the build server that much of the industry used for continuous integration. Oracle claimed the name as a trademark, and arguments about control boiled over. In early 2011 the community, led by Hudson's original creator, Kohsuke Kawaguchi, voted to rename the project and leave. They called it Jenkins, and almost everyone went with them. Oracle's Hudson withered away.

And then Java, where Oracle did the thing that really fixed its reputation. In 2010, months after buying Sun, Oracle sued Google, claiming that Android had copied parts of Java, specifically the structure of its programming interfaces, the names and organisation of the functions programmers call. If Oracle had won outright, it would have meant that an API itself could be owned and licensed, and that would have shaken the whole software industry, where reimplementing someone else's interface is how compatibility has always worked. The case went on for more than a decade, through two trials and several appeals, until the Supreme Court ruled for Google in 2021, finding that what Google had done was fair use. Oracle lost, but it had spent ten years arguing that the plumbing of programming should be private property, and developers didn't forget.

Then there are the licences. Oracle became well known for auditing its customers, sending in teams to count exactly how its software was being used and finding expensive shortfalls. Later it changed the terms for its own Java distribution so businesses had to pay, and in 2023 it moved to pricing based on a company's total number of employees. Many businesses responded by switching to free builds of Java from other vendors.

So why does Oracle have this reputation? I'd say there are three layers to it.

The first is the business model. From the PeopleSoft era on, Oracle made its money from the annual maintenance fees and licences of customers who found it very hard to leave. The more a customer is locked in, the more the business is worth. Open source works the opposite way. Its whole point is that you can leave, taking the code with you. So almost by design, Oracle's instincts and open source's instincts point in different directions.

The second is how Oracle sees software. It treats code, names and interfaces as property to be defended: the Hudson trademark, the Java API lawsuit, the audits. A community, by contrast, runs on goodwill, on people giving their time because they believe the project is shared. Oracle never seemed to place much value on that goodwill, perhaps because it doesn't show up on a balance sheet. Until, of course, the community leaves and takes the project with it.

And the third is culture, starting from the top. Oracle was built in Ellison's image: fiercely competitive, combative, and more focused on winning than on being liked. That suited selling databases to big corporations. It's poison in a world built on volunteers.

Think back to the SQLite episode and the idea of trust as a human contract. Hipp's whole project runs on people keeping their word over decades. Oracle's approach is the reverse: trust nobody, enforce everything, and get it in writing. And that makes Oracle the cautionary tale that shaped the modern open-source world. A lot of projects now deliberately move into independent foundations, precisely so that no single company can buy them and pull the rug.

In fairness, the picture isn't entirely one-sided. Oracle did keep developing MySQL, and it's still widely used. It kept OpenJDK, the open version of Java, going under its open licence, and it has contributed a good deal to Linux over the years, including starting the Btrfs file system. It isn't a cartoon villain. But its reputation was earned, mostly in that one remarkable year after buying Sun.

That brings us to the final part, and the strangest turn in the story. Having spent the 2010s being mocked as a lumbering dinosaur, late to the cloud, Oracle has suddenly become one of the most important companies in the AI boom.

## Part six: The Dinosaur Learns to Fly

In 2008, at the height of the hype around cloud computing, Ellison was asked what he thought of it. His answer became famous. He said the computer industry was more fashion-driven than women's fashion, that cloud computing was just everything they already did with a new name, and that he had no idea what anyone was talking about. Oracle, he implied, would simply relabel its adverts and carry on.

It was a very Ellison remark, and for once it aged badly. Over the next decade Amazon Web Services, Microsoft Azure and Google Cloud built the infrastructure that the modern internet runs on, renting out computing power by the hour. Oracle, the company whose founder had dreamed up the network computer twenty years earlier, arrived late. Its first attempt at a cloud was widely considered weak, and it had to start again with a rebuilt version, which it called its second-generation cloud, in the late 2010s. By then the big three had a massive head start. For most of the decade, if Oracle came up in conversation among developers, it was as a punchline: the company of licence audits and lawsuits, living off maintenance fees from customers who couldn't escape.

But the rebuilt cloud had something going for it. Because Oracle started late, it could design its data centres around newer ideas, especially very fast networking between machines. For most workloads that's a nice extra. For one kind of workload it's essential, and that's training large AI models, where thousands of GPUs have to work together as if they were one enormous computer, constantly passing data between each other. Oracle's network was well suited to it, and Oracle was hungry and willing to build big, fast and to order.

So the AI companies came. Microsoft used Oracle's cloud to add capacity for its own AI work. And then, most importantly, OpenAI did. In January 2025, at the White House, OpenAI, SoftBank and Oracle announced a joint venture called Stargate, with talk of investing up to $500 billion in AI data centres in the United States. The flagship site is at Abilene, in Texas, a vast campus of buildings full of GPUs, with Oracle as the operator.

Then, in September 2025, Oracle told investors that its booked future contracts had leapt to $455 billion, much of it AI infrastructure. Reports said the biggest single piece was a deal with OpenAI worth around $300 billion over about five years. That figure comes from press reports rather than anything Oracle has spelled out itself. Oracle's shares jumped by more than a third in a single day, its biggest rise since 1992, and for a brief moment Larry Ellison became the richest person in the world. The rivalry with Bill Gates from part three seems almost quaint now, but if you'd told 1999 Ellison how he'd finally get the top spot, by renting computers to an AI lab, I'm not sure he'd have believed you.

It's not all triumph, though, and this is where the story is still being written. Building data centres on that scale costs extraordinary amounts of money up front, long before the rent comes in. Oracle has been borrowing heavily to do it, and it said early this year that it planned to raise somewhere around $45 to $50 billion in 2026, roughly half of it as bonds. That's made a lot of investors nervous, because it ties Oracle's fortunes very closely to one customer, OpenAI, which is itself spending far more than it earns. So far, Oracle insists it's fine: in a statement on 20 November this year, it said it was fully funded to deliver its OpenAI contract. But the old dinosaur that once lived off safe, steady maintenance fees has become one of the biggest bets in the whole AI boom.

And there's a nice symmetry here, if you've followed the series. Oracle began, as we heard in the databases episode, with three men reading IBM's published research papers and building a business from someone else's ideas. Nearly fifty years later, it's building the machines that a new generation of research labs use to train their models. In the version control episode, we heard how those labs' agents are now generating code faster than the old tools can handle. Oracle is building the ground those agents stand on.

Whether it's a masterstroke or an enormous overreach, nobody can say yet. But it's very Oracle, and very Ellison. He was early to the network computer and wrong about the timing. He was late to the cloud and wrong about that too. And then, in his eighties, he bet the company on the next thing, loudly and in the biggest way possible. Love him or loathe him, and plenty of people in this story have firmly done the latter, he's never been dull.

## Editorial notes

**How this was told.** All six parts were told live in voice, after the databases script had been read in full so that the Oracle material in episode six wasn't repeated. Voice mode dropped out twice. Part one and part two were each told twice, and the script keeps the second telling of each, adding the detail about Miner's background from the first telling of part one. The recap was told at your request and now opens the script. Your question about Oracle's reputation with open-source communities shaped part five and now opens it.

**Corrections made in the script after checking:**

- **Part three, Garbagegate.** The telling had Ellison saying he'd done his "civic duty". His recorded words were that bringing hidden information into the light was "a public service", along with the offer to ship Oracle's rubbish to Redmond.
- **Part five, Cantrill.** The lawnmower line was about Larry Ellison, not Oracle: "You need to think of Larry Ellison the way you think of a lawnmower." The script now says Ellison.
- **Part six.** Ellison was 81 when he briefly topped the rich list, so "at the age of eighty" is now "in his eighties". The contract backlog is now given as the figure Oracle reported, $455 billion. The share jump is noted as Oracle's biggest since 1992.
- **Part one.** Miner stepped back from running development in December 1992 and was diagnosed in 1993. The script now has that order.

**Checked, holding as told.** Phil White pleaded guilty to a securities charge and served two months in prison. Ellison briefly passed Elon Musk as the world's richest person in September 2025, after a one-day share rise of about 36%. Miner died in November 1994, aged 52. Oracle's 2026 plan was to raise $45 to $50 billion, with $20 to $25 billion as bonds. The 20 November statement says the OpenAI contract is fully funded.

**Still shaky.**

- **The "Dinosaur Crossing" billboard.** It's widely told, but no source opened for this write-up mentions it.
- **The DeWitt clause.** That Ellison tried to get DeWitt fired is folklore, and the script says so. The benchmark ban itself is well documented.
- **The $300 billion OpenAI contract.** It's from press reports, not Oracle's own disclosures, and the script says so.
- **Ellison flying his own jets.** It's loosely put. He has owned and flown military trainer jets, but "fighter jet" in the telling was an overstatement, and the script now just says jets.
- **Informix's restatement.** "Hundreds of millions" and "several years" weren't checked against the filings.

**Ideas for a revision.**

- The Sybase–Microsoft split could connect more firmly to the Microsoft episode's account of Microsoft's server ambitions.
- Workday, Jenkins, LibreOffice and MariaDB together show a pattern: Oracle's acquisitions repeatedly creating their own competitors. That might deserve a single line that names the pattern.

## Sources

Checked (opened and read for this write-up):

- [Bob Miner, Wikipedia](https://en.wikipedia.org/wiki/Bob_Miner): birth, heritage, role at Oracle, stepping back in December 1992, death in November 1994.
- [eWeek, "Ex-Informix CEO Gets Jail" (2004)](https://www.eweek.com/database/ex-informix-ceo-gets-jail/): Phil White's guilty plea and two-month sentence.
- [The Register, 29 June 2000](https://www.theregister.com/2000/06/29/ellison_offers_gates_all/): Ellison on the investigation ("a public service") and shipping Oracle's garbage to Redmond.
- [Simon Willison quoting Bryan Cantrill](https://simonwillison.net/2024/Sep/17/bryan-cantrill/): the lawnmower line, with a link to the talk.
- [The Register, 10 September 2025](https://www.theregister.com/2025/09/10/oracle_q1_results/): the $455 billion contract backlog and the share surge.
- [Axios, 2 February 2026](https://www.axios.com/2026/02/02/oracle-50-billion-ai-chatgpt-meta): the planned $45 to $50 billion raise.
- [Oracle statement, 20 November 2026](https://www.oracle.com/news/announcement/oracle-statement-2026-11-20/): fully funded for the OpenAI contract, and progress at Abilene.

Found in searches, for further reading:

- [Irish Times: Ellison overtakes Musk as world's richest person](https://www.irishtimes.com/business/2025/09/10/larry-ellison-overtakes-elon-musk-to-become-worlds-richest-person) and [The Star: Oracle shares surge the most since 1992](https://www.thestar.com.my/business/business-news/2025/09/12/oracle-shares-surge-the-most-since-1992).
- [The Register: Oracle insists its $300B cloud contract with OpenAI is on track](https://www.theregister.com/2025/12/15/oracle_denies_openai_delays/).
- [Fortune: Oracle's debt and OpenAI exposure](https://fortune.com/2026/02/03/oracle-debt-openai-stock-movement-key-risk-hyperscaler-market/).
- [Raymond J. Lane, Wikipedia](https://www.wikipedia.org/wiki/Raymond_J._Lane) and [Jeffrey Henley, Oracle](https://www.oracle.com/corporate/executives/board-of-directors/jeffrey-henley/).
- [Fortune archives: What drives Larry Ellison](https://fortune.com/2026/03/22/fortune-archives-what-drives-larry-ellison/).

Leads from memory, not opened for this write-up: the 1995 Network Computer announcement; Oracle 8i (1999) and the billion-dollar savings claim; the PeopleSoft takeover timeline, from the June 2003 bid to the September 2004 court ruling, Conway's firing and the roughly $10.3 billion final price; Workday's founding; the Innobase (October 2005) and Sleepycat (February 2006) purchases; Sun buying MySQL (2008) and Oracle buying Sun (announced April 2009, closed January 2010); LibreOffice (September 2010); the OpenSolaris memo (August 2010); Jenkins (January 2011); Google LLC v. Oracle America (Supreme Court, April 2021); Java's per-employee pricing (2023); Ellison's 2008 cloud remarks; Stargate (January 2025).
