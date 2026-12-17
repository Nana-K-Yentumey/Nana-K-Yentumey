# Hi, I'm Nana Yentumey

Software engineer in Accra, Ghana, working across the stack: React front ends, Python and Java back ends, and the security and cloud work underneath them. Computer Science graduate from the University of Ghana and AWS Certified Cloud Practitioner.

I care about software that can prove it works. That means measuring before changing anything, writing down why each decision was made, and putting a CI gate on everything that matters.

## Featured work

### [SentryWatch](https://github.com/Nana-K-Yentumey/SentryWatch): network intrusion detection system
React 19 · FastAPI · Python · Scapy · Docker

- Re-engineered detection around behaviour mapped to MITRE ATT&CK, cutting false alarms by 99% (319 to 2) while catching more attacks (26 to 30 of 34).
- Outperformed Suricata 8 running 53,737 ET Open rules on the same recordings: 30 vs 24 attacks caught, 2 vs 123 false alarms.
- Built the React security console end to end (9 pages, 20 components), from authentication to live alerts and firewall control.
- 9 documented architecture decisions, held-out evaluation for every detection change, and a CI regression gate over ~840 tests.

### [engineering-standards](https://github.com/Nana-K-Yentumey/engineering-standards): agent skill for Claude
Python · GitHub Actions

- A Claude skill that makes AI coding agents follow professional standards for code, tests and git.
- Backed by tested validators (commit lint, preflight, repository audit) that catch rule breaks in AI-generated work.

### [Recommend Something](https://github.com/Nana-K-Yentumey/recommend-something.git): 
Node.js · npm · AWS SAM CLI and AWS CLI · Expo Go for SDK 58 

- An Android app with one button: tap it and get one movie, series, anime or
manga to try, with a poster, synopsis, rating and where to stream, rent or buy
it.
- The app (Expo, in `app/`) calls one AWS Lambda (in `api/`), which picks a
random title from TMDB or AniList and keeps the TMDB token off the phone.
Books, taste profiles and feedback are planned; see [PLAN.md](PLAN.md).

## Engineering work at AmaliTech

My work from national service at AmaliTech is on [@NanaYentumey](https://github.com/NanaYentumey):

- **[Tidewater Freight](https://github.com/NanaYentumey/code-quality-b-tidewater-freight):** exposed a critical pricing bug hidden by an AI-generated test suite, then raised mutation coverage from 17% to 100%.
- **[Dua Timber Exporters](https://github.com/NanaYentumey/Rescue-a-Failing-Batch-Job-Dua-Timber-Exporters):** eliminated 9 concurrency and resource defects in a multi-threaded batch job, taking it from failing 200 of 200 stress runs to zero.
- **[Dovewing Car Rentals](https://github.com/NanaYentumey/Dovewing-Car-Rentals-Solution):** zero-regression migration of a legacy app to a layered architecture, verified line for line.
- **[Bright Path Tutoring](https://github.com/NanaYentumey/Design-the-Data-Foundation-Bright-Path-Tutoring-Centre):** normalized PostgreSQL data model from messy CSV exports, with a database-enforced booking rule and 130 tests.

## Tech I work with

- **Frontend:** React 19, React Router, Vite, Vitest, Recharts, React Native, HTML, CSS
- **Backend:** Python, FastAPI, Java 21, JDBC, REST APIs, PostgreSQL, SQL Server
- **Cloud and DevOps:** AWS (Lambda, API Gateway, DynamoDB, EC2, S3, IAM), Docker, nginx, GitHub Actions
- **Testing:** JUnit 5, Mockito, JaCoCo, PIT mutation testing, Vitest, pytest
- **Security:** detection engineering, MITRE ATT&CK, Scapy, Wireshark, Nmap

## Connect

[LinkedIn](https://www.linkedin.com/in/nana-k-yentumey/)
