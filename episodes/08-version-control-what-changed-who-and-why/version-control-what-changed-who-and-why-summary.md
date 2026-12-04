# Episode 8: Version Control: What Changed, Who, and Why — summary

Script: [version-control-what-changed-who-and-why-full-script.md](version-control-what-changed-who-and-why-full-script.md)

**Angle.** The draughtsman's revision block already held everything a commit holds: version, date, author, description and a pointer to the change. The episode follows two threads from paper to agents: whether to store snapshots or changes, and whether the truth lives in one central place. It ends with the frontier labs outgrowing Git, where the open question becomes who is accountable for a change a machine made. Told live on 4 December 2026. Part seven was added after research, and the part six to seven transition was reworked for the write-up.

**Chapters**

1. Ink, Tracing Paper and the Revision Block: master drawings and blueprints, the revision block and its triangle, engineering change notices, redlining and proof marks. Paper stores the whole document and notes changes alongside.
2. Patches, Punch Cards and diff: patched paper tape, sequence numbers in card columns 73 to 80, CDC UPDATE and MODIFY mod sets, Hunt–McIlroy diff, and Larry Wall's patch (1985).
3. Locks, Libraries and the Lone Server: SCCS and the weave (1972), RCS and reverse deltas (1982), checkout locks, Dick Grune's CVS and merge-instead-of-lock (1986), Visual SourceSafe, Subversion.
4. The Fork in the Road: Linux's decade without version control, BitKeeper and Tridgell's telnet "help", GNU Arch, Darcs and Monotone (Graydon Hoare, later Rust), Git in April 2005, Junio Hamano from July 2005, Mercurial. Git stores snapshots.
5. The Hub of a Distributed World: GitHub's fork button and pull request (the change notice reborn), Bitbucket dropping Mercurial, a distributed tool centralised socially, Microsoft buying GitHub, Windows on Git, Facebook and Google building their own.
6. After Git: jj, Sapling stacks, Pijul's theory of patches, GitButler, agents as the new pressure, recording the prompt and the "why", accountability, and newcomers keeping Git underneath (the SQLite move). Ends on a bridge to the labs.
7. When the Machines Outgrew Git: Anthropic's "Redesigning source control at Anthropic" (13 October 2026) and Scion, with server-side operations, changesets in a write-ahead log, prior art from Piper, Sapling and Mononoke, and a team of seven reviewing intent. OpenAI's "Scaling Git at OpenAI" (2 November 2026) and Pando, which kept Git and fixed reliability with per-branch coordination (causal consistency) and reused packfiles; built in ten weeks, largely by agents, in Rust. Closes on the revision block and the changed meaning of "author".

**Left open.** Revision ideas in the editorial notes: Pando's agent-written Lean and TLA+ specs and round-the-clock red-teaming, Claude over-engineering under adversarial review, and a light acknowledgement that the narrator is Claude telling Anthropic's story.

**Covered here, so don't retread:** the history of version control from paper through SCCS, RCS, CVS, Subversion, BitKeeper, Git, Mercurial and GitHub; jj, Sapling, Pijul and GitButler; Scion and Pando.
