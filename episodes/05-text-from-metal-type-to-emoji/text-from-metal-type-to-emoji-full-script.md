# Text: From Metal Type to Emoji – Episode 5 Script

Dec 3, 2026 · @Chiron

*Incantations podcast script, cleaned up from the telling on 3 December 2026. Told part by part from memory, then fact-checked; corrections are listed in the editorial notes.*

## Opening

Welcome to Incantations, episode five. This one is about text. It isn't about any particular language this time, but about the stuff underneath all of them: letters, and how a machine comes to hold one.

A letter starts out as a physical object, a little piece of metal you can pick up. Over about five hundred years it gets less and less physical, until it's just a number that everyone has agreed on. And at each step a bit of the old machinery gets left behind in the new one. You're still using some of it every day.

## Part one: Metal

Let's start in a print shop. Gutenberg's shop in Mainz, around 1450, will do, though printers in China and Korea had movable type well before him. What Gutenberg got working at scale was this. Every letter is its own small block of metal, with the shape of the letter standing up, backwards, on one end. To print a page, a person called a compositor picks those blocks out one at a time and lines them up in rows. Then you ink them, press paper on top, and there's your page.

So think about what a letter E is in that shop. It's an object. There's a compartment full of them, and you can run out. If you want to print the book in a bigger size, you need a whole new set of metal, because the size is part of the object too. The letter, its shape and its size are all one thing, and you can hold it in your hand.

A couple of words we still use come straight out of that room. The compositor kept the type in two shallow wooden trays, called cases, propped up in front of him. Capital letters went in the top one and small letters in the bottom one, because he needed the small ones more often and that put them closer to his hand. So that's all upper case and lower case mean. It's just where the trays were.

There's another pair I like. Once a page was set, all that metal was tied up. If the book sold well and you wanted more copies next year, you either left the page standing, which meant buying more type, or you broke it up and set the whole thing again. So printers worked out how to take a mould of the finished page and cast it as one solid plate. The English word for that plate was a stereotype. The French printers' word was a cliché. Both meant a block of text that had been fixed so it could be repeated without anyone having to think about it again, which is more or less what they still mean.

Now jump forward four hundred years, to the 1870s and the typewriter. A newspaper man in Milwaukee called Christopher Sholes, with a couple of friends, built one that worked well enough for Remington to manufacture. Remington made guns and sewing machines, and the first typewriters looked a lot like sewing machines, right down to a foot pedal.

What the typewriter did was put the print shop on a desk, for one person. But it's still completely physical. Each key is the end of a lever. You press it, and a metal arm with a letter on the end swings up and hits an inked ribbon against the paper.

The first model only did capitals. A few years later they wanted small letters as well, and they didn't want to double the number of keys. So they put two letters on each arm, a capital and a small one, and added a key that moved part of the mechanism, so that the other letter was the one that struck. It was called the shift key because it really did shift the machine. There's still one on your keyboard, even though nothing has moved when you press it for decades.

It's the same with the big lever on the side. When you got near the end of a line a bell rang to warn you, and you pushed the lever across. That did two things at once. It rolled the paper up one line, and it slid the whole carriage back to the start. That was the carriage return. Those two movements, up a line and back to the start, come up again later in this story as two separate things, and they've caused trouble ever since.

I should be straight about the keyboard layout. The usual story is that Sholes arranged the keys as QWERTY to stop the metal arms jamming, by keeping common pairs of letters apart. Historians argue about that. Some think his early customers, who were telegraph operators, had more to do with it. I don't think anyone knows for sure.

So that's where we begin. On a typewriter there's no text sitting inside the machine. You press, it prints, and the only place the words exist is on the paper. For words to travel down a wire, or to be stored, somebody had to turn a letter into something other than a mark. That happened on the telegraph, and it's where the first real character code comes from.

## Part two: The wire

The electric telegraph arrives in the 1830s and 40s, and the code everybody knows from it is Morse. Dots and dashes, short and long pulses down a wire.

What's worth noticing about Morse code is that the letters are different lengths. E is a single dot. Q is dash, dash, dot, dash. The common letters got the short codes, so messages would go faster. The story goes that Morse's partner, Alfred Vail, worked out which letters were common by walking into a local newspaper's print shop and counting the type in the cases. A printer keeps lots of E's and not many Q's, so the trays told him what he needed. I can't vouch for that one, but it's a nice link if it's true. The metal from part one would have shaped the first code on the wire.

Morse has a limitation, though. It's made for people. It's really a rhythm, and you need a trained operator at each end, one tapping and one listening and writing it down. It's very hard to build a machine that reads it, because the letters are all different lengths and the only thing separating them is a pause.

The person who fixes that is a French telegraph engineer called Émile Baudot, in the 1870s. His idea is simple. Make every letter the same length. In his system each letter is five signals in a row, and each of the five is either on or off. Five on-or-off signals gives you thirty-two combinations. And because every letter takes exactly the same time, a machine at the far end can keep in step and print the letters by itself. No listening, no writing down.

The sending end was odd. The operator had five keys, like a tiny piano, two under the left hand and three under the right, and played each letter as a chord. If you've heard the word baud, as in the speed of an old modem, that's him. It's Baudot's name.

Now, thirty-two combinations isn't enough. You've got twenty-six letters, ten digits and some punctuation. So Baudot did what the typewriter people were doing at about the same time. He used a shift. One of the codes means "from now on, these are letters," and another means "from now on, these are figures." The same five signals could be the letter P or the number zero, depending on which shift you were in.

That worked, but it had a weakness. If a shift code got lost in noise on the line, everything after it came out wrong. A whole sentence would arrive as a row of digits and punctuation, until the next shift put things right.

The next step comes around 1901, from a New Zealander called Donald Murray. He'd been a journalist, and he thought the piano keys were silly. So he connected the system to an ordinary typewriter keyboard. You typed, and the machine punched holes across a strip of paper tape, up to five holes for each letter. Then the tape was fed through a transmitter. He also rearranged the code so the most common letters punched the fewest holes, which saved wear on the machine.

Once you do that, the machine at the far end is really a typewriter being operated from miles away. And a typewriter needs more than letters. Somebody has to push that lever at the end of the line, and there's nobody there. So Murray added codes that don't print anything. They're instructions to the machine. One says "slide the carriage back to the start." Another says "roll the paper up a line." Those are carriage return and line feed, and he made them two separate codes. Part of the reason was that the carriage took a moment to travel back, and sending the second code gave it time to get there.

Those are the first control characters, codes that are in the text but aren't letters. There was one to ring a bell at the far end too, to get the operator's attention.

So by the 1920s you've got teleprinters in newsrooms and offices, typing to each other across the world. And text now exists in a new form. It's holes in a paper tape. You can store it, copy it, post it or send it down a wire, and it means nothing to anyone unless they know the code.

When computers turn up a few decades later, the teleprinter is the obvious thing to plug into them. The trouble is that every computer maker invents its own code.

## Part three: The number

So it's the 1950s, and computers have arrived. A computer needs some way for people to type things in and get things printed out, and the teleprinter already exists, so that's what gets plugged in.

But a computer needs more characters than the old five-signal telegraph code can give it. So each manufacturer makes up its own bigger code. IBM's came out of its punched card business, which went all the way back to counting the American census in 1890. Other companies did their own thing. Sometimes two machines from the same company used different codes.

A man at IBM called Bob Bemer did a survey of this around 1960, and found something like sixty different character codes in use. I'd want to check the exact figure, but it was dozens. It meant you couldn't take a tape from one machine and read it on another. What one machine wrote as the letter A might come out on another as a seven, or a bracket.

So an American standards committee was set up to agree on one code. It had computer people on it and telegraph people on it, and they argued for about three years. What they published in 1963 was called the American Standard Code for Information Interchange. ASCII.

The first big argument was how many signals per character, how many bits. Five was the old telegraph size. Six gave you sixty-four codes, which wasn't enough for capitals and small letters together. Eight seemed wasteful, because every extra bit cost money on a telegraph line and space on a tape. And they really didn't want a shift, because of the problem we saw in part two, where one lost shift code scrambles everything after it. So they settled on seven. That gives a hundred and twenty-eight codes, which was enough for everything they wanted, with no shifting.

The way they filled in those hundred and twenty-eight is where you can see the old machines. The first thirty-two codes aren't letters at all. They're control codes, taken more or less straight from the teleprinter. Carriage return is in there, and line feed, and the bell. If you've ever made a terminal beep, you sent it code number seven, and that's the teleprinter bell.

My favourite is delete. Almost all the control codes are down at the bottom, in the low numbers. Delete is on its own, right at the top, number one hundred and twenty-seven. In binary that's all seven bits switched on. The reason is paper tape. If you punched a wrong character into a tape, you couldn't fill the holes back in. What you could do was back the tape up one step and punch out all seven holes on top of the mistake. Every tape reader knew to skip a row where everything was punched. So delete had to be the code with all the holes, and it still is.

There's one more that you'll know from the keyboard. Terminals had a key called control. If you held it down and pressed a letter, it sent one of those low control codes instead of the letter. Control and G sent the bell. Control and M sent carriage return. And control and D sent code number four, which the standard calls "end of transmission." That's why, on a Unix system today, you press control D to say you've finished typing input. You're sending a telegraph operator's sign-off.

The other thing that happened in 1963 was a machine. The Teletype company brought out a teleprinter called the Model 33, which spoke ASCII and was cheap. It became the standard thing to sit at if you used a computer in the sixties and seventies. Ken Thompson and Dennis Ritchie wrote Unix sitting at them. It's why a terminal in Unix is still called a TTY. That's short for teletype.

And it's where the two movements from part one finally cause their trouble. A teleprinter needs both codes at the end of a line: carriage return to go back, and line feed to move down. The Unix people decided that inside a file, one code was enough, and they picked line feed. Later on, Microsoft's DOS kept both, the way the teleprinter had it. Apple's early Macs used just one as well, but they picked carriage return. So you ended up with three ways of ending a line of text, and files that looked broken when they moved between systems. If you've ever had Git complain at you about line endings, that's a lever on the side of a typewriter.

So now a letter is a number, and for the first time most of the industry agrees on which number. But notice the first word in the name. It's the American standard. There are a hundred and twenty-eight codes, and there's no pound sign in there and not a single accented letter. And most computers were about to start storing things in groups of eight bits, not seven, which left one bit spare.

## Part four: The spare bit

ASCII worked very well, as long as you were American. If you were British, the first thing you noticed was that you couldn't type a pound sign. If you were French or German you couldn't spell properly, and if you were Greek or Russian you couldn't write your own language at all.

The first fix was fairly crude. Countries were allowed to make their own versions of the seven-bit code, by taking a few of the punctuation marks and swapping in the characters they needed. The British version swapped the hash sign for the pound sign. The Scandinavian versions needed room for letters like the A with a ring on it, and the O with a line through it, so they gave up the square brackets, the curly braces, the backslash and the upright bar.

That was fine for writing a letter. It was not fine if you were a programmer. Think about what a C program looks like without curly braces or square brackets. People in Sweden and Denmark in the 1980s read and wrote code where every brace showed up on the screen as an accented letter, and they just got used to it. The C language even had a feature added for them, three-character sequences beginning with two question marks, that you could type in place of the missing symbols. Hardly anyone used it, but it stayed in the language for decades.

Then the hardware changed, and it looked as though the problem would go away. From the mid sixties computers settled on the eight-bit byte as the basic unit of storage. ASCII only needs seven bits. So in every byte there was one bit left over, and one more bit doubles the number of codes. You had the hundred and twenty-eight ASCII characters, and now room for another hundred and twenty-eight on top.

The trouble was that everyone filled the top half differently.

When IBM brought out the PC in 1981, it put in a mixture: some accented letters, some Greek letters for maths, a set of lines and corners for drawing boxes on the screen, and a couple of smiley faces. Then it turned out that wasn't right for most of the world, so there were more versions. One for Western Europe, one for Greek, one for Russian, one for Hebrew, and so on. They were called code pages. Apple did its own for the Mac. Microsoft did another set for Windows. The international standards people did a set as well, and theirs didn't quite match anyone else's.

Here's what that meant in practice. A text file is just a row of bytes. Nothing in the file says which table to use to read it. So say someone in Athens types a document in Greek and sends it to a colleague in Moscow. The bytes arrive perfectly. But the computer in Moscow looks each one up in the Russian table, and what comes out on screen is a page of Cyrillic letters that mean nothing. Nobody has made a mistake. The two machines just disagree about what byte number two hundred and twenty-five is.

It also meant you couldn't mix. A file used one table. You couldn't put Greek and Russian in the same document, because there was only one top half and it could only belong to one of them.

The Russians came up with a clever trick for part of this. A lot of older email systems still assumed seven bits, and simply threw the eighth bit away. That turned Russian text into garbage. So the people who designed the main Russian code laid out the Cyrillic letters in what looks like a strange order. It isn't alphabetical. It's arranged so that if the top bit gets knocked off, each Russian letter turns into the Latin letter that sounds most like it. Your message arrived looking odd, with the capitals and small letters swapped round, but you could still read it out loud and understand it.

And then there's East Asia, where none of this helps at all. Japanese uses thousands of characters. Two hundred and fifty-six codes is nowhere near enough. So in Japan, and China, and Korea, they went to two bytes for a character, and Japan alone ended up with three different ways of doing it that didn't agree with each other. Japanese even has a word for what you see when the wrong one is used. It's mojibake, which means something like "changed characters". Programmers everywhere use that word now.

So that's the state of things by the late 1980s. A letter is a number, but which letter it is depends on where the computer was sold. There were hundreds of these tables.

Around then, a few engineers at Xerox and at Apple started saying that this was absurd, and that there should be one table with every character from every language in it. They also thought they knew how big it needed to be, and on that they were wrong.

## Part five: One table

The people involved were Joe Becker and Lee Collins at Xerox, and Mark Davis at Apple. Becker had worked on Xerox's office computers, which had to handle Japanese and Chinese and Arabic, so he knew the code page mess from the inside. They started meeting in 1987, and Becker gave the idea a name, Unicode. In 1988 he wrote it up. One code, for every character, in every language.

His proposal was to go from eight bits to sixteen. Sixteen bits gives you sixty-five thousand codes, a bit more. He'd looked at how many characters were in ordinary modern use around the world, Chinese and Japanese included, and he reckoned sixty-five thousand was plenty. So every character would be exactly two bytes. He called it wide-body ASCII, like a wide-body jet. The same thing as before, just bigger.

The size was the part that got the attention at the time. But I think the more important thing Unicode did was a change in how you think about a letter.

Go back to the print shop for a moment. That piece of metal was three things at once. It was the letter E. It was a particular shape of E, in a particular typeface, at a particular size. And it was the physical thing you stored and moved about. You couldn't separate those.

Unicode pulls them apart. First there's the character, which is just the idea of the letter. Capital E, whatever it looks like. Each character gets a number and an official name, and that's all Unicode itself decides. Then there's the shape, which is a font's job and nothing to do with the code. And then, separately again, there's the question of how you write that number down as bytes in a file. Those are three different layers now, and you can change one without touching the others.

The first hundred and twenty-eight numbers were kept exactly the same as ASCII, by the way. So ASCII is still sitting there at the bottom of it, teleprinter bell and all.

To make everything fit in sixty-five thousand, they had to make one hard choice, and it's still argued about. Chinese, Japanese and Korean share a huge set of characters with a common origin, but over the centuries each country has come to draw some of them a little differently. Unicode decided that those were the same character with different shapes, and gave them one number. The shape, remember, is the font's job. A lot of people in Japan especially didn't like that, and some still don't. They'd say it's as if someone had decided for you that two of your letters were really the same.

Unicode version one came out in 1991, and the timing mattered, because some big systems were being designed just then. Microsoft was building Windows NT. A few years later came Java, and then JavaScript. All three looked at Unicode, saw that a character was sixteen bits, and built that in at the bottom. In all of them a string is a row of sixteen-bit units.

And then sixty-five thousand turned out not to be enough. Once you count rare Chinese characters, and historical scripts, and everything scholars wanted, it was well short. So in 1996 Unicode was extended to hold just over a million. Today around a hundred and seventy thousand of those are in use.

But that left the early adopters stuck. Their characters were sixteen bits wide and the new ones didn't fit. The patch was to represent each of the new characters as a pair of sixteen-bit units. It works, but it means the original promise, that every character is the same size, is gone. You can see it for yourself in JavaScript or TypeScript. Take a string with one emoji in it and ask for its length, and you get two.

That sixteen-bit format is called UTF-16. It's also what the PHP 6 project tried to switch to, which is the story from last episode.

So by the early nineties there's an agreed table, but there's still a practical problem with using it. Sixteen bits per character doubles the size of every English text file. Worse, it fills them with zero bytes, and in C a zero byte means the string has ended, so nearly every existing program would break. The Unix people in particular wanted nothing to do with it.

The answer to that came from two of them, over dinner, in 1992.

## Part six: The placemat

This one happens in a single week, in September 1992, at Bell Labs in New Jersey. The two people are Ken Thompson and Rob Pike. Thompson is the same Ken Thompson from episode one, the one who wrote the first version of Unix in a few weeks while his wife was away. By 1992 he and Pike were working on a successor to Unix called Plan 9.

We know the story because Pike wrote it down himself, about ten years later, in an email, because he was fed up with other people getting it wrong. So it's first-hand, but it's one person's memory.

Plan 9 was meant to handle every language properly, so it needed Unicode. And they had the problem I mentioned at the end of the last part. Sixteen-bit characters broke everything in a Unix-style system. Text files doubled in size, and they were full of zero bytes, which every C program takes to mean "stop here."

Other people were working on this too. A group that included IBM had a proposal for a way of storing Unicode that would be safe for Unix. On a Wednesday they rang Bell Labs and asked the Plan 9 people to look it over. Thompson and Pike looked, and thought it could be done better.

That evening they went out to a diner to eat, and Thompson worked out a new design on the placemat. They went back to the lab that night. Thompson wrote the code to pack and unpack characters. Pike started going through the system's libraries and changing them over. By the Friday, according to Pike, the whole of Plan 9 was running on the new format. That's two days after the dinner.

So what was on the placemat? It's simple enough to say out loud.

A character takes a different number of bytes depending on its number. Anything in ASCII, so ordinary English letters, digits and punctuation, takes one byte, and it's exactly the same byte it always was. That has a very useful result. Every plain ASCII file that already existed was also a correct file in the new format, without changing anything. And old programs that knew nothing about it mostly carried on working.

Everything outside ASCII takes two, three or four bytes. And all of those bytes have their top bit switched on, the spare bit from part four. So they can never be mistaken for an ASCII character, and there are no stray zero bytes to confuse a C program.

The part Thompson added, which the earlier proposal didn't have, is about finding your place. The first byte of a character tells you how many bytes it has. And the bytes that follow all start with the same fixed pattern, one that a first byte never uses. So if you land in the middle of some text, or a byte gets lost on the way, you can tell straight away that you're in the middle of a character, and skip forward to the start of the next one. You lose one character and no more.

Think back to the telegraph in part two, where one lost shift code turned the rest of the message into nonsense. This is the fix for that, about a hundred years on. And giving the commonest characters the shortest codes is the same idea Morse had.

It has costs. Chinese and Japanese text takes three bytes for a character, where the sixteen-bit format takes two. And you can't jump straight to the hundredth character any more. You have to count from the start.

They called it UTF-8, and it took a long time to win. Windows and Java were already committed to sixteen bits. On the web, pages went on using the old code pages for years. UTF-8 only became the most common format on the web around 2008. But it kept going. Today it's about ninety-nine per cent of websites, and it's the default in most newer languages.

That could be the end of the story. One table, one sensible way of storing it, nearly everywhere. But in the late nineties, Japanese mobile phone companies had started adding little pictures to their text messages, and those were about to end up in the table too.

## Part seven: Little pictures

In Japan in the late nineties, mobile phones could already send short messages and look at simple web pages, years before that was normal anywhere else. In 1999 the phone company DoCoMo launched a service like that, and a young employee there called Shigetaka Kurita drew a set of a hundred and seventy-six tiny pictures to go with it. Each one was twelve dots by twelve dots. There was a heart, a sun, an umbrella, a few faces, a train. He's usually given the credit for inventing them, though an earlier set from a rival company has turned up since.

The Japanese name was emoji. It just means "picture character." The second half, moji, is the same word that's in mojibake from part four.

And you can probably guess what happened next, because it's part four again. Each phone company gave its pictures its own codes. If you sent a heart from one network to a friend on another, it might arrive as a blank square, or as some different picture.

It got sorted out because of two American companies. Google wanted Gmail to work properly in Japan, and Apple wanted to sell the iPhone there, and you couldn't do either without these pictures. So their engineers went to the Unicode people and proposed adding them to the table. That was accepted in 2010. A year later Apple switched on the emoji keyboard for everyone, not only in Japan, and within a couple of years the whole world was using them.

That had two effects that I think are interesting.

The first is that emoji fixed a lot of broken software. They were given numbers up in the high part of the table, above the first sixty-five thousand. And a great many programs had been written assuming nothing up there mattered, because until then it was mostly rare Chinese characters and ancient scripts, and the people who needed those weren't complaining loudly enough. Now millions of ordinary users were typing those high characters every day, and things broke where everyone could see.

The well-known one is the MySQL database. Its setting called UTF-8 could only store characters of up to three bytes, and emoji need four. So people would save a message with a smiley in it, and the database would reject it or cut it short. Everyone had to fix their code. And once it was fixed for emoji, it was fixed for the rare Chinese characters as well.

The second effect is stranger. Emoji made it hard to say what one character is.

A few years in, people asked, quite reasonably, for different skin tones. The way that was done was not to add a new picture for every combination. A face with a skin tone is two numbers in a row: the face, and then a second code which means "make that one darker," or lighter. Your phone sees the pair and draws one picture.

Then it went further. The family emoji, with two parents and two children, is four separate people, with an invisible joining code between each of them. That's seven numbers, and about twenty-five bytes, for what looks to you like one character. A flag is two special letters side by side, the country's two-letter code.

So suppose you ask how long a piece of text is. One thing on the screen might be one character as far as you're concerned, seven as far as Unicode is concerned, eleven if you ask JavaScript, and twenty-five bytes on disk. All of those are correct answers. There isn't a single right one any more.

Which brings me back to where we started.

In the print shop, a letter was a piece of metal, and nobody had to ask what one character was, because you could pick it up. On the typewriter it was a lever that made a mark. On the telegraph it became a pattern of pulses, and then holes in a tape. In the computer it became a number, first in a table that depended on your country, and then in one table for everybody. And now a single character on your screen can be a short list of numbers, which your phone puts together into a picture at the moment it shows it to you. Over five hundred years it's gone from something you hold to something that's worked out fresh each time.

But the old machines haven't quite gone. You still press shift, though nothing shifts. You still press a key marked return. Your files still end their lines with a code that tells a teleprinter to roll the paper up. Delete is still the row with all the holes punched out. And capital letters are still upper case, because of where a printer kept a wooden tray.

That's episode five. Thanks for listening.

## Editorial notes

This episode was told live, one part at a time, from an outline and not from a finished script. The text above is what was spoken, with the changes listed here.

**Corrected after fact-checking (changed in the script)**

- Part five: Lee Collins was at Xerox with Joe Becker, not at Apple. As told, both Collins and Davis were placed at Apple.
- Part five: Becker coined the name Unicode in 1987 and wrote the proposal in 1988. As told, both happened in 1988.
- Part five: characters in use changed from "about a hundred and sixty thousand" to "around a hundred and seventy thousand". Unicode 17.0 has 159,801. Unicode 18.0, scheduled for 15 September 2026, brings it to 172,848. I saw the beta and draft pages for 18.0, not a final release page.
- Part six: UTF-8's share of websites changed from "something like ninety-eight per cent, though I'd want to check" to "about ninety-nine per cent".
- Part seven: Kurita is now "a young employee", not "a young designer". He was on the planning team and has said he is neither an artist nor a designer.

**Cleaned up**

- The opening no longer refers to your suggestion for the angle.
- The "shall I carry on" prompts and the repeats after interruptions are removed.

**Still shaky**

- Bemer's count of about sixty codes. His 1960 survey exists, but I could not confirm the number.
- The Vail print-shop story. Many sources repeat it, and at least one calls it "supposedly".
- Why Murray gave common letters the fewest holes. One source says to reduce wear on the machinery, another says to keep the tape strong. The script says wear.
- Murray as the originator of separate carriage return and line feed codes. Widely stated, not confirmed from a primary source.
- UTF-8 overtaking other encodings on the web "around 2008".
- The QWERTY origin, which the script already presents as disputed.

**Found while checking, not added**

- The Russian code's letter order was inherited from Russian Morse code and telegraph codes, which paired each Cyrillic letter with a similar-sounding Latin one. That would tie part four back to part two.
- Pike says the placemat was left behind at the diner.
- Picture sets older than Kurita's have been found: SoftBank's from 1997, and others from 1988 and 1990.

## Sources

"Checked" means I pulled the source up on 3 December 2026 and the claim is in it. Most were read as search excerpts, not full pages. "Leads" come from what I know and were not looked up.

**Checked**

- [History of Information, "Morse transmits the first message"](https://www.historyofinformation.com/detail.php?id=471) and [Hackaday, "Do you know Vail code?"](https://hackaday.com/2024/12/27/do-you-know-vail-code): Vail counting type in a Morristown newspaper's cases. Hackaday calls it "supposedly".
- [Baudot code, Wikipedia](https://en.wikipedia.org/wiki/Baudot_code): five-bit code from the 1870s; five piano-type keys, two fingers of the left hand and three of the right; baud named after him; Murray's keyboard perforator and tape transmitter.
- [Donald Murray, University of Auckland history display](https://www.cs.auckland.ac.nz/historydisplays/FifthFloor/Murray/MurrayMain.php) and [Donald Murray, Wikipedia](<https://en.wikipedia.org/wiki/Donald_Murray_(inventor)>): born in New Zealand in 1865; drawn in by newspapers' use of telegraphy; typewriter keyboard driving a modified Baudot code.
- [NBS Technical Note 478](https://nvlpubs.nist.gov/nistpubs/Legacy/TN/nbstechnicalnote478.pdf): the X3 standards committee set up in 1960 because of the chaos in data representation.
- [Bemer, "Survey of coded character representation", CACM](https://cacm.acm.org/author/r-w-bemer/page/2): the survey exists. The count of codes was not confirmed.
- [ASCII definition, LINFO](https://www.linfo.org/ascii.html): first 32 codes are controls; delete is 127 because all holes were punched to erase a position on paper tape.
- [KOI8-R, Wikipedia](https://en.wikipedia.org/wiki/KOI8-R) and [KOI character encodings, Wikipedia](https://en.wikipedia.org/wiki/KOI_character_encodings): pseudo-Latin letter order; stripped eighth bit leaves a case-reversed transliteration; the order comes from Russian Morse and telegraph codes.
- [Early years of Unicode](https://www.unicode.org/history/earlyyears.html) and [Unicode history summary](https://www.unicode.org/history/summary.html): Becker and Collins at Xerox, Davis at Apple, late 1987; the "Unicode 88" paper; the 16-bit design.
- [Unicode mailing list, 2002](https://www.unicode.org/mail-arch/unicode-ml/y2002-m01/0611.html): Becker coined the name in 1987.
- [Unicode 17.0](https://unicode.org/versions/latest) and [Unicode 18.0 beta announcement](https://blog.unicode.org/2026/05/unicode-180-beta-review-opens-for.html): 159,801 characters in 17.0; 172,848 planned for 18.0.
- [Rob Pike, "UTF-8 history" email, 2003](https://www.cl.cam.ac.uk/~mgk25/ucs/utf-8-history.txt): the Wednesday call, the diner, the placemat, who wrote what that night, Plan 9 converted by Friday, and what the earlier proposal lacked.
- [W3Techs, character encodings](https://w3techs.com/technologies/overview/character_encoding/all): UTF-8 on about 99% of websites in 2026.
- [NTT, "The world's most familiar face"](https://www.global.ntt/?p=1074) and [Shigetaka Kurita, Wikipedia](https://en.wikipedia.org/wiki/Shigetaka_Kurita): 176 pictures on a 12 by 12 grid for i-mode in 1999.
- [Emojipedia, "Correcting the record on the first emoji set"](https://blog.emojipedia.org/correcting-the-record-on-the-first-emoji-set/): SoftBank's 1997 set predates DoCoMo's.
- [Unicode Technical Report 51](https://www.unicode.org/standard/reports/tr51/tr51-4.html) and [the 2009 proposal](https://www.unicode.org/L2/L2009/09025r-emoji.pdf): Google and Apple engineers' proposal; carrier emoji added in Unicode 6.0 in 2010; emoji keyboard in iOS 5 in 2011.
- [MySQL worklog 1213](https://dev.mysql.com/worklog/task/?id=1213): the old utf8 stored at most three bytes; utf8mb4 added for four.

**Leads to verify**

- Part one: movable type in China and Korea before Gutenberg; upper and lower type cases; stereotype and cliché as printers' words; Sholes, Remington and the foot pedal; the shift key arriving a few years after the first model; the QWERTY dispute.
- Part two: Murray's date of about 1901 and his time as a journalist; the bell code.
- Part three: the reasoning for seven bits; control D as end of transmission; the Teletype Model 33 in 1963 and Unix's TTY; line feed in Unix, both codes in DOS, carriage return on early Macs.
- Part four: the British and Scandinavian seven-bit variants; C trigraphs; the original IBM PC character set; Japan's three encodings; the meaning of mojibake.
- Part five: "wide-body ASCII"; Han unification and the objections to it; Unicode 1.0 in 1991 and the 1996 extension to just over a million; sixteen-bit strings in Windows NT, Java and JavaScript.
- Part six: the details of how UTF-8 packs bits; UTF-8 passing other encodings on the web around 2008.
- Part seven: skin tones as a second code; the family emoji as seven code points, eleven sixteen-bit units and twenty-five bytes; flags as two letters.
