# PHP: The Accidental Language — Episode 4

*Incantations — podcast script, cleaned-up draft. Parts 1–2 were narrated in conversation; Parts 3–4 are written fresh and unreviewed.*

## Part 1: Personal Home Page Tools

Our story begins in 1994 with Rasmus Lerdorf, a programmer born in Greenland and raised in Denmark and Canada. He had a personal web page with his CV on it, and he wanted to know who was reading it. This was the very early web: a page was a static HTML file, and doing anything dynamic — even counting visitors — meant writing a CGI program. As we heard in the Perl episode, most people wrote those in Perl. Lerdorf started in Perl too, but switched to C for speed and wrote a small set of CGI tools to log visitors and show a counter. He called them Personal Home Page Tools.

Other people with home pages wanted the same thing, so he kept adding bits. In June 1995 he posted them publicly on Usenet as PHP Tools version 1.0. Soon after came a form interpreter, which could read data submitted from an HTML form and do something with it, such as saving it to a database. That release became PHP/FI — Personal Home Page / Forms Interpreter.

Lerdorf has always been delightfully frank about this. He's widely quoted as saying he never intended to write a programming language, had no idea how to write one, and just kept adding the next logical step. He's also said he didn't much like programming, and built PHP so he could program less. Hold on to that. It's the opposite of how Lisp, Smalltalk or even Perl were born: no grand theory, no linguistics, no vision — just one practical problem after another, solved in whatever way worked that day.

But buried in PHP/FI was a genuinely important idea, the foundation of everything that follows. It turned the CGI model inside out.

With a Perl CGI script, you wrote a program, and that program printed HTML; every bit of the page was a print statement inside your code. PHP flipped that. You wrote an ordinary HTML page and dropped little bits of code into it, between special tags. The page came first; code was the exception. For a web designer who already knew HTML, the difference was enormous. You didn't have to become a programmer to start. You took the page you already had, opened a tag, added one dynamic line, saved it and refreshed your browser. That was the whole development cycle — no compiling, no deploying, no puzzling over cryptic server errors about headers.

It's the same democratising move Visual Basic made on Windows: hide the machinery, let people start with what they know, and they'll grow into programmers without noticing.

By 1997, PHP/FI 2.0 was in use on tens of thousands of sites. That brings us to two students at the Technion in Haifa, Israel: Zeev Suraski and Andi Gutmans. Building an e-commerce application for a university project, they picked PHP/FI and quickly hit its limits. The parser was fragile and slow, and it simply wasn't built for anything big. So they did something bold: they rewrote the core from scratch, got in touch with Lerdorf, and he agreed to make their version the official successor.

That became PHP 3, released in June 1998 — the moment PHP became a proper language. It had a more consistent syntax, basic object support and, crucially, an extension system, so developers could easily write modules connecting PHP to new databases, image libraries and protocols. A community of contributors grew around it, and extensions exploded. The name changed too. "Personal Home Page" sounded a bit small for a growing language, so it became a recursive acronym: PHP: Hypertext Preprocessor — a very hacker joke, in the spirit of GNU standing for "GNU's Not Unix".

Suraski and Gutmans weren't finished. They rewrote the core again as a separate engine, named Zend — a blend of Zeev and Andi. PHP 4, released in May 2000, ran on the Zend Engine and was dramatically faster. They also founded Zend Technologies to support PHP commercially. So, like C before it, PHP quietly picked up a commercial backbone while staying free and open.

## Part 2: How PHP Took Over the Web

To understand PHP's spread, picture the web hosting business around 1999. Most people and small businesses didn't run their own servers. They rented a little space on a shared host — often one machine with hundreds of customers — for a few dollars a month. You got an FTP login, uploaded your files, and that was it.

PHP fitted that world almost by accident. It ran as an Apache module, mod\_php, so the host installed it once and every customer could use it: you just gave your file a .php ending. Perl was awkward on shared hosting. Plain CGI was slow, because every request started a fresh Perl process. The fast option, mod\_perl, kept interpreters alive inside the web server — risky when hundreds of strangers shared a machine, since one badly written script could leak memory or interfere with another customer's site. Many hosts simply didn't offer it.

PHP's design had a quietly brilliant property that people only fully appreciated later: every request starts from nothing. Your script runs, builds the page, and then everything is thrown away. It's called a "shared-nothing" model, and it sounds primitive, but it means a bug in one request can't poison the next. Hosts could pack many customers onto one server, and when a site grew you could scale out by adding identical servers. Some of the biggest sites on the internet came to rely on exactly that simplicity.

Then came a four-letter acronym: LAMP — Linux, Apache, MySQL and PHP (or sometimes Perl or Python). It's generally credited to the German computer magazine *c't*, in 1998. Every piece was free, every piece ran on cheap commodity hardware, and together they became the default recipe for a dynamic website. MySQL and PHP grew up together: countless tutorials showed you how to connect to a database, pull out some rows and loop over them in your HTML, all in one file.

One more underrated ingredient was the documentation. The PHP manual on php.net let users add comments beneath every function, so examples, gotchas and workarounds sat right under the official text. The manual became a living, community-written knowledge base — type php.net followed by a function name and you landed on its page. For self-taught developers it was a lifeline, years before Stack Overflow.

The result was an explosion of PHP applications anyone could download, upload and run. phpMyAdmin gave you a web interface to your database. phpBB powered a huge share of the internet's forums in the 2000s. Wikipedia's software, MediaWiki, moved to PHP early on. Drupal and Joomla became major content management systems. In 2003, Matt Mullenweg and Mike Little forked a small blogging tool called b2 and named it WordPress, which by common estimates now runs over 40% of all websites. And in 2004, a Harvard student named Mark Zuckerberg wrote a little site called thefacebook.com — in PHP.

But this ease of use had a dark side, and PHP earned a reputation that has followed it ever since.

The language grew one practical step at a time, and it showed. Function names were famously inconsistent — some with underscores, some without — and argument orders varied, so you could never remember whether the needle came before the haystack. Lerdorf has even said that, in the very early days, function lookup used the length of a name as a crude hash, so he picked names partly to spread their lengths out. Whether or not that explains every oddity, it's the perfect emblem of PHP's anything-that-works origins.

Some features were worse than quirky — they were dangerous. The infamous one was `register_globals`. Visit a page with something like `admin=1` tacked onto the URL, and PHP would helpfully create a variable called `$admin` set to 1, unless your code was careful. "Magic quotes" tried to escape user input automatically, did only half the job, and gave people false confidence. Combined with tutorials that glued user input straight into SQL queries, PHP code became a major source of SQL injection attacks and hacked websites. Both features were eventually switched off by default and later removed, but by then the reputation had stuck.

By around 2012, a blog post titled "PHP: a fractal of bad design" was making the rounds, and PHP had become the language programmers loved to mock. It was everywhere, and nobody respectable admitted to liking it.

But right at the moment PHP was most mocked, it was quietly reinventing itself — partly because the biggest PHP site on the planet had a very expensive problem.

## Part 3: The Reinvention

### Facebook's expensive problem

By the late 2000s, the little site Zuckerberg wrote in his dorm room was serving hundreds of millions of people — and it was still PHP. That shared-nothing simplicity scaled out beautifully, but every page view meant interpreting PHP afresh, and at Facebook's size, interpretation cost real money: thousands of servers, megawatts of power. Rewriting millions of lines of PHP in another language was unthinkable. So Facebook did something very much in the spirit of this series: instead of changing the language, it changed what ran it.

In 2010, Facebook revealed HipHop for PHP, a project led by engineer Haiping Zhao. HipHop translated PHP source into C++, then compiled that into a single enormous native binary. It was a strange, brute-force answer — FORTRAN's bet on the compiler, applied to a scripting language never designed to be compiled — and Facebook reported cutting the CPU needed to serve its pages roughly in half. But it had costs: builds were slow, deploys meant shipping a giant binary, and some of PHP's more dynamic features couldn't be supported.

So Facebook tried again, this time with a just-in-time compiler: HHVM, the HipHop Virtual Machine. Instead of compiling everything in advance, HHVM watched the code as it ran and compiled the hot paths to machine code — the same trick that made Java and JavaScript fast. By 2013 it had replaced the original HipHop in production.

Then, in 2014, Facebook went further and released Hack: a dialect of PHP with gradual typing. You could add type annotations bit by bit to existing code, and a type checker would catch errors before anything ran. Sound familiar? It's the same gradual-typing idea TypeScript brought to JavaScript in 2012 — a type system wrapped around a scripting language that was never designed for one, adopted incrementally across a giant existing codebase. Over time, HHVM drifted away from PHP and eventually became Hack-only, going its own way.

### The PHP 6 that never was

Meanwhile, the PHP project itself was stuck — and here the story rhymes with Perl. Around 2005, work began on PHP 6, whose headline feature was native Unicode throughout the language. PHP had grown up in a world of English text and single-byte characters, and the web was going global. But retrofitting Unicode into every corner of a language and its vast extension ecosystem proved brutally hard. Performance suffered, progress stalled, and in 2010 the effort was abandoned. Books had already been published about PHP 6.

Unlike Perl, though, PHP didn't let a promised future freeze the present. Many of PHP 6's other features were folded into the 5.x line: PHP 5.3, in 2009, brought namespaces and closures. And when the next major version finally arrived, the project voted to skip the number 6 altogether, to avoid confusion with the ghost.

### PHP 7: twice as fast

The pressure from HHVM was real. If Facebook could run PHP that much faster, why couldn't PHP itself? In 2014, Dmitry Stogov at Zend, working with Xinchen Hui and Nikita Popov, began an experimental branch called PHPNG — "next generation" — that reworked the engine's core data structures to use far less memory and far fewer pointer hops. It became the basis of PHP 7, released in December 2015, and for many real applications it was roughly twice as fast as PHP 5.6 while using noticeably less memory. For WordPress-sized parts of the web, that was a free speed-up simply by upgrading.

PHP 7 also brought something that would once have been unthinkable: scalar type declarations and return types, with an optional strict mode. The debate over them was fierce, but they landed. Over the following years the type system kept growing — typed properties in PHP 7.4, union types in PHP 8.0, enums and readonly properties in 8.1. PHP 8.0, in 2020, also added a JIT compiler of its own. The language of `register_globals` was turning into something you could reason about.

In 2021, when Nikita Popov — one of the most prolific core contributors — moved on to other work, JetBrains and a group of companies from across the PHP world set up the PHP Foundation to fund core development. The language that had always been held together by volunteers and one company now had an institution behind it.

### The ecosystem grows up

The other half of the reinvention happened outside the core. Through the 2000s, sharing PHP code was messy: you copied libraries into your project by hand, or used the clunky PEAR system. Then in 2012, Nils Adermann and Jordi Boggiano released Composer, a dependency manager, along with its package repository, Packagist. It's PHP's answer to CPAN and npm — and once it arrived, PHP developers could finally build on each other's work properly.

Alongside it, a group of framework authors formed the PHP Framework Interop Group in 2009 and wrote shared standards, the PSRs, for things like autoloading and coding style, so code from one project could plug cleanly into another. Symfony, Fabien Potencier's framework, broke itself into reusable components that other projects could borrow.

So by the mid-2010s, PHP had a fast engine, a real type system, a package manager and shared standards. All it needed was someone to make it feel joyful — and that brings us to Laravel.

## Part 4: Laravel, and Beyond PHP

### A framework for artisans

In 2011, Taylor Otwell was a developer who had been working in .NET and was building side projects in PHP. He was using CodeIgniter, a popular lightweight framework of the time, but kept running into gaps — it didn't even have built-in user authentication. Ruby on Rails, as we saw in episode one, had shown how pleasant web development could feel, with convention over configuration and sensible defaults. Otwell wanted that feeling in PHP. So he built his own framework and released it in June 2011. He called it Laravel, and its tagline became "The PHP Framework for Web Artisans".

That word "artisans" says a lot. Laravel's pitch wasn't primarily performance or enterprise features. It was taste. Its database layer, Eloquent, let you treat rows as objects with expressive, readable methods. Its templating language, Blade, was clean and simple. Its command-line tool, Artisan, generated boilerplate and ran tasks for you. The API was designed to read almost like English. It's the lineage of Matz designing Ruby for programmer happiness, and of Larry Wall caring about how code feels to write — brought to PHP, the language everyone mocked.

The pivotal moment came with Laravel 4 in 2013, which was rebuilt on Composer as a collection of components, standing on the shoulders of Symfony's parts. Laravel became the showcase for everything modern PHP had learned: packages, standards, and well-designed APIs.

### More than a framework

What set Laravel apart was the world built around it. Jeffrey Way's Laracasts taught a generation of developers through short, friendly screencasts. Laracon conferences brought the community together. And Otwell built a business on top of the open-source framework: Forge for provisioning servers, Envoyer for zero-downtime deploys, Vapor for serverless hosting, and Nova for admin panels. Community projects like Livewire and Inertia let Laravel developers build modern, interactive front ends without abandoning the framework's approach.

This was the Microsoft lesson, run in reverse. Microsoft won by owning the platform developers built on. Laravel won by giving developers so much delight that the platform grew around them. In 2024, Laravel raised a major venture investment, and in 2025 it launched Laravel Cloud, its own hosting platform. The framework born from one developer's side project had become a company with an ecosystem — and a place in the PHP world comparable to what Rails had been for Ruby.

### December 2026: Laravel Rust

And that brings us to the end of our story, which, at the time of writing, is barely a day old.

On 1 December 2026, Taylor Otwell announced the first beta of Laravel Rust. It isn't a speed-up package for PHP, or a Rust extension under the hood. It's a separate, full-stack web framework written in Rust — built on Rust's Axum and Tokio libraries — bringing Laravel's routing, middleware, sessions, authentication, database models, queues, mail, workflows and testing helpers into a compiled, type-checked world. An application compiles into a single binary. Laravel describes it as "not a blind port of Laravel to Rust", but Laravel "reimagined in idiomatic Rust". And Laravel PHP isn't going anywhere: Otwell was clear that the PHP framework continues, with significant releases of its own.

The most striking part is how it was built. In a letter to the Laravel community, Otwell wrote that over two months he "made heavy use of cloud agents", which made it possible to "reimagine Laravel in two months instead of fifteen years". He was equally clear that it isn't a "slop fork": every API surface, convention and page of documentation, he said, was hand-curated by him. And the reasoning, as reported in coverage of the launch, goes like this: interpreted languages like PHP, Ruby and Python traded runtime speed so that humans could write less boilerplate and move faster. If coding agents now write much of the code, that trade stops making sense — why pay a permanent performance tax to avoid type annotations that a machine is happy to write?

It's worth being careful here. The framework is a beta, the performance figures are Laravel's own, and whether developers follow it into Rust is an open question. But as a moment in this history, it's remarkable.

## Closing

Think back to where we started. Rasmus Lerdorf built PHP because he didn't much like programming and wanted to program less. PHP's whole bargain was to spend the machine's time to save the human's — interpret everything, check nothing in advance, let a designer drop a line of code into a page and hit refresh. That bargain built a huge share of the web.

Over thirty years, PHP slowly took that bargain back, step by step: a real engine, a JIT, types, standards. And now its best-loved framework has stepped outside the language altogether, into one of the strictest, fastest languages there is — because, in its creator's argument, the humans aren't doing the typing any more.

The history of programming languages has always been a negotiation between machine time and human time. For seventy years, every new language moved the line a little further towards the human. Laravel Rust is a hint that the line may be about to move the other way — and that what matters most is no longer the language you type in, but the taste and judgement you bring to what gets built. PHP, the accidental language, may turn out to be the first to show us what comes after.

That's episode four. Thanks for listening.

## Sources for the Laravel Rust section

- [Introducing Laravel Rust](https://laravel.com/blog/introducing-laravel-for-rust) — Laravel blog announcement.
- [Taylor Otwell, "A letter to the Laravel community"](https://x.com/taylorotwell/status/2127833915755000011) — on building it with cloud agents in two months.
- [Laravel Rust and Cloud for every framework](https://laravel.com/blog/laravel-rust-and-laravel-cloud-for-every-framework) — Laravel blog.
- [SiliconANGLE coverage](https://siliconangle.com/2026/12/01/laravel-launches-rust-framework-in-beta-and-opens-laravel-cloud-to-rails-django-and-go/) — launch report, including Laravel's own benchmarks.
- [Flavio Copes, "The complete guide to Laravel Rust"](https://flaviocopes.com/laravel-rust/) — summary of the reasoning about agents and runtime cost (secondhand; check against Otwell's own posts).

*Parts 1–4 otherwise rely on general knowledge and haven't been source-checked.*
