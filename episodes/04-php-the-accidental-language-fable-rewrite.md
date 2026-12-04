# PHP: The Accidental Language – Episode 4 Script (Fable rewrite)

Dec 3, 2026 · @Chiron

*Incantations podcast script. A second telling of episode four, written fresh; the original script is untouched. None of this version has been narrated yet.*

## Opening

Welcome to Incantations, episode four. Today's subject is PHP: the language nobody designed, that almost nobody admits to loving, and that at one time or another has run most of the web.

In earlier episodes we met languages that began with an idea. Lisp began with a theory of computation, Smalltalk with a vision of a child's computer, Perl with a linguist's ear. PHP began with a man who wanted to know who was reading his CV. So this episode asks a slightly uncomfortable question. If the language with no theory, no design and no taste beat all the ones that had them, what was it getting right? The answer, I think, has very little to do with the language itself, and a great deal to do with a hosting account that cost a few dollars a month.

## Part one: The page turned inside out

It's 1994, and Rasmus Lerdorf has a home page. He was born in Greenland, grew up in Denmark and Canada, and he's a young engineer with his CV on the web at a time when almost nobody has one. And he's curious about something very human. Who is looking at it?

Finding out is harder than it sounds. A web page in 1994 is a file. The server hands it over and forgets it ever happened. To make a page do anything, even count its own visitors, you need the mechanism we met in the Perl episode: CGI, the Common Gateway Interface. The server receives a request, starts a program, and sends back whatever that program prints. Most people wrote those programs in Perl. Lerdorf wrote his in C. Accounts differ on whether there was a Perl version first. The official PHP history says C from the start, and Lerdorf has said he found Perl too slow for the job. Either way he ended up with a handful of small C programs that logged his visitors, and he called them Personal Home Page Tools.

Other people with home pages wanted the same thing, so in June 1995 he released the source code. Then he kept going. He added a way to read what somebody had typed into a web form, and a way to talk to a database, and the bundle picked up a clumsy double name, PHP/FI, the FI standing for Forms Interpreter.

Now hold on to who this man is, because it matters for everything that follows. Lerdorf has spent thirty years cheerfully telling audiences that he never meant to write a programming language, had no idea how to write one, and just kept adding the next logical step. In a talk in 2003 he put it more bluntly: "I really don't like programming." He built the tool so that he could program less. Compare that with the people we've met so far. McCarthy wanted to describe computation itself. Alan Kay wanted to change how children think. Larry Wall wanted a programming language that worked the way human language works. Lerdorf wanted to get to the end of the task and go home.

And yet buried in those tools was one idea that was better than anything his rivals had. It's the foundation of the whole story, so let me take it slowly.

With a Perl CGI script, you wrote a program, and the program printed a web page. Every line of the page, every heading and every table, was a print statement inside your code. The program came first, and the page was something it produced. Which meant that to make a web page do anything at all, you first had to be a programmer.

Lerdorf turned that inside out. In PHP you wrote an ordinary web page, the HTML you already had, and where you needed something to happen you opened a little tag and dropped in a line of code. The page came first. Code was the exception. If you were one of the thousands of people in 1996 who had taught themselves HTML by viewing the source of other people's pages, you didn't have to become something else. You opened the file you already had, added one line that printed today's date, saved it, and pressed refresh. And it worked. There was no compiling and no deploying, and no cryptic server error about malformed headers, which was the standard greeting CGI gave to beginners.

If that sounds familiar, it should. It's the move Visual Basic made on Windows in the last episode. Hide the machinery, let people start from the thing they already know, and they turn into programmers without noticing it happen. Visual Basic did it with a form and a button. PHP did it with a web page and a tag.

By the spring of 1998 the tools were installed on something like sixty thousand domains, about one in a hundred of the whole web at the time, which is astonishing for one man's side project. It was also the limit of what one man's side project could bear. The thing was slow, its parser was fragile, and it was about to be rescued by two students who had never met him.

## Part two: The students who took it away from him

In 1997, at the Technion, Israel's institute of technology, two students called Andi Gutmans and Zeev Suraski had a university project to build: an online shop. They picked Lerdorf's tools, because they were the quickest way to get a database onto a web page, and they hit the limits almost at once. PHP was fine for a visitor counter. It couldn't carry anything shaped like a real application.

What they did next is the first strange decision in this story. They didn't switch to Perl, and they didn't file a complaint. They rewrote the parser, the heart of the language, from scratch. Then they got in touch with the stranger whose project it was, and showed him.

The second strange decision is his. Put yourself in Lerdorf's position. Two students you've never met have rewritten the core of your creation and would like theirs to replace it. Most founders of most projects would bristle. Lerdorf looked at it, agreed it was better, let work on his own version stop, and joined them in announcing theirs as the official successor. That became PHP 3, released in June 1998.

I think this is the hinge of PHP's whole character, and I should say plainly that this is my own reading, not a story you'll find told this way elsewhere. Perl was Larry Wall's language, and when Perl needed a future, everybody waited for Larry. Python had Guido van Rossum, who for decades carried the half-joking title of benevolent dictator for life. PHP, from 1997 onwards, had nobody. Its founder had shown that he didn't regard it as his. He's said since that a project where he made every decision could never have grown. So PHP became a language run by whoever turned up and did the work.

You can hear both consequences of that for the rest of the episode. One is the mess. Nobody with taste was in charge, so nobody ever said no, and we'll come to what that did to the language. The other is a kind of toughness. A project with no visionary can't be paralysed waiting for the vision. Keep that in your pocket for when we reach PHP 6.

PHP 3 was the point where the tools became a language. The syntax was tidied and made consistent. But the feature that mattered most was a dull one: it was easy to extend. If you knew a little C, you could write a module that connected PHP to another database, or an image library, or a mail server, and dozens of people promptly did. It's the pattern we saw with CPAN in the Perl episode, pointed downwards. Perl programmers shared Perl with each other. PHP's contributors wired the language into every piece of software a website might need to talk to, so that for the person writing the page, it was all just there.

The name grew up too. "Personal Home Page" sounded small for something running real businesses, so the letters were kept and the meaning changed, to PHP: Hypertext Preprocessor. The first P stands for PHP. It's a recursive acronym, a programmers' joke in the tradition of GNU, which stands for "GNU's Not Unix".

Gutmans and Suraski weren't finished. Almost as soon as PHP 3 shipped they began rewriting the core again, this time as a separate engine that could be improved without disturbing the language on top. They named it by blending their own first names, Zeev and Andi: Zend. PHP 4 arrived on the Zend Engine in May 2000, a great deal faster, and the pair founded a company, Zend Technologies, to sell tools and support around it. Like C before it, PHP now had a quiet commercial backbone while staying free.

So by 2000 PHP was a real language with a real engine. That still doesn't explain why it won. Perl was richer, better loved, and already everywhere. To see why PHP beat it, we have to stop looking at languages altogether, and look at the price of a web hosting account.

## Part three: A few dollars a month

Here I'm going to stitch something together myself. The technical pieces are well documented, but I haven't found the story told in one place as the reason PHP won. So treat it as my argument, and check it against the sources at the end.

Picture the web hosting business around 1999. Ordinary people and small businesses didn't run servers. They rented a corner of someone else's: one machine, hundreds of customers, a few dollars a month each. You were given a login, you uploaded your files, and that was the entire relationship. The hosting company's profit depended on one number, which was how many customers it could pack onto a machine before the machine fell over.

Now look at Perl from that company's point of view. Plain CGI was safe but expensive. Every single request started a fresh copy of Perl, ran the script, and threw the whole thing away. A busy guestbook could bring a shared machine to its knees. The fast alternative was a module called mod perl, which kept Perl alive inside the web server between requests. That was wonderful if the server was yours. On a machine shared by hundreds of strangers, it meant their code sat inside your web server indefinitely, holding on to memory and able to reach into the server's own workings. Most cheap hosts looked at that and declined.

PHP also ran inside the web server, which is why it was fast. The difference was a property that nobody at the time thought was clever. In PHP, every request starts from nothing. The script runs, builds the page, and then everything it created is destroyed. Nothing survives to the next request. Memory leaks can't pile up over the weeks, and one visitor's mistake can't poison the next visitor's page. It was later given a respectable name, the shared-nothing architecture, but it began as plain crudeness. Lerdorf had never designed a way for programs to stay alive, because he'd been counting visitors to a CV.

For the hosting company it was ideal. They installed PHP once, and every customer had it. All you did was give your file a name ending in dot PHP. So PHP was switched on, by default, on practically every cheap hosting account in the world, and Perl's fast mode mostly wasn't. A teenager with pocket money could have a database-driven website the same afternoon.

I should be fair about the cost, because the version of this story that PHP's admirers tell tends to skip it. Running everyone's scripts inside one web server meant that everyone's scripts ran as the same user. On a carelessly configured host, your neighbour's script could simply read your files, database password included. PHP's answer was a feature called safe mode, and PHP's own manual admitted that solving the problem inside the language was architecturally the wrong place to do it. Safe mode was eventually removed. So the arrangement was never safe. It was cheap, and at a few dollars a month, cheap won.

This is "worse is better", from episode one, in about the purest form you'll find. Richard Gabriel coined the phrase for C and Unix beating Lisp. I'd argue PHP on shared hosting is the better example.

Two other things rode along with it. The first was an acronym, LAMP: Linux, Apache, MySQL, PHP. It's usually credited to a German computer magazine in 1998. Every part was free and ran on cheap hardware, and together they became the default recipe for a website that did something.

The second is my favourite detail in the episode, and it's easy to overlook. The PHP manual, on PHP's own website, let anyone add a note underneath any page. So under the official description of every function there grew a long tail of comments from strangers: here's an example, here's the trap I fell into, here's how to get round it. If you were fourteen and teaching yourself, the manual wasn't a reference book. It was a room full of people who'd had your exact problem last year. This was years before Stack Overflow existed.

So that's the machine. A language you could start from a web page, a business model that put it on every server, and a manual that taught you as you went. What came out of that machine was most of the web we used in the 2000s, and also the worst reputation in programming.

## Part four: What the machine made

Start with what people built, because the list is the argument.

There was phpBB, which ran a great share of the internet's forums in the 2000s. There was phpMyAdmin, which gave you a web page for poking at your own database, and which hosting companies took to installing for you. And then there are three pieces of software that deserve a moment each.

The first is Wikipedia. When Wikipedia launched in January 2001 it ran on a small wiki engine called UseModWiki, which was written in Perl and kept every article as a separate text file. Within a year it was buckling under the traffic. A student in Cologne, Magnus Manske, who was also a Wikipedia editor, wrote a replacement in his spare time, in PHP, with a MySQL database behind it. English Wikipedia switched over in January 2002. In the Perl episode I said that PHP ate Perl's lunch on the web. That's the meal, on one plate. The software that grew into MediaWiki has been PHP ever since.

The second is WordPress. In 2003 a blogging tool called b2 had been abandoned by its author. Two of its users, Matt Mullenweg, a nineteen-year-old in Houston, and Mike Little, in Stockport, forked it and gave it a new name. WordPress was the shared-hosting machine working exactly as designed. You downloaded it, uploaded it to your few-dollar account, filled in a form in your browser, and five minutes later you had a website you could publish to. By W3Techs' count it runs roughly two in every five websites on Earth. Hold on to WordPress. It comes back.

The third was written in a Harvard dormitory in 2004, by a student who needed something quick and picked the quick thing. Thefacebook dot com was PHP. That comes back too.

Now the other side of the ledger.

PHP had grown one practical step at a time, with no one in charge to say no, and it showed. The function names had no pattern. Some used underscores and some didn't. When you searched a piece of text, you could never remember which came first, the thing you were looking for or the thing you were looking in, because it changed from one function to the next. And there's a story about this which I'd have dismissed as a joke, except that it comes from Lerdorf himself, on the PHP developers' mailing list in 2013. In the very earliest version, he said, when PHP had fewer than a hundred functions, the way it looked a function up was by the length of its name. So he chose names partly to spread their lengths out evenly. A language's vocabulary, shaped by a shortcut in a lookup table from 1994. You couldn't invent a better emblem for the whole enterprise.

Some of it was worse than untidy. There was a setting called register globals, switched on by default for years. With it on, anything a visitor put in the web address became a variable in your program. So if your code checked a variable called admin to decide whether to show the control panel, a visitor could type admin equals one on the end of the address and, unless you'd been careful, become one. There was magic quotes, which tried to make visitors' input safe for databases automatically, did half the job, and left people believing they were protected. Add ten thousand tutorials that showed beginners how to paste whatever a visitor typed straight into a database query, and PHP became a leading reason that a generation of websites got hacked.

I don't think that was an accident, or bad luck. It's the same fact as the success, seen from behind. PHP let people who weren't programmers put programs on the public internet. That was the gift and that was the hazard, and you couldn't have had one without the other.

Both of those features were eventually switched off and then removed. But by 2012 the verdict was in. A long blog post called "PHP: a fractal of bad design" went round the whole industry, and PHP settled into its role as the language serious programmers made jokes about. By the usual counts it ran more websites than every other server language put together, and nobody respectable would admit to liking it.

Which is exactly the moment the story turns. Because by then the biggest PHP site in the world had a problem that jokes couldn't fix, and it was measured in data centres.

## Part five: Facebook's expensive problem

By 2009 the site from the Harvard dormitory had hundreds of millions of users, and it was still PHP. Facebook's own engineers put the scale at four hundred billion PHP page views a month. And here the bargain at the centre of this episode came due.

PHP's bargain, remember, was to spend the machine's time in order to save the human's. Interpret everything fresh on every request, check nothing in advance, throw it all away afterwards. On a few-dollar hosting account the machine's time was nearly free. At Facebook's size it was an enormous cost: buildings full of servers, most of them busy re-reading the same PHP.

The obvious answer was the one everybody on the internet was offering them for nothing. Rewrite it in a proper language. Facebook's reply is worth dwelling on, because it's this series' favourite subject. They said no, and the reason was people. PHP was the reason a new engineer could be useful almost at once. The company had, by its own count, more than a million users for every engineer it employed. It could afford more servers far more easily than it could afford to slow those engineers down.

So an engineer called Haiping Zhao tried something that sounds, on first hearing, unhinged. He set out to write a program that would read Facebook's entire PHP codebase and translate it into C++, which could then be compiled into machine code like any other C++ program. PHP was never meant to be compiled. It's a language where a variable can be a number one moment and a list the next, and where a program can assemble new code as a piece of text and run it on the spot. Zhao's translator had to work out, across millions of lines, what the types probably were. It handled the wildest features by simply refusing to support them.

It took a small team about two years. They called it HipHop, and Facebook announced it in February 2010 with a number: on average, about half the processor time to serve the same pages. This is FORTRAN's bet from the first chapter of episode one, the bet that a translator can be trusted to do what clever humans do by hand. It had been placed again fifty-three years later, on a language built in complete ignorance of it.

HipHop had a price, though, and it was a familiar one. The whole of Facebook now compiled into one enormous program, the story goes more than a gigabyte of it, and building that took long enough that the edit-and-refresh joy of PHP was gone for the people working on it. They had saved the machine's time by spending the humans'. So they went round again. The second attempt, called HHVM, was a just-in-time compiler. It ran the PHP as written, watched which parts were used most, and compiled those to machine code while the site was running. That's the trick that had made Java fast, and then JavaScript. By early 2013 it had replaced the original.

And then they did the thing that always seems to come next. In 2014 Facebook released Hack, a dialect of PHP with types you could add gradually, a file at a time, and a checker that caught mistakes before the code ran. If that sounds like TypeScript, it's the same idea, two years later, for the same reason: a vast codebase in a language that checks nothing, and too many engineers for anyone to hold it all in their head.

Here's the twist, and it sets up what follows. For a few years HHVM was simply a faster PHP than PHP, and it was free for anyone to use. Wikipedia moved to it. The people who maintained the real PHP were being beaten at their own language by a single company. That embarrassment turned out to be the best thing that ever happened to them, and we'll see what they did about it. Facebook, meanwhile, drifted. In 2018 its team announced that HHVM would stop running PHP altogether and support only Hack. The fork had rescued the language's reputation for speed, and then it left.

So PHP itself now had to answer a question it had been dodging for a decade. What was the next version going to be? The last time it had tried to answer that, the result was a ghost.

## Part six: The ghost of PHP 6

In 2005 the PHP developers decided what the next great version would be. PHP 6 would understand the whole world's writing.

It was a real problem. PHP had grown up assuming that a piece of text was a row of bytes, one byte to a character, which is true for English and wrong for most of humanity. The web was going global, and PHP sites were mangling Chinese, Arabic, even a French accent, in a hundred small ways. So a project began, led by a developer named Andrei Zmievski, to rebuild the handling of text from the bottom of the language to the top.

And they made one fateful choice. Inside PHP 6, every piece of text would be stored in a format called UTF-16, because that was what the big Unicode library they were building on used. The trouble is that almost nothing outside PHP spoke UTF-16. Web pages arrived in another format, UTF-8. Databases answered in UTF-8. The page you sent back was UTF-8. So everything that crossed PHP's border, in either direction, had to be converted, on every request, and ordinary text took up twice the room once it was inside. For a language whose entire job is carrying text from a database to a browser, that was a tax on everything it did. How text got this complicated deserves an episode of its own, and I'd like to tell it one day.

The work dragged. Years went by. Publishers, reasonably assuming that a version announced in 2005 would exist by 2008, printed books about PHP 6. There were PHP 6 books in the shops for a language that was never released.

You'll recognise this, because we've been here before. Perl 6 was announced in 2000 with the coffee mugs hitting the wall, and Perl spent fifteen years in the shadow of its own promised successor. PHP was now five years into the same story.

What happened next is, for me, the centre of this episode. In March 2010 the PHP developers gave up. They said, more or less in public, that this wasn't working. The Unicode branch was set aside. Everything else that had been built for PHP 6 and worked, they lifted out and released in the ordinary versions people were already running. There was no apocalypse and no exegesis. They wrote off five years and went back to shipping.

Why could PHP do that when Perl couldn't? I think it goes back to Lerdorf handing his language to two students in 1997, and again this is my reading. Perl 6 was Larry Wall's vision, set out in essays he had named after books of revelation. Nobody could cancel it, because it belonged to someone. PHP 6 was a branch in a code repository. It belonged to no one, so the people doing the work could simply stop. The absence of a visionary, the very thing that made PHP ugly, is what let it walk away from a mistake.

Then came the push from outside. Facebook's HHVM was running PHP faster than PHP did. So in 2014 an engineer at Zend, Dmitry Stogov, started an experiment with a couple of colleagues. They left the language alone and rebuilt the way the engine laid out its data in memory, so that it used far less of it and spent far less time chasing from one place to another. They called the branch PHP next generation. On real applications, WordPress among them, the project reported it running up to twice as fast.

That became the next major version, and there was a vote on what to call it. With all those books in circulation, the project chose to skip a number. There would never be a PHP 6.

PHP 7 was released on the third of December 2015. And here is the coincidence I can't leave alone. Perl 6, after fifteen years, was released at Christmas 2015. Three weeks apart. In the same month, one community finally received the future it had been promised since the year 2000, and the other shipped the version it built after admitting that its future had failed. One delivered a beautiful language to a small room. The other offered a quarter of the web a doubling in speed, with nothing to rewrite.

PHP 7 also brought something the PHP of register globals could never have imagined. You could declare what type a value had to be, and have the language enforce it. The argument over that was fierce, types won, and every version since has added more. PHP was slowly taking back its original bargain.

But notice who each half of that upgrade was for. The speed went to everybody. The types went to a much smaller group. Because by now there were really two PHPs, and they had almost nothing to say to each other.

## Part seven: Two PHPs

The first PHP is WordPress, and the world around it.

WordPress made a promise to its users very early, and it's the opposite of the promise most software makes. Most software says: upgrade, and you'll get something better. WordPress says: upgrade, and nothing you have will break. The plugin somebody wrote for you in 2009 should still run. For years after PHP 7 came out, WordPress went on supporting versions of PHP that the PHP project itself had declared dead, because some hosting company somewhere still ran them, and behind that hosting company was a bakery whose website mustn't go down.

The price of that promise is that WordPress's code looks, on purpose, like PHP from the era it was born in. Professional programmers wince at it. The people who run a bakery, a parish newsletter or a small-town newspaper have never noticed and will never care. Every episode of this series has had a story about a language breaking compatibility and losing its people: Perl 6, Python 3, Visual Basic dot NET. WordPress is the control experiment. It never broke anything, and it got two-fifths of the web. It's the shared-hosting bargain from part three, kept faithfully for twenty years.

The second PHP started from embarrassment.

Through the 2000s, if you wanted to use someone else's PHP code, you mostly downloaded a zip file and copied it into your project by hand. Perl had had CPAN since 1995. Then in 2012 two developers, Nils Adermann and Jordi Boggiano, released Composer, a proper dependency manager, and PHP programmers could finally build on each other's work the way everyone else did. Around the same time the authors of the main frameworks sat down together and agreed common standards, so that a piece from one project would fit into another. Add the fast engine and the types from PHP 7, and by the middle of the 2010s PHP had quietly acquired everything a modern language is supposed to have.

What it had never had, in twenty years, was the thing we noticed it lacked back in part two. Someone with taste, who says no.

Taylor Otwell was a programmer in Arkansas, working in a large corporate team that wrote dot NET, Microsoft's platform from the last episode. In the evenings he was building his own projects in PHP, and he was using a popular framework of the day called CodeIgniter. It irritated him. It didn't even include a way for users to log in. He had seen what Ruby on Rails felt like, and he knew from his day job what a well-engineered platform looked like underneath. So late in 2010 he started writing his own, and released it in June 2011. He called it Laravel, and gave it a tagline that told you exactly what he was up to: the PHP framework for web artisans.

Artisans. In PHP. It was almost a provocation.

Laravel's pitch was never that it was faster, or more correct. Its pitch was that it was nice. The code you wrote with it read almost like English sentences. The names were chosen with care, and they were consistent, which in PHP was a novelty in itself. The command-line tool that wrote your boilerplate for you was called Artisan. Everything about it carried the message that somebody had thought about how this would feel. It's the tradition of Matz designing Ruby for the programmer's happiness, and of Larry Wall caring how a line of code sits in the hand. It had arrived, late, in the one language built by a man who didn't like programming.

And then Otwell did something the PHP project itself had never managed. He built a world around it. Jeffrey Way's Laracasts taught a generation through short, friendly videos. The first Laracon conference, in 2013, had about ninety people in the room; a decade later it had nearly a thousand. Otwell sold tools on top of the free framework, for setting up servers and deploying to them, and in 2024 the side project became a company with fifty-seven million dollars of venture funding and plans for its own hosting platform.

This is the Microsoft story from the last episode, run backwards. Microsoft won developers by owning the platform they had to build on. Laravel began with developers' affection and grew the platform afterwards.

So by the middle of this decade the picture was settled, and a little odd. One PHP, enormous and unfashionable, keeping its promise never to change. And another, small and loved, with one person's taste at the centre of it. Which makes it all the stranger what that person announced on the first of December 2026.

## Part eight: Beyond PHP

On the first of December 2026, Taylor Otwell announced Laravel Rust.

It's worth being exact about what it is, because the name invites the wrong guess. It isn't a faster engine underneath the PHP framework, and it isn't a translation of it. It's a second framework, written in Rust, one of the strictest and fastest languages in common use, which we met in episode one as a long reply to C's memory problems. It has the same shape as Laravel, the routing, the database models, the queues, the mail, and Laravel's own announcement calls it "not a blind port". Your application compiles down to a single program. Nothing is interpreted, and a whole class of mistakes is caught before anything runs.

Two things about it belong in this history.

The first is how it was made. In a letter to his community, Otwell said he built it in two months, leaning heavily on AI coding agents, and he set that against the fifteen years the original has taken. He was just as firm that the design was his: every interface and every convention, he wrote, chosen and tuned by hand. So the taste was human, and most of the typing wasn't.

The second is the question he asks in that letter, and I find it the most affecting thing in this whole story. Laravel's entire reason for existing was that code should be pleasant for a person to write and to read. That was the gift he brought to a language built by a man who didn't like programming. And now he asks, in public, where a framework built around human comfort stands when people write and read less and less code themselves. He even asks what it means for his own career. His answer is that the comfort was never really the point. Laravel, he says, is a way of building things, a set of conventions and guardrails. And then comes the line that I expect will be quoted for years: "Programming languages are an implementation detail of that philosophy."

Now let me be careful, because it would be easy to make this neater than it is. You'll see it said that Otwell argued scripting languages were a trade of machine speed for human convenience, and that agents have cancelled the trade. I went looking for that in his own words and didn't find it. What he says is narrower: if people aren't reading every line, you want a strict compiler reading it for them. The bigger argument is one that commentators, and I, are laying on top. I think it's a fair reading. But it's ours.

The other cautions are ordinary ones. This is a beta, days old as I tell this. The headline figure, eighteen times the throughput of the PHP version, comes from Laravel's own tests on Laravel's own hosting. Otwell says the PHP framework is not going into maintenance and that both will be developed side by side. Founders always say that, and sometimes it's true. Nobody yet knows whether the people who love Laravel will follow it into Rust.

## Closing

So here is the thread, as well as I can pull it.

PHP made one bargain and never wavered from it. Spend the machine's time to save the human's. Interpret everything, check nothing, start from scratch on every request, and in exchange let a person who only knows how to make a web page add one line and press refresh. Every strange thing in this episode is that bargain seen from a different side: the hosting accounts, the manual with strangers' notes in it, the hacked guestbooks, the bakery's website that still works, and Facebook's buildings full of servers.

I don't think the history of programming languages is a line that moves steadily towards the human. Episode one ended with types coming back, with Go and Rust handing work to the machine's checker again. It's more like a negotiation that gets reopened whenever one side's time changes price. Cheap hosting reopened it in 1999. Facebook's electricity bill reopened it in 2010. And something has plainly reopened it now.

But I'd put the weight somewhere else. What PHP got right was never the language. Lerdorf told us that himself, for thirty years, and nobody quite believed him. What it got right was the height of the door. It let in people who had no business being programmers, and they built Wikipedia's engine, and two-fifths of the web, and the largest social network on Earth. It also let in every one of their mistakes.

Today the door is lower than PHP ever made it. You can describe a website in a sentence and get one. Behind that sentence there may be Rust, or PHP, or something not yet invented, and by Otwell's account it hardly matters which. Lerdorf wanted to program less. Everybody is about to get his wish.

Which leaves the question this series keeps circling. The magic was always the feeling that a few words could make the machine do your bidding. When the words are plain English and the door is flat on the ground, who still knows what's behind the curtain, and how much does it matter that somebody does?

That's episode four. Thanks for listening.

## Editorial notes

What changed from the original episode four script, so the two can be compared.

**Structure**

- Four parts became eight, each sized to be read aloud in one go (roughly 550 to 750 words).
- Facebook has its own part. In the original it shared a part with PHP 6, PHP 7 and Composer.
- WordPress runs through parts four, seven and the closing, where the original gave it one sentence.
- The opening now states a question, and the closing answers it, where the original opened straight into 1994.

**New material**

- Lerdorf handing the language to Gutmans and Suraski is treated as the hinge of PHP's character, and used again to explain why PHP 6 could be abandoned when Perl 6 could not. This is my interpretation and is flagged as such both times.
- PHP 7 and Perl 6 shipping in the same month, December 2015.
- Wikipedia starting on a Perl wiki engine and moving to PHP in January 2002.
- The security cost of shared hosting under mod\_php, and the manual's own admission about safe mode.
- Why PHP 6 failed in detail: the UTF-16 decision.
- Facebook's stated reason for not rewriting: engineer speed, not sunk cost.

**Corrections to the original**

- The original's closing said every new language for seventy years moved the line towards the human. That contradicts episode one. The new closing treats it as a negotiation that reopens.
- The original attributed to Otwell the argument that interpreted languages traded speed for human convenience and that agents end the trade. That argument is not in his announcement or his letter. Part eight now says so.
- The original said Lerdorf started in Perl. Sources disagree, and the script now says that.
- The original quoted the letter three times. This version quotes it once and paraphrases the rest.

**Cut from the original (restore if missed)**

- The version-by-version list of type features (7.4, 8.0, 8.1) and PHP 8's JIT.
- The PHP Foundation and Nikita Popov's departure.
- Named products and projects: Drupal, Joomla, Symfony, the PSR standards, Livewire, Inertia, Forge, Envoyer, Vapor, Nova, Eloquent, Blade.
- PHP 5.3's namespaces and closures.

**Where to review hardest**

- Part three. The hosting argument is stitched together by me from separate sources.
- The two "my reading" passages in parts two and six.
- Part eight. It rests on sources that are two days old.
- The trail for a future episode on text, in part six, assumes that episode will happen.

## Sources

"Checked" means I pulled the source up on 3 December 2026 and the claim is in it. Several were read as search excerpts, not full pages, so they are worth opening before anything is published. "Leads" come from what I know and were not looked up.

**Checked**

- [History of PHP, php.net manual](https://www.php.net/manual/en/history.php.php): CGI programs in C to track visits to a CV; source released June 1995; Gutmans and Suraski's rewrite for a university e-commerce project; about 60,000 domains by May 1998; PHP 3 in June 1998; the Zend rewrite; the PHP 6 Unicode project of 2005, led by Andrei Zmievski, using UTF-16; the PHP 7 naming debate. It places the two students in Tel Aviv. Other accounts say the Technion in Haifa.
- [Boing Boing, 2021](https://boingboing.net/2021/10/11/the-renowned-programmer-who-created-php-hates-programming-and-said-hes-not-a-real-programmer.html): Lerdorf's 2003 remarks about not liking programming and never intending to write a language. Secondary; the original talk should be found.
- [Cybercultural, "1995: PHP launches"](https://cybercultural.com/p/1995-php-quietly-launches-as-a-cgi-scripts-toolset/): Lerdorf on Perl being too slow and still requiring code that prints HTML.
- [Simon Willison quoting Lerdorf](https://simonwillison.net/2021/Nov/22/rasmus-lerdorf/): the function-name-length story, from Lerdorf's 2013 post to the PHP internals list.
- [MediaWiki history](https://www.mediawiki.org/wiki/UseModWiki) and [MediaWiki timeline](https://meta.wikimedia.org/wiki/MediaWiki_timeline): UseModWiki in Perl with one text file per page; Magnus Manske's PHP script; the switch on 25 January 2002.
- [Why we don't use mod\_php, beasts.org](https://beasts.org/support/hosting/php/mod_php), [PHP bug 37000](https://bugs.php.net/bug.php?id=37000), [Chris Shiflett, "Shared Hosting", 2004](https://shiflett.org/articles/shared-hosting): every customer's script running as the web server's user; shared hosting as a driver of PHP adoption.
- [PHP manual, Safe Mode (2003 copy)](https://cs.auckland.ac.nz/references/php/2003/features.safe-mode.html): the manual calling a PHP-level fix architecturally incorrect.
- [HipHop for PHP: Move Fast, Facebook Engineering, 2010](https://engineering.fb.com/2010/02/02/developer-tools/hiphop-for-php-move-fast/): two years of work; PHP to C++; about 50% less CPU; 400 billion page views a month; a million users per engineer; why not rewrite.
- [Ending PHP Support, and The Future of Hack, HHVM blog, 2018](https://hhvm.com/blog/2018/09/12/end-of-php-support-future-of-hack.html): HHVM dropping PHP.
- [Resetting PHP 6, LWN, March 2010](https://lwn.net/Articles/379909/): the UTF-16 decision, conversion costs, PHP 6 books on shelves since 2008.
- [PHP RFC: Name of Next Release of PHP](https://wiki.php.net/rfc/php6): PHP 6 started 2005, abandoned 2010; the case for skipping to 7.
- [PHP 7.0.0 release announcement](https://www.php.net/releases/7_0_0) and [php.net news archive 2015](https://www.php.net/archive/2015.php): released 3 December 2015; "up to twice as fast" is the project's own claim.
- [Perl Weekly, 28 December 2015](https://perlweekly.com/archive/231.html): Perl 6's first release at Christmas 2015. Sources give the 24th or the 25th.
- [W3Techs, November 2015](https://w3techs.com/blog/entry/wordpress-powers-25-percent-of-all-websites): WordPress on 25% of websites.
- [Colorlib WordPress statistics](https://colorlib.com/wp/wordpress-statistics/): W3Techs figure of about 40% in October 2026, down from a 43.6% peak in early 2025. Secondary; check [W3Techs](https://w3techs.com/technologies/details/cm-wordpress) directly.
- [Laravel, Wikipedia](https://en.wikipedia.org/wiki/Laravel) and [Syntax podcast 824 with Taylor Otwell](https://syntax.fm/show/824/taylor-otwell-s-opinions-on-php-react-laravel-and-lamborghini-memes/transcript): CodeIgniter lacking authentication; started late 2010 at a .NET shop; June 2011 release; Laracon growing from 90 to 950.
- [Accel invests $57M into Laravel, 2024](https://laravel.com/blog/accel-invests-57m-into-laravel): the funding and Laravel Cloud.
- [Introducing Laravel Rust, 1 December 2026](https://laravel.com/blog/introducing-laravel-for-rust): what it is; the "blind port" phrase; his reasoning about strict compilers; the 18x figure from internal benchmarks.
- [A letter to the Laravel community, 1 December 2026](https://laravel.com/blog/a-letter-to-the-laravel-community): two months with cloud agents; hand-curated design; the question about human ergonomics and his career; languages as an implementation detail; Laravel PHP not entering maintenance.
- [SiliconANGLE, 1 December 2026](https://siliconangle.com/2026/12/01/laravel-launches-rust-framework-in-beta-and-opens-laravel-cloud-to-rails-django-and-go/): the benchmarks were Laravel's own, on Laravel Cloud.

**Leads to verify**

- Lerdorf's birth in Greenland and upbringing in Denmark and Canada.
- Lerdorf saying a project where he made every decision would not scale. Seen only as an excerpt of a TechRadar interview.
- Why cheap hosts declined mod\_perl. This is the weakest link in part three: I know the technical reasons but have no source for hosts' actual decisions.
- LAMP coined by Michael Kunze in the German magazine c't in 1998.
- When user notes were added to the php.net manual.
- WordPress origins: b2 by Michel Valdrighi; Mullenweg aged nineteen in Houston; Mike Little in Stockport; the five-minute install.
- WordPress supporting end-of-life PHP versions for years after PHP 7.
- register globals on by default until 2002; it and magic quotes removed in PHP 5.4.
- "PHP: a fractal of bad design", 2012.
- PHP running more websites than all other server languages combined (W3Techs).
- HipHop's binary exceeding a gigabyte. The script says "the story goes".
- HHVM replacing HipHop in production in early 2013; Hack released in 2014; Wikipedia moving to HHVM.
- PHPNG begun in 2014 by Dmitry Stogov with Xinchen Hui and Nikita Popov.
- Composer released in 2012 by Nils Adermann and Jordi Boggiano; the framework interoperability group formed in 2009.
- Jeffrey Way and Laracasts.
