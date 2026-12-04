# Databases: The Idea IBM Gave Away – Episode 6 Script

Dec 3, 2026 · @Chiron

*Incantations podcast script, cleaned up from the telling on 3 December 2026. Told live from memory, then fact-checked in part; corrections are listed in the editorial notes.*

## Opening

Welcome to Incantations, episode six. This one is about databases. It's a story about a good idea that its own company didn't want, and the man who read about it in a journal and built a business on it before they did.

## Part one: Before the tables

Let's start with what storing data looked like in the 1950s. Mostly it was punched cards and reels of magnetic tape. A company's payroll was a tape. And a tape only goes one way. If you wanted one employee's record, the machine read through everybody else's until it got there. So nobody looked things up one at a time. You saved up all the day's changes, sorted them into the same order as the tape, and ran the whole lot through in one go, overnight.

That changed in 1956, when IBM brought out a machine called RAMAC. It had the first hard disk. It was a stack of fifty metal platters, each two feet across, in a cabinet about the size of two fridges, and it held roughly five megabytes. The size isn't the important thing. The important thing is that an arm could move straight to any record, without reading the ones before it. For the first time you could ask about one customer and get an answer in under a second.

So now there's a new problem. If you can jump anywhere, how do you know where to jump?

The first good answer came from a man called Charles Bachman, at General Electric, in the early sixties. He built a system called the Integrated Data Store. His idea was that records point at each other. A customer record holds the location of that customer's first order. That order points to the next order, and each order points to its items. The data is a web of links, and a program finds things by following them.

IBM built something similar a few years later, and for a good reason. North American Rockwell was building parts of the Apollo spacecraft, and needed to keep track of millions of components. A rocket is made of stages, which are made of assemblies, which are made of parts. So IBM's system, called IMS, stored data as a tree, with each thing sitting under the thing it belonged to. It came out around 1968, and it's still running today inside a lot of banks.

These systems worked, and they were fast. But they had a weakness, and it's the one the rest of this episode turns on.

To get anything out, a programmer had to know the paths. You had to know that orders hung off customers, and write code that walked from one to the next. Bachman was proud of this. When he won the Turing Award in 1973, his lecture was called "The Programmer as Navigator".

The trouble comes when someone asks a question nobody planned for. Say the paths run from customer to order, and your boss wants to know which customers bought a particular product. There's no path that way round. So somebody writes a new program, which might take weeks. And if the structure of the data ever changed, every program that walked those paths broke.

In 1970, a mathematician at IBM's lab in California published a paper saying this was all the wrong way round. His name was Ted Codd.

## Part two: The paper

Ted Codd was English. He was born in Dorset in 1923, studied maths and chemistry at Oxford, and flew for the RAF during the war. Afterwards he moved to New York and joined IBM as a programmer. He left for Canada for a few years in the fifties, and the usual account is that he was disgusted by Senator McCarthy. Then he came back, did a doctorate in his forties, and ended up at IBM's research lab in San Jose.

So he's a mathematician, sitting in a company full of people who navigate data by following links. And he thinks the links are the problem.

His paper came out in June 1970. It was called "A Relational Model of Data for Large Shared Data Banks". It's about eleven pages long, and it's fairly dry.

The idea is this. Stop storing the connections between things. Store only plain tables. One table for customers, with a row for each customer and a column for each fact about them. Another table for orders. Another for products.

Then how do you know which orders belong to which customer? You put the customer's number in the order row. That's all. There's no pointer and no path. The connection is just the same value appearing in two places.

That sounds like a small change, but look at what it does to the boss's question from part one. Which customers bought this product? Under the old systems there was no path in that direction, so somebody had to write a program. With tables there are no directions. You match order rows to the product, match those to customers, and you have the answer. Any question is as easy to ask as any other.

Codd called these tables relations, which is a term from set theory, and that's where the word relational comes from. It doesn't mean the tables are related to each other, though most people assume it does.

The second half of the idea matters just as much. The person asking shouldn't say how to find the data. They should say what they want, and the system works out how to get it. Where the records sit on the disk, what order they're in, whether there's an index, none of that is the user's business. So the storage can be reorganised completely, and no program breaks.

Now, how did IBM take this? Not well. IBM had IMS, the tree system from the Apollo work, and it was earning a great deal of money. A paper from its own lab saying the whole approach was wrong wasn't welcome. There was a practical objection too, and it was a fair one. Following a pointer is fast. Matching values across big tables looked hopelessly slow on the machines of 1970. Plenty of serious people thought Codd's idea was elegant and would never run at a usable speed.

Codd didn't let it go. He kept writing papers, and he argued with anyone who'd listen. In 1974 there was a public debate at a conference, with Codd on one side and Charles Bachman on the other, tables against navigation. By most accounts nobody in the room changed their mind.

But the year before, IBM had quietly started a research project in San Jose to find out whether a relational system could actually be built. It was called System R. Its people did something that seemed perfectly normal for researchers, and turned out to be very expensive for IBM. They published everything.

## Part three: System R

So IBM has a research project in San Jose, and its job is to answer one question. Can a relational database run fast enough to be useful? Codd wasn't on the team, as it happens. He'd made himself fairly unpopular by then, and the project was staffed with younger researchers.

They had two big problems to solve.

The first was the language. Codd had written his ideas in mathematical notation, full of symbols that weren't on any keyboard. Nobody in an office was going to type that. So two of the researchers, Don Chamberlin and Ray Boyce, designed something that read more like English. You'd write: select the name, from the customers table, where the city is London. They called it SEQUEL, spelt S-E-Q-U-E-L, for Structured English Query Language.

Boyce never saw what became of it. He died suddenly in 1974, of an aneurysm, still in his twenties.

The name got shortened a few years later. The usual account is that a British aircraft company already held the trademark on the word, so the vowels were dropped and it became SQL. That's why some people still say "sequel" and others spell it out.

The second problem was the hard one. In the old systems the programmer wrote the loops and chose the path. In SQL you only say what you want. So something inside the database has to decide how to get it.

Take a simple case. You want all the orders from customers in London. The system could start with the customers, pick out the Londoners, and look up the orders for each one. Or it could start with the orders and check each one's customer. If there are ten Londoners and a million orders, the first way is quick and the second is dreadful. With different data it could be the other way round.

A researcher called Pat Selinger worked out how to make the machine choose. The database keeps rough statistics about its own tables, how many rows there are, how many different values in a column. For each query it estimates the cost of several plans, and runs the cheapest. Her paper came out in 1979, and nearly every database since has worked that way.

That was the answer to the sceptics. They'd said a machine could never navigate as well as a skilled programmer. It turned out the machine was often better, because it knew how big the tables were today, and the programmer had made their choice years ago.

Now, IBM wasn't the only place doing this. Up the road at Berkeley, two professors, Michael Stonebraker and Eugene Wong, had read Codd's papers and started their own system, called Ingres. It had its own query language, and plenty of people thought it was the better designed of the two.

Both groups were researchers, so both did what researchers do. They wrote papers. The System R team published the language, the design, and how the planner worked, in journals that anyone could buy.

One of the people who bought them was a programmer in his early thirties, working at a small firm in California. His name was Larry Ellison.

## Part four: The man who read the papers

Larry Ellison was born in New York in 1944 and brought up in Chicago by an aunt and uncle. He started at two universities and finished at neither. In the mid sixties he drove out to California and picked up programming jobs, moving from one company to the next.

By the early seventies he was at a firm called Ampex, which made tape equipment. He worked there with two other programmers, Bob Miner and Ed Oates. One of their jobs was a storage system for the CIA, and the project's code name was Oracle.

In 1977 the three of them set up their own company. They called it Software Development Laboratories, and they started it with about two thousand dollars, most of it Ellison's. At first it was contract work, writing software for other firms.

Then they came across the System R papers. I've seen it told two ways, that Oates found them or that Ellison did, but either way the three of them read them closely. And what they saw was a complete description of a product that didn't exist. IBM had worked out the language, shown that it could run fast enough, and published how. But IBM wasn't selling it.

Ellison's plan was simple. Build a database that used IBM's own language, SQL, and sell it before IBM did. He wanted it to be compatible with System R, so that anything written for one would run on the other. The story goes that he asked IBM for the list of error codes, so that even the errors would match, and IBM said no.

Miner wrote most of the first version. It ran on a minicomputer from Digital, the kind a single department could afford, and that was a good choice of market. IBM's customers had mainframes. Ellison went after everybody who didn't.

It went on sale in 1979, and they called it Oracle, after the old project. They also called it version two. There was never a version one. Ellison thought nobody would buy the first release of a database, so he skipped the number. The early customers are usually given as the CIA and an American air force base.

That first version wasn't very good, to be fair to its critics. It was slow, it crashed, and it was missing things a database really ought to have. But it existed, and you could buy it. A few years later they rewrote it in C, so it would run on almost any machine a customer happened to own, and that became one of its main selling points.

And where was IBM? Its first relational product came out in 1981, two years after Oracle. The big one, DB2, for mainframes, came in 1983. Part of the delay was that System R had been a research project, and had to be rebuilt as something IBM could support. Part of it was that IBM still had IMS, which was making a lot of money, and wasn't in a hurry to compete with itself.

When IBM did arrive, it did Ellison a favour. Once IBM was selling SQL, SQL became the language everyone expected a database to speak, and it was made an official standard in 1986. Oracle had been speaking it for seven years by then.

Codd did get his recognition. He won the Turing Award in 1981. But he never made much money from the idea, and the company that did wasn't the one he worked for.

Oracle wasn't the only firm in the race, though. The Berkeley group had turned Ingres into a company too, and for most of the eighties it wasn't clear which of them would win.

## Part five: The eighties

The Berkeley group had a head start in one way. Ingres had been running since the mid seventies, and the university gave the code away on tape to anyone who asked, for little more than the cost of the tape. So by 1980 there were programmers all over America who'd learned relational databases on Ingres. That year Stonebraker and his colleagues set up a company to sell a commercial version.

For a few years the two firms were about level. And on the engineering, most people who used both would have told you Ingres was ahead. Its planner was better. Its query language, called QUEL, was closer to what Codd had in mind, and tidier than SQL.

But QUEL wasn't what IBM used. Once IBM was selling SQL, customers started putting it in their requirements. Ingres added SQL in the mid eighties, but by then Oracle had been the SQL company for years.

The other difference was selling. Ellison built a sales force that was famous for being aggressive. They were paid well for closing deals, and they had a reputation for promising features that hadn't quite been written yet. Oracle's revenue roughly doubled every year through the eighties. It went public in March 1986, one day before Microsoft did.

Ingres fell behind, and in 1990 it was sold. Its ideas spread, though, because its people did. One Berkeley graduate, Robert Epstein, co-founded a company called Sybase. In 1988 Sybase licensed its database to Microsoft, who wanted one for their own systems. A few years later the two fell out and went separate ways, and Microsoft kept developing its copy. That's where Microsoft SQL Server comes from. So there's a line running from a Berkeley research project to the database on a great many Windows servers today.

Oracle nearly came unstuck itself. Those salesmen had been recording deals as income before the customers had actually paid, and some never did. In 1990 it caught up with them. Oracle had to restate its accounts, reported a loss, and laid off about a tenth of its staff. The share price fell by something like eighty per cent. Ellison said later it was an incredible business mistake. The company got through it by bringing in more careful managers, and by shipping a version in 1992 that was solid in the way the early ones hadn't been.

By the mid nineties Oracle was the biggest database company in the world, and Ellison was one of its richest men. IBM was still selling DB2 to its mainframe customers, and doing well enough out of it. But the market IBM had invented belonged to someone else.

Stonebraker, meanwhile, had gone back to Berkeley. In 1986 he started a new research database, to fix the things he thought Ingres had got wrong. He named it after its predecessor. It came after Ingres, so it was Postgres.

All of these were things you paid for, and Oracle in particular cost a lot. In the mid nineties, websites started needing databases, and the people building them mostly had no money. So they went looking for something free.

## Part six: Free

Picture someone building a website in 1996. They want a guestbook, or a small shop, and they need somewhere to keep the data. An Oracle licence costs more than their whole business.

One answer came from Sweden. A Finnish programmer called Michael Widenius, who everyone calls Monty, worked at a small consultancy there. They'd been using a free database from Australia, found it too slow, and Monty wrote a replacement that worked the same way from the outside. It was released in 1995. He named it after his daughter, whose name is My. So it's MySQL.

MySQL was quick and easy to install, and it was free. It was also missing a lot. The biggest gap was transactions, so let me explain those with an example.

Say you move a hundred pounds from one bank account to another. That's two changes. Take a hundred from the first, add a hundred to the second. Now suppose the machine crashes between the two. The money has left one account and never arrived in the other. A transaction is a promise from the database that both changes happen or neither does. The IBM team had worked out how to do that back in the seventies, and every serious database had it.

Early MySQL didn't. People who knew databases were appalled, and said so. But for a guestbook it didn't matter. Nobody loses money if a comment goes missing. MySQL became the M in LAMP, the stack we met in the PHP episode, and it spread to every cheap hosting account along with PHP. Transactions were added a few years later, through a storage engine written by a small Finnish company.

The other free database took a different road. Stonebraker's Postgres project at Berkeley had its own query language, like Ingres before it. In 1994 two graduate students, Andrew Yu and Jolly Chen, replaced that with SQL. Then the research project ended, and the code might have been left on a shelf. A group of volunteers on the internet picked it up, and in 1996 they renamed it PostgreSQL.

It's never had an owner. No company controls it, and it's run by its contributors to this day. For years it had a reputation as the slower, fussier one, the database that did everything properly while MySQL did everything fast. Over time it got quicker and MySQL got more careful, and they met somewhere in the middle. In Stack Overflow's developer survey, PostgreSQL has come out as the most used database every year since 2023.

MySQL's story has an odd ending. The Swedish company was bought by Sun Microsystems in 2008, for about a billion dollars. Then in 2010, Sun itself was bought, by Oracle. So the free database that had grown up as the alternative to Oracle now belonged to Larry Ellison. Monty objected loudly, lost, and left to start a copy of his own code under a new name. He has a second daughter, Maria, so that one is MariaDB.

By the mid two thousands, then, the relational database had won completely. Every bank ran one, and so did every blog. Codd died in 2003, having seen that.

And then a few very large websites found a problem that tables on a single machine couldn't solve.

## Part seven: Too big for one machine

Everything so far has assumed something without saying it. The database lives on one computer. If you need more room, you buy a bigger computer.

By the early two thousands, Google and Amazon had more data than any single computer could hold, at any price. The only way through was to spread it over thousands of cheap machines. And that's where tables get difficult.

Go back to the bank transfer. Suppose the two accounts are on different machines, in different buildings, and the network between them drops halfway through. Now the promise that both changes happen or neither is very hard to keep. Joins have the same trouble. Matching rows across two tables is easy when they're on the same disk, and slow when they're scattered over a thousand machines.

So these companies gave things up. Amazon built a store for its shopping basket where the one rule was that adding an item must always work, even if parts of the system were down. It had no joins and no transactions. You handed it a key and got back a lump of data. Google built something similar for its web index.

And then they published papers about them. Google's came out in 2006 and Amazon's in 2007. You'll remember what happened last time a big company published its database research. The same thing happened again. Within a couple of years there were free systems built from those papers, and new ones with new designs, such as Cassandra, MongoDB and Redis.

The movement got its name in 2009. Someone organising a meetup in San Francisco wanted a short tag for it, and went with NoSQL.

MongoDB was the one most ordinary programmers met. It stored documents. An order was one document, with the customer's details and all the items tucked inside it. That's convenient, because it matches how the program thinks about an order. It's also the tree from part one, the way IBM stored the Apollo parts. And it has the same weakness. Ask which customers bought a particular product, and you're back to digging through every order.

For a few years it was fashionable to say the relational database was finished. Stonebraker, by then in his sixties, wrote some fairly rude articles saying it wasn't.

He turned out to be mostly right. Teams found that when the database didn't handle transactions, they had to handle them in their own code, and they got it wrong. In 2012 Google published another paper, describing a system called Spanner. It spread data across the world and still kept the promise, partly by putting atomic clocks in its data centres so that every machine agreed on the time. Google's engineers wrote that they'd rather have programmers deal with slow transactions than try to code around not having them.

After that the two sides drifted together. The NoSQL systems grew query languages that look a lot like SQL, and MongoDB added transactions. The relational ones learned to store documents and to run across many machines. Stonebraker got the Turing Award in 2014.

So that's the story. Codd's idea was to separate two things: what you ask for, and how the data is kept. A programmer says what they want, and the machine works out how to fetch it. The people who had that idea and proved it could work were at IBM, and the money went to a man who read their papers. Then a new generation threw the idea away for the sake of scale, and spent ten years finding out why it was there.

SQL itself is about fifty years old now. It was designed so that office workers could type questions in something close to English. They mostly never did, but programmers did, and they still do.

That's episode six. Thanks for listening.

## Addendum: Pointers versus tables

*From a question asked after part two: what is the practical difference between a stored pointer and Codd's model, for the programmer and on the disk? Not yet woven into the script.*

In the old systems a pointer was a physical address. An order record contained the disk location of the next order in that customer's chain, and usually one back to the customer too. A program worked like a cursor moving through a linked list on disk. You would say: find this customer, find the first order in its set, then find next, find next, in a loop you wrote yourself. The loops that a query planner now generates for a join, you wrote by hand, every time.

In the relational model the order row holds the customer's number. That is a business value, and it says nothing about where anything is. To get from that number to the actual row, the system has to search. That is what an index is for: a structure that maps a value to a location. So the pointers did not vanish. They moved out of the records and into indexes that the database owns and the programmer's code never mentions.

That has three practical effects.

- **Speed.** Following a stored address is one disk seek. An index lookup is several page reads. For the path that was planned in advance, the old way was faster, which is why IMS survived in banks.
- **Change.** If you moved a record in a pointer database, everything pointing at it had to be fixed, which often meant unloading and reloading the lot. In a relational one you rebuild an index, and no query changes.
- **Freedom.** A join works on any two columns with matching values, even ones nobody declared as linked. A pointer exists only if someone designed it in.

## Editorial notes

This episode was told live, with no script and no checking beforehand. The text above is what was spoken, with the changes listed here.

**Changed after fact-checking**

- Part six: the hedge about PostgreSQL in developer surveys is replaced with the checked fact. Stack Overflow's survey has had it as the most used database each year from 2023, with 58% of respondents in 2026.

**Cleaned up**

- Part one was told twice, because the first attempt was cut off by a lost connection. The script uses the second telling. The first is in the chat transcript. It opened differently and used a students-and-courses example to show why a tree does not fit all data, which may be worth bringing back.
- A line in part three that referred to your question is removed, along with the "shall I carry on" prompts.

**Still shaky**

- Where the CIA project called Oracle happened. The script puts it at Ampex. Other accounts make it the new company's first contract in 1977.
- Who found the System R papers. The script says it is told both ways. Wikipedia credits Oates.
- Ellison's "incredible business mistake" remark about 1990. Widely quoted, not confirmed here.
- The share price fall in 1990. Checked figures give $28.125 in March and $6.875 in September, about 76%, and one account has it lower still by the end of October. "Something like eighty per cent" stands.
- RAMAC's "roughly five megabytes" is five million characters, which is a little less in modern terms.
- Codd leaving for Canada because of McCarthy, and the 1974 debate changing nobody's mind. Both are the usual account and neither was checked.
- MongoDB's documents being "the tree from part one" is a simplification. It makes the point but a database specialist would qualify it.

**Ideas, not applied**

- Your point after part two: the usual telling skips what actually differs between a stored pointer and a matching value, and a lay audience needs worked examples to see it. The addendum has the explanation. Part two is the natural place for a worked example, following one question through both kinds of system.
- Part three's London example already does some of this for the query planner and could be extended.

## Sources

Only four areas were checked for this episode. "Checked" means I pulled the source up on 3 December 2026 and the claim is in it, mostly as search excerpts. Everything else is a lead from what I know.

**Checked**

- [Computer History Museum, Oracle](https://www.computerhistory.org/revolution/memory-storage/8/265): Ellison, Miner and Oates; the $2,000 stake.
- [Oracle Corporation, Wikipedia](https://www.wikipedia.org/wiki/Oracle_Corp): founded 1977 as Software Development Laboratories; Oates supplied the IBM journal article on System R; IBM kept its error codes secret; the name from a CIA project.
- [Oracle, Britannica](https://www.britannica.com/print/article/1017562): released 1979; the US Air Force at Wright-Patterson as first customer.
- [Raymond F. Boyce, Wikipedia](https://en.wikipedia.org/wiki/Raymond_F._Boyce) and [the 1995 SQL reunion transcript](https://mcjones.org/System_R/SQL_Reunion_95/sqlr95-Ray.html): Boyce's death from an aneurysm in June 1974, aged 27; SEQUEL renamed because Hawker Siddeley held the trademark.
- [UPI, 17 September 1990, "Oracle lays off 400"](https://www.upi.com/Archives/1990/09/17/Oracle-lays-off-400/5632653544000/): first quarterly loss; 400 jobs, about 10% of the domestic workforce; the share prices.
- [EDB, "PostgreSQL's incredible trip to the top"](https://www.enterprisedb.com/blog/postgresqls-incredible-trip-top-developers-0) and [DevOps Digest on the 2026 survey](https://devopsdigest.com/developers-positive-about-ai-trust-remains-conditional): PostgreSQL the most used database in Stack Overflow's survey from 2023 to 2025, and 58% in 2026.

**Leads to verify**

- Part one: batch processing on tape; RAMAC in 1956 with fifty 24-inch platters; Bachman's Integrated Data Store at General Electric; IMS built with North American Rockwell for Apollo, about 1968, and still in use; Bachman's 1973 Turing lecture title.
- Part two: Codd's biography; the June 1970 paper and its length; IBM's reaction and the speed objection; the 1974 Codd and Bachman debate; System R starting in 1973.
- Part three: Codd not being on the System R team; SEQUEL's design; Selinger's 1979 paper on cost-based planning; Ingres at Berkeley under Stonebraker and Wong.
- Part four: Ellison's early life; Ampex; Miner writing most of the first version; the Digital minicomputer; "version two" with no version one; the rewrite in C; IBM's products in 1981 and 1983; the 1986 SQL standard; Codd's 1981 Turing Award.
- Part five: Ingres distributed on tape; the company founded in 1980; QUEL; Oracle's growth and its IPO a day before Microsoft's; Ingres sold in 1990; Epstein, Sybase and the Microsoft deal of 1988; the 1992 Oracle release; Postgres started in 1986.
- Part six: Widenius, the Swedish consultancy and the Australian database it replaced; the daughters' names; the Finnish storage engine; Yu and Chen adding SQL in 1994; the 1996 rename; Sun's purchase in 2008 and Oracle's in 2010; Codd's death in 2003.
- Part seven: Amazon's and Google's systems and their papers of 2007 and 2006; the 2009 meetup that named NoSQL; Stonebraker's articles; Spanner in 2012, its clocks, and the engineers' remark about transactions; MongoDB adding transactions; Stonebraker's 2014 Turing Award.
- Addendum: how pointers were stored and navigated in IMS and CODASYL-style systems; the cost of reorganising them.

## Further ideas

*Your thoughts after listening on 3 December 2026, with what I would add to each. These could be woven into this episode or used for later ones. Nothing here has been applied to the script.*

**Databases may be several episodes**

One way to split it:

1. Origins to Oracle: the current parts one to five.
2. The free databases: MySQL, its storage engines, Oracle's purchases, MariaDB, PostgreSQL and SQLite.
3. SQL as a language: why the dialects diverged.
4. Scale: the current part seven, given room.

**The Ellison and Oracle through-line**

- Your idea: Ellison bookends the story. In 1977 he builds a company on IBM's published research, and by 2010 he owns MySQL, the free alternative to his own product.
- To add: the purchase was in two steps, five years apart. Oracle bought the storage engine first, then the database. See the next idea.
- Lead to verify: the European Commission's review of the Sun deal over MySQL, and Widenius's public campaign against it.

**Storage engines, and the fight over InnoDB**

- Your idea: explain what a storage engine is and why MySQL has them, and tell the story of MariaDB trying to get away from an engine Oracle owned and then going back to it.
- The concept: MySQL separates the part that understands SQL from the part that keeps rows on disk, and lets you choose the second part per table. MyISAM was the original default: fast, no transactions. InnoDB added transactions.
- Checked: Oracle bought Innobase, the Finnish maker of InnoDB, in October 2005. That was five years before it owned MySQL, and it left MySQL depending on a rival for its transactional engine.
- Checked: MySQL responded by announcing its own engine, code-named Falcon, in 2006. A separate project called Maria, now Aria, was started at the end of 2005 for the same reason. Oracle also bought BerkeleyDB, another MySQL engine, in February 2006.
- Checked: your memory of MariaDB is right in outline. Up to version 10.1 it used XtraDB, a fork of InnoDB maintained by a company called Percona, as its default. From 10.2 it went back to InnoDB. MariaDB's stated reason was that InnoDB had caught up and keeping the fork merged was no longer worth months of work.
- Checked: InnoDB replaced MyISAM as MySQL's default in 2010.
- Lead to verify: MyISAM descends from ISAM, an IBM file access method of the 1960s, which would link this back to part one.

**SQL dialects**

- Your idea: SQL looks like the simplest and most portable language there is, and for simple queries it is. Past that point the databases diverge sharply, which makes it one of the most fragmented languages in use. That fits the series' interest in technology and language.
- Examples that show it, all leads: how you ask for the first ten rows; how you join two strings; how dates work; how a row gets an automatic number; how you insert-or-update; and the separate procedural language each vendor bolted on.
- A possible cause to explore: the standard arrived in 1986, seven years after the first product, so the dialects existed before the grammar did. Vendors also had no reason to make leaving easy.
- A link to this episode: Ellison wanted Oracle compatible with IBM down to the error codes, and IBM refused.
- A link to episode five: national code pages are the same pattern. One standard at the bottom, and everyone extends it differently.

**SQLite**

- Your idea: it is one of those technologies that is everywhere and that almost nobody notices, in devices and software people use every day. Its developer is eclectic and opinionated. And it bucked the conventions of SQL databases while staying inside the SQL world, where MongoDB walked away from SQL altogether. Of the two rebellions, SQLite's turned out to be the more effective.
- It is absent from the script and should not be. It is a database with no server, kept in a single file and built into the program that uses it. It is in every phone and every browser, and is probably the most widely deployed database there is.
- The conventions it broke, all leads: no server and no administrator; a whole database as one ordinary file you can copy or email; loose typing, where a column will mostly accept whatever you put in it; and a project that is in the public domain but takes almost no outside code.
- The developer, all leads: Richard Hipp wrote it in 2000 for software on a US Navy ship that had to keep working with nobody there to look after a database. He built his own version control system to manage it, tests it far more heavily than its size would suggest, and has described its rival as the humble file, not Oracle.
- Where it could go: it is the natural contrast to part seven. MongoDB answered "SQL is too heavy" by dropping SQL. SQLite answered it by dropping everything around SQL and keeping the language. It also ties to the filing cabinet idea below, because it turns a database back into a single file.

**From filing cabinets to tables**

- Your idea: say more about how records were kept and looked up before computers, and how the features of the paper systems persist in the digital ones.
- The vocabulary is nearly all paper: file, record, field, table, index, key, ledger, journal, log.
- A library card catalogue kept separate drawers by author, by title and by subject, so one book could be found three ways. That is the problem of part one, and a database index is the same answer.
- Double-entry bookkeeping is a transaction in the sense of part six: two entries that must both be made.
- A punched card was one record, with fixed columns for each field. The overnight batch run from part one still exists in banking.
- All of these are leads. This could become a new opening for part one, in the way episode five opens in the print shop.
