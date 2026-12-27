# Totum — database, harness, interface

[Русская версия](README.ru.md)

**A platform where people and agents build business systems together — on your own server.**

+ **Core in Rust, front on Canvas**, programmed on the fly in a small script language.
+ **Complete documentation for agents** and tools for parallel development.
+ **Complex logic on a limited context** — and the result works at the speed of a compiled application.
+ **Consistency is kept by the core**, so a system lives in a company for years without a critical growth of technical debt.
+ **Rights are divided** between several coders who work in parallel.

Site — [totum.online](https://totum.online)

## Install

One command, Ubuntu 26.04 LTS, `ONLY FOR CLEAR SYSTEMS`:

```
sudo curl -O https://raw.githubusercontent.com/totumonline/totum-rust/main/install/totum_autoinstall.sh && sudo bash totum_autoinstall.sh
```

The script sets up everything: PostgreSQL, nginx, the certificate, the core and the first schema. It works with a domain or without one, the domain can be added later.

Languages of the interface: `EN`, `RU`, `ES`, `DE`.

Update:

```
bin/totum git-update
```

## Three parts, one system

| | |
|---|---|
| **Database** | PostgreSQL. Tables, fields and links between them are created in the browser or by an agent, without migrations. |
| **Harness** | The core: calculations, actions, transactions, rights, logs, schedules, background processes, files, mail, documents. It is the same for all solutions, you do not write it and do not support it. |
| **Interface** | Ready at once for each table: input, selects, trees, dates, files, charts, cards and kanban, desktop and phone. |

Only the logic of your business is left to write.

## Programmed on the fly

Logic is written in `totum-code` — short codes that belong to fields and tables. There is nothing to build and to deploy: a code is saved and it works.

— some `calculate the value`, like formulas in Excel;

— others follow changes and `execute actions`;

— the third are responsible for `appearance`.

```
// The value of a field: the cost of closed orders of this month and fixed costs

=: listSum(list: $costs) + #fixed_costs

	costs: selectList(table: 'orders'; field: 'cost'; where: 'date' >= #first_day; where: 'status' = #final_status)
```

The core is a compiled program: codes, selects and recalculations are executed inside of it.

## For agents

Totum has a built-in MCP server. An agent works with the same tables as a person, by its own account and with its own rights.

+ **42 tools**: read and change data, press buttons, open windows, import and export files, build tables and fields, write codes.
+ **Documentation inside**: functions, settings, a training course, patterns of building systems (in Russian now, other languages will follow). An agent finds and reads it by the same MCP, without the internet.
+ **Limited context is enough.** The logic is divided into small codes, each one at its own field. An agent reads the field that it changes, finds who else uses it by the search in codes and changes a fragment, not a file.
+ **Safe debugging.** Any action can be run with the log of calculations in a transaction that is rolled back. Letters, requests and commands are not sent: they stop the run or are replaced by mocks.
+ **History.** Each change of a code of a field or a table is recorded: who, when, what it was and what it is now.

```json
{"mcpServers": {"totum": {
  "type": "http",
  "url": "https://YOUR_DOMAIN/MCP/",
  "headers": {"Authorization": "Basic BASE64_OF_LOGIN:PASSWORD", "TTM-Creator": "true"}
}}}
```

On the server itself: `bin/totum mcp --user=LOGIN --creator=true`. The account is a user of Totum with the interface `agent`.

Where to begin — [docs/DOCS.md](docs/DOCS.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Several coders in parallel

People and agents develop one living system at the same time:

+ each coder has their own account and their own part of the system: what they may change and what they only read;
+ an open code tells at once that somebody else has changed it and shows the difference;
+ changes of settings by two people are merged, not overwritten.

## Consistency

This is what usually breaks in a system that is written quickly. Here it is the work of the core, not of the author of the code.

+ **Everything or nothing.** All actions line up in a chain: with an error or a refusal in any place the whole chain is taken back.
+ **Parallel work.** If two users change one table at the same time, the second change is recalculated on the fresh data.
+ **One way to change data.** Web, agents, imports and codes go through the same recalculation.
+ **Rights** by roles: tables, fields, rows, actions.
+ **Logs** of manual changes, of calculations and of codes.
+ **System tables are updated by the core**, your solution is not touched.

## What is inside

+ Crons and background daemons
+ Notifications by web sockets
+ Forms for your sites, whole sites and pages by codes
+ Own endpoints in `totum-code`, requests to any service
+ Mail: SMTP and IMAP
+ Documents: xlsx, docx and PDF by templates
+ Import and export: csv, xlsx
+ Files with secure access and versions
+ Login: password, two factors, LDAP, OpenID
+ Transfer of solutions between servers, with closed codes if you need it
+ Own functions in PHP, if something is missing

## Your server, your data

Totum is self-hosted. The data stay in your network, you decide what goes out of it. The program is with you and does not depend on our servers.

Without a license one user works, `admin`: enough to try and to build. For a team you need a license: [LICENSE](LICENSE).

## Technical basis

+ The core — Rust, one compiled program
+ The front — JavaScript, tables on Canvas
+ The database — PostgreSQL 18
+ nginx; PHP-FPM only for your own functions

## Contacts

Site — [totum.online](https://totum.online)

Email — `totum at totum.online`
