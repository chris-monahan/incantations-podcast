# Episode 6: Databases: The Idea IBM Gave Away — summary

Script: [episodes/06-databases-the-idea-ibm-gave-away.md](../episodes/06-databases-the-idea-ibm-gave-away.md)

**Angle.** Codd's relational model separated what you ask for from how the data is kept. IBM had the idea and proved it worked, and the money went to a man who read the papers. A later generation threw it away for scale and spent ten years finding out why it was there. Told live on 3 December 2026, then partly fact-checked.

**Chapters**

1. Before the tables: tape and batch runs, RAMAC's random access, Bachman's linked records and IBM's IMS tree for Apollo. "The Programmer as Navigator", and why an unplanned question meant writing a new program.
2. The paper: Ted Codd's 1970 paper. Store only tables, let a connection be the same value appearing twice, and say what you want rather than how to get it. IBM resisted; System R started in 1973 and published everything.
3. System R: SEQUEL (Chamberlin and Boyce) becomes SQL, Selinger's cost-based query planner (1979), and Ingres at Berkeley as the rival.
4. The man who read the papers: Ellison, Miner and Oates build Oracle from the System R papers and ship "version 2" in 1979, ahead of IBM's own products.
5. The eighties: Ingres has the better engineering but SQL wins; Oracle's sales force and 1990 accounting crisis; Sybase becomes SQL Server; Postgres begins.
6. Free: MySQL without transactions (a bank-transfer example) as the M in LAMP, PostgreSQL with no owner, then Oracle buying MySQL by way of Sun, and MariaDB.
7. Too big for one machine: Bigtable and Dynamo, NoSQL, MongoDB's documents as IMS's tree again, and Spanner bringing transactions back. The two sides converge.

**Addendum: pointers versus tables.** The listener wants the practical difference told carefully, with worked examples for a lay audience, probably in part 2. Pointers were disk addresses inside records; in a relational database they moved into indexes the database owns.

**Left open.** The script's "Further ideas" section holds the listener's follow-ups: databases as several episodes, the Ellison bookend, storage engines and InnoDB, SQL dialects, SQLite, and filing cabinets to tables.

**Covered here, so don't retread:** pre-relational databases, Codd, System R and SQL's origins, Oracle, Ingres, Sybase and SQL Server, MySQL, PostgreSQL, MariaDB, NoSQL, Spanner.
