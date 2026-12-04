# Changelog

**English** · [Русский](CHANGELOG.ru.md)

## 5.49.2
- Diagnostics: ping is not assumed to live in /bin/ping any more - on Entware it can be a package in /opt/bin ("not found" at the first press). The binary is looked up on PATH like traceroute, and a failed lookup gets its own System check ("ping (Diagnostics)", optional) with the install command.
- Style: the same for single-line inputs - the global rule now carries 12px of horizontal padding, which only shows on inputs no class or id styles itself (the Ping / Traceroute target field was the one). The vertical padding stays zeroed by the fixed-height rule, and every input with its own padding keeps it.

## 5.49.1
- Fixed 5.49.0: the DPI check died on the page for any run with an IP in it. The new target-matching helper called ctype_digit(), which is not part of the PHP core but the separate Entware package php-mod-ctype - not installed on the router. The fatal sat in getDpi, so the run was created, executed and saved, and the page silently swallowed the error and showed nothing. The check is done with a plain regex now; no ctype calls are left anywhere.
- Diagnostics: Ping and Traceroute go as JSON POST (the pattern of Test Route: they run root commands and hold a php-fpm worker for seconds). The traceroute-presence probe became getDiagTools, a GET by the get- prefix rule. Both probes now also go through the same slot limiter as the other tests, so a few parallel clicks cannot starve the panel's workers.
- Diagnostics / DPI check: a single failed poll no longer kills the monitoring of a running check - the stage line shows the error and the polling retries in 3 s (the first poll used to fail quietly on a busy database and the page froze with the Start button while the check ran to completion unseen). Pressing "Start the check" draws the running state at once, before the first poll answers. The progress bar does not go negative while the stage is still "Starting".
- Diagnostics / DPI check: the state of a finished check is no longer held running by a pid the kernel gave to another process - the check process is recognized by "app.php" in its cmdline. And the CLI run does not exit silently when the run state is not "running": it writes the reason to the log (an empty log from a process that never started was the worst kind of clue).
- Style: textareas without a padding rule of their own (the custom domain list of the DPI check, the lists editor, the bird wizard preview) had the browser default of ~2 px, the text hugged the top-left corner. All textareas now get 8px/10px unless a more specific rule overrides it.

## 5.49.0
- Diagnostics: a new "Ping / Traceroute" card. Both tools take an IP or a domain and run straight on the router through the interface you choose - the same interfaces the rest of the panel knows, with the main route as the default. Ping reports the loss and the average; traceroute draws the hops. The packets are bound to the interface, so a policy mark is not possible here - the card says so in its tooltip. A domain resolves through the panel's resolver first, so the check goes to the same address the panel routes.
- Diagnostics / traceroute: traceroute is an Entware package, not part of busybox, so it gets its own System check ("traceroute (Diagnostics)", optional, with the opkg command). The failed check has an "Install traceroute" button, and so has the card itself when the tool is missing: pressing it runs opkg install and refreshes the check.
- Diagnostics / DPI check: bare IPs are checked now, not only domains. They are accepted both in the custom list (a CIDR is refused with a clear message) and in "My targets": a target that is a single IP takes part, networks stay out. An IP row skips the DNS part (there is no name to resolve and nothing to spoof), the HTTP/TLS requests go straight to the address without SNI, and the row is matched to targets by IP - its own target or a network that covers it. The DNS check, the 16-20 KB cut, white SNI and Telegram keep their own host lists and work as before.
- The counter of the domain source now says "entries": the lists mix domains and IPs.

## 5.48.2
- Service / BGP: the bird tunnel list no longer loses GRE tunnels that have no system-name in RCI. The fallback that derived the kernel name from the id only knew Wireguard (Wireguard0 -> nwg0); it now also handles Gre (Gre0 -> gre0), so a GRE tunnel without a system-name takes part in the bird hook like any other tunnel.
- Service / ndm hooks: the popup of the per-hook "what it refreshes" selector came out light-on-light in the dark themes - the native select popup is painted by the browser and does not inherit the page's colors, so "Everything" was white text on a white panel and the other options looked faded. Options now carry the theme's surface and text colors explicitly (`select option` in style.css, global for every select in the panel).

## 5.48.1
- Service / BGP: every session is now its own chip with a status LED, the neighbor address, its AS and the session state right in the line (Established shows a green LED, any other state an amber one). Previously all sessions rendered as identical "Session Established / Active" cells, and the only way to tell which neighbor was which was the tooltip on the "i" circle; with several sessions that meant hovering every cell one by one. The tooltip still carries the full details, and nothing else in the card changed.
- Service / ndm hooks: each event hook (firewall rebuilt, interface up) now has a selector of what it refreshes when it fires - everything, only the targets or only the lists. The routes are always applied: that is why the hook fired. The choice is stored per hook (hook_scope_<id> in the settings table), is shown and changed right in the hooks list, and the dispatcher (jobStepsFor) skips the steps the scope excludes. The BGP hook has no selector: it starts/stops bird itself and never queues a panel task.

## 5.48.0
- The top network bar now says what it is doing: a label pill under the bar names the operation in flight. A GET takes its caption from a dictionary of the panel's read actions (Loading targets…, Running DPI checks…, Checking route drift… and so on), a POST takes the caption of the button that was pressed, and a call may pass an explicit label as the third argument of apiFetch. When several requests run at once the pill shows the first one plus a counter; a request without a caption falls back to "Loading…". The button spinner, the 800 ms delay for reads and everything else about the bar are unchanged — the bar only became informative. New strings are translated in the Russian language file.

## 5.47.1
- Panel update: checking a release no longer runs out of memory on a router with a small PHP limit. The archive is unpacked to a file in 64 KB chunks and every member is written straight into the staging folder instead of keeping the whole tar in memory: gzdecode grew its output buffer by doubling and asked for 2 MB at once, so with memory_limit 8M the check died with "Allowed memory size of 8388608 bytes exhausted (tried to allocate 2097152 bytes)". The peak of the whole check is now the panel's own code, about 6 MB, and it passes even when the limit cannot be raised at runtime.
- Panel update: the request takes its memory limit from Settings (Web request memory) instead of whatever php.ini happens to say; the checksum of the download is computed with hash_file, an uploaded archive is decoded from base64 in chunks, and the language file is validated by a child php-cli, so the dictionary is never parsed inside the web request.
- Settings: new Largest unpacked update (32 MB, 1-256) caps the unpacked size of an update, so a damaged archive cannot fill the disk.
- Panel update: the messages of this path that had no Russian translation now have one - the language file check, the PHP syntax check, reading and writing a file from the archive.
- Tests: tests/update.php, 40 checks. The main one runs the whole check in a child process under a hard memory_limit of 8M with ini_set disabled and requires it to succeed byte for byte.

## 5.47.0
- Interfaces: every interface now shows whether NAT is on. This is the Keenetic checkbox "Use for internet access" (the global property): without it a tunnel is up and has an address, but traffic from the network does not go through it. The card shows the global priority, the list counts tunnels without NAT, and the panel can turn NAT on and off itself. Turning it off on the current gateway or the last global interface asks for confirmation.
- Static routes: a route can be edited, not only added and deleted. The edit writes the new route and removes the old one in two steps, so a failed removal cannot leave a duplicate. The destination, gateway, interface, comment and both flags are editable.
- Static routes: the status now says what it waits for. "Waiting for the interface" was wrong: the auto flag waits for the gateway to become available, so the label is now "Waiting for the gateway", and a named interface that is down or gone is reported as such. A live gateway is never blamed: if another route uses it, the reason is reported as "Not in the table".
- Static routes: a new "?" button explains one route on demand — where the kernel sends the address right now, which live routes cover it, whether the named interface is up and has NAT. The interface column shows the interface the router chose when the route does not name one.
- Static routes: the reject flag is shown and can be set. It is validated the way Keenetic documents it: only together with auto, only with a named interface, never for the default route. The auto checkbox is labelled honestly: it waits for the gateway, not for the interface.
- Tests: tests/round7.php, 88 checks. The fake http stream keeps every RCI read inside the sandbox.
- Packaging: the ZIP now stores a timestamp derived from each file's content instead of one fixed date for all of them. With a single fixed date git could miss a change: it treats a file as unchanged when both its size and its timestamp match the index, and editing only the version line does not change the size. That is why app.php and both READMEs sometimes did not appear in the list of changes after copying the archive.
- Packaging: this archive is a rebuild of the same 5.47.0. Every text file carries a one-line note, so each one differs in size as well as in timestamp and git lists all of them after the archive is copied over a clone. LICENSE and the screenshots are byte-identical to the previous build and are left untouched. README: a new "Copying a release over a local clone" section.
- Line endings: added .gitattributes — every text file is stored and checked out with LF regardless of core.autocrlf. This removes the GitHub Desktop warning about LF being converted to CRLF on the next checkout, and it protects install.sh: with CRLF it does not run on the router at all. The release workflow now refuses to build if a CR appears in any text file.

## 5.46.4
- License: the project is under MIT. The full text is in the new LICENSE file, both READMEs gained a License section, and NOTICE.md now separates the license of the project from the licenses of third-party material.
- Repository: .gitignore covers every generated tests/run* folder, not only tests/run/, so the working files of the test suites cannot be committed by accident.

## 5.46.3
- Ping-check: changing the profile now removes every previous host, not only the first one. Keenetic CLI takes "no host" without an argument and clears the whole list, so one command replaces up to four hosts.
- Update check: a failed download is reported as itself. The answer file is no longer read before the curl error is checked, so a PHP warning cannot hide the real reason (a timeout, a refused connection).
- DNS routes: servers in the provider's CGNAT range 100.64.0.0/10 get their route through the chosen interface. Local and private addresses stay unrouted, and the servers that got no route are now named instead of being skipped silently.
- Diagnostics: the DoH host address in the DNS test has its own variable name, so it no longer overwrites the DoH answers.
- Tests: tests/round5.php, 58 checks over the six points above, including a synthetic QUIC Initial packet with a token of every length.

## 5.46.2
- A tag without the leading v no longer passes in silence. Before, tags like 5.46.1 matched no trigger, so GitHub created no run at all: no error, no release, and nothing to look at. Such a tag now starts the workflow and stops with the exact instruction - create the tag vX.Y.Z on this commit, push it, delete the wrong one.
- Everything else is as in 5.46.1: all 57 timeouts and limits in Settings, the version badge filled by app.js, install.sh and README.ru.md in the repository, screenshots in both READMEs.

## 5.46.1
- Not published: the tag was pushed without the leading v, so GitHub started no build. Install 5.46.2 - the panel is the same.
- The GitHub release build is fixed. The workflow looked for the version number inside index.html, which carries no number of its own since 5.46.0, so every release failed at the check step with "index.html still shows another version". The check is now the other way round: the badge must stay empty in the HTML, no version number may appear anywhere in it, and app.js must fill the badge from JS_VERSION.
- The check step stops at the first failure. Before, its exit code came from the last command in the list, so a failed php -l in the middle did not stop the build: a file with a syntax error could reach the release. Verified: a damaged ext.php now fails the step.
- The panel code is the same as in 5.46.0 apart from two tooltips and the version line. This release exists so the fixed workflow can build and publish it.
- install.sh is in the repository and is checked on every release: `sh -n install.sh` runs unconditionally again, and the file ships as the second release asset next to dns-router.tar.gz. It is deliberately not inside the panel archive - the panel refuses files it does not know.
- README.ru.md: the whole instruction in Russian - what the panel does, requirements, installation through install.sh (with its variables, the upgrade from 4.x and the backup path), installation by hand, nginx, the command line, updates, releasing, all 57 timeouts and limits, languages and notes. The two READMEs link to each other.
- The Install section of README.md now describes install.sh as the usual way and app.php install as the manual one; before, it only described the latter. The nginx section says which of the two writes nginx.conf and which never touches it.
- The version now lives in four places: README.ru.md carries it too. tools/bump_version.py, tools/make_zip.py and the release workflow check all four, so the Russian page cannot drift.
- Written down: client_max_body_size 8m in nginx is the outer ceiling of an uploaded update, so raising the panel's own "Largest update archive" above 8 MB only helps if nginx is raised too.
- Two tooltips of the limits card named the DNS card "DNS для разрешения доменов" while the interface calls it "DNS для резолва доменов"; they now use the real name.
- Screenshots in both READMEs: Targets, Lists, Routing tables and Diagnostics, from `docs/screenshots/`.

## 5.46.0
- The GitHub release of this version was not built: the workflow still looked for a version number in index.html. The panel files themselves are fine - 5.46.1 is the same panel with the fixed build.
- Settings, Timeouts and limits: every timeout and every limit of the panel is now a setting - 57 values in eight groups (Downloads, DNS lookups, Lists, Tasks and router, Hooks, DPI check, Diagnostics and tables, Panel and security). Each field shows its unit, its allowed range and a tooltip saying what it changes; the code reads them through one registry instead of numbers written into it.
- The defaults are exactly what the panel did before, so the update changes no behaviour until you edit a value. A value equal to the default is not stored: the database keeps only your own changes, so a later version can improve a default you never touched while your edits survive.
- Values are checked when saved (range, whole number where it must be whole, and the two pairs that only make sense in order) and clamped again when read, so a hand-edited database cannot break the panel. The arrow next to a field, the button under a group and Reset all put the defaults back.
- Downloads: the connect and transfer budgets, the number of retries, the pause before them and their common ceiling, the threshold and the time of a stalled transfer, the largest file. This is what a slow tunnel needs: the old 15/120 s are now the defaults, not the law.
- DNS, lists and tasks: how many lookups run at once and how long an answer may take, how many servers may be listed, how many domains of a list are resolved, the lines and the text of an own list, the shrink guard (now a percentage, 0 turns it off), the router answer and command timeouts, the database lock wait, the time and memory limits, the queue and the history of tasks.
- Hooks, DPI and diagnostics: how often the ndm hooks may refresh domains and lists, the timeouts and parallelism of the DPI check, how many differences, connections and names the diagnostic tables show, how many tests may run at once.
- Panel and security: how long the sign-in is remembered, how many wrong passwords lock an address out and for how long, the pause after a wrong password, the update window, the largest update archive, the GitHub answer cache.
- The version badge in the sidebar is filled by app.js from JS_VERSION: index.html no longer carries a number of its own, so a page held by the browser cache can never show a version that is not running. The version now lives in three places, and the release workflow checks that the badge stayed dynamic.
- New check tests/limits.php (86 checks): the registry is complete and every value is really used, the bounds and the validation, the reset, the curl budgets taken from the settings, and that no translation of the new card is missing.
- New check tests/limits_ui.js: draws the card with the real renderLimits() from app.js and the real registry from app.php, in English and in Russian, without a browser - a forgotten field or a missing translation fails the check.

## 5.45.6
- Reissue of 5.45.5: that release was put together incorrectly, install this one instead. The changes are the same.
- One folder for every temporary file of the panel: task state and logs, locks, downloads and update stages. Before, downloads and update stages went to /opt/tmp while the task state and the writer's lock went to the system temp folder: a task started by a router event could write where the page does not look, and the two writers did not share the lock. Root opens /opt/tmp for the web user so both see the same folder; without it the system one is used.
- Old update stages are really cleaned up: they were created in one folder and looked for in another, so the leftovers of a failed update stayed on the drive.
- System checks: "Temporary files folder" shows which folder the panel uses and whether it can write to it.
- Downloads (lists and catalog, own lists by a link, GitHub): a failed connection is retried twice instead of failing the whole list, the connect gets 15 s instead of 10 and the transfer 120 s instead of 60, and a transfer that stalled is cut instead of hanging. IPv4 only, like the rest of the panel; proxy variables of the environment are ignored.
- A download that failed says why: the reason, the interface it went through and its state when it is down, the host and the text of curl. An interface that no longer exists on the router is reported before curl is even started. The stray "123" in the message is gone.
- app.php fetch <url> from the shell: checks the download path with the panel's own settings and prints the folder, the curl, the interface, the seconds, the bytes and the reason.

## 5.45.5
- Do not use: the release was put together incorrectly. Install 5.45.6 — it carries the same changes.

## 5.45.4
- Fix bugs.

## 5.45.3
- Fix bugs.

## 5.45.2
- Own lists: the example in the text field no longer suggests that `*.example.com` catches subdomains; the hint says it counts as example.com.
- The hint of "Downloads through the interface" lists everything that goes through it: iplist lists and catalog, own lists by a link, the GitHub update.
- DNS for domain lookups: "Send these servers through the interface" puts a route to every chosen server through a tunnel, like the route to the BGP neighbor, so the panel's lookups go through it. Local and private addresses are never routed away; the routes come back after the interface reconnects.

## 5.45.1
- Connectivity check in the interface window: the Keenetic ping-check of the interface (hosts, interval, failures in a row) with its live state. Two modes: "Only watch" (ignore-fail: the interface stays on, the panel reads the result; groundwork for the backup exit) and "Turn the interface off" (Keenetic turns it off itself). The panel keeps its own profile `dnsr-<interface>` and only shows profiles made in the Keenetic web interface.
- The connectivity check has all the modes of Keenetic: ICMP, TCP port, TLS on a TCP port, automatic (with the port for the TCP ones).
- "Connectivity checks" on the Interfaces tab: every profile with its interfaces and their state in one window.
- The "Connectivity checks" window shows a card per interface: state, method and hosts, failures in a row against the threshold, the share of passed checks, the mode and who made the profile; it refreshes every 10 s while open. Tunnels without a check are listed with a button to set one up.
- Own lists: "+ Own list" on the Lists tab takes a pasted text or a link to a file. Every line is recognized by itself: a domain, an IP or a network; comments, hosts files, adblock lines (`||example.com^`), v2fly (`domain:`, `full:`), `*.example.com` and links are understood. "Check" shows what was found and which lines were skipped and why. An own list then works like any other: one row, subnets merged, the guard against a list that lost half of its entries, domains resolved through your DNS on every update; a link is downloaded again each time.
- Every gateway field (targets, editing several targets, lists, own lists, the catalog, static routes, the bird wizard) offers the gateways already used by targets and lists, the most used first.
- A task started by the router says which events asked for it: "Router event: Wireguard0 came up, firewall rebuilt (mangle)" in the task list, and an "event: …" line at the top of its log. Events that come while the task waits in the queue are added to it. The ndm hooks now pass the interface and the table to the panel; they are rewritten by the update itself (a hook with your own text keeps it).
- Backup exit for targets and lists (an interface or a gateway). At every apply the panel checks the main exit: when Keenetic says it is not connected or its connectivity check fails, the routes go to the backup; when it works again, they come back. Only the changed routes are written. A gateway is matched to its interface by the subnet, so targets set by a gateway work too. A backup that is down as well is not used.
- The targets table shows a struck main exit → the backup while it is used, and a banner on top; the connectivity check cards say since when the backup is on and what moved where. The task log has "failover:" lines.
- Editing several targets can set or remove the backup exit; export and import keep it.
- The ndm interface hook also reports an interface going down; the panel starts a task only when that interface is the main exit of something with a backup.
- A policy is shown with its description everywhere: target details, every policy list (targets, lists, catalog, editing several targets, test route, clients, BGP, import), the clients table and connections, the table check, the DPI check. The description is no longer translated ("Custom VPN" stayed "Custom VPN" only in some places).
- The backup exit messages name the interfaces with their descriptions: "Wireguard2 (amnezia, nwg2) is not connected … on the backup exit GigabitEthernet1 (ISP, eth3)".

## 5.42.1
- Editing several targets is one window: policy, interface and gateway together, each can be kept as is.

## 5.42.0
- Several targets at once: tick targets in the table (a tick in a policy header takes all its shown targets, Shift+click takes a range, the tick in the table header takes everything shown). A bar at the bottom changes the exit (interface and gateway, each can be kept, set or emptied), moves to another policy, switches on and off or deletes. One transaction and one task for the routes; targets that would be left without an exit or already exist in the new policy are skipped and named.
- The search on Targets also finds the interface and the gateway.

## 5.41.4
- Fixed tasks started from the panel hanging forever with an empty log: the background process wrote its output into a file named after the owner of app.php, so once a hook (root) had created that file the web user could not open it, and the shell did not start the task at all. The file is now named after the user that starts the process.
- Background processes are started with `setsid`: a restart of php-fpm no longer takes them down.

## 5.41.3
- A running task can be killed at any step, also while the routes are written (with a confirmation): the process and what it runs (su, ip, curl) are killed as root.
- A task whose process never came up no longer hangs as "running" forever: the shell around it is watched from the first second, and a task without a process for a minute is closed.
- The task log starts with the pid of the process and shows the steps of applying (reading the tables, how many routes to write and to fix).

## 5.41.2
- The "Tasks" button spins while a task runs or waits in the queue; its tooltip says how many.

## 5.41.1
- The table check is easier to find: a "Tables and database" card at the top of Diagnostics, and a counter on the "Apply routes" button when applying would change something.

## 5.41.0
- Tables and database: a new "Routes" item in the status panel compares the routing tables of the router with the targets and lists in the database and shows the result (in sync / number of differences). A click opens the details per policy and table: routes missing in the router, routes pointing to another interface or gateway, routes and ip rules the database does not have. It only reads; "Apply routes" in the same window fixes everything. The check runs at start, after every task and on request.
- The check and the apply share one plan, so what the check shows is exactly what applying will do.

## 5.40.2
- Applying compares the tables with what they must hold and writes only the difference: missing routes and routes with another gateway or interface. When nothing changed, nothing is written and no root call is made, so hooks firing often cost nothing and the router does not stutter. The task log shows how many routes were added, changed, removed and left untouched.

## 5.40.1
Fixes after review of 5.40.0.
- ip rules that are already right stay untouched; a rule that the router refused to add is reported in the task and in the list window instead of a silent "routes applied".
- A target cannot be a /0 network; a default route left in a policy table is removed on the next apply.
- `enabled` in targets and imports no longer needs the PHP filter extension, which minimal Entware builds lack.

## 5.40.0
The second round of the audit.
- Routes are applied without a gap: new routes are written over the old ones, then the stale ones are removed; the tables are never emptied, so traffic of a target keeps its route the whole time. Two root calls instead of dozens.
- bird4.conf is checked with `bird -p` before saving; a config bird rejects is not written. Turning on the bird log no longer mistakes "No syntax errors" for an error.
- DPI runs are kept in the database instead of the `dpi/` folder (old runs move over by themselves).
- Downloads (lists, GitHub): at most 20 MB, http(s) only, redirects only to https; a list source cannot point to the router itself.
- Policy marks from Keenetic are taken only as plain hex before they reach `ip rule` and the bird hook.
- At most 100 policies (the lists table sits 100 above the policy's own one).
- Import of targets is one transaction: all or nothing, and much faster.
- Editing, deleting and refreshing a target that no longer exists says so; `enabled` is read as a boolean.
- A list with more than 1000 domains says that the rest were not resolved; lists are read line by line.
- At most 8 DNS servers in the DNS test, at most two tests at a time; route test curl runs one by one.
- While the panel files are being replaced other requests wait (503) instead of meeting old and new code side by side.
- Windows: Tab stays inside the window, the page under it does not scroll, focus returns after closing; the close cross is a button.
- Detail windows ignore late answers to an earlier request.

## 5.39.0
Security hardening after an audit.
- No inline click handlers in the panel any more; a Content-Security-Policy forbids foreign scripts.
- The password for `su` goes through stdin and no longer shows in the process list.
- Actions that change something are accepted only as a JSON POST (protection against cross-site requests).
- 5 wrong passwords from one address lock the sign-in for 5 minutes.
- Update from GitHub: the archive is checked against the sha256 that GitHub gives, an older or the same version is refused.
- RCI requests time out after 15 s; an empty list of policies from Keenetic no longer wipes the policies in the panel.
- Lists skip 100.64/10, 172.16/12, 198.18/15 and the documentation networks too.
- A static route wider than /8 (0.0.0.0/0 included) asks for confirmation.
- Faster tables of targets and policies; sorting by the current IP is numeric; the DNS limit message says 8.
- nginx (fresh install): `nosniff` and `X-Frame-Options` headers, the `dpi/` folder is closed. On an existing install add `dpi/.*` to the `location` that hides `config.php`.

## 5.38.1
- Multi-line tooltips (the DPI check among them) and multi-line notes in the check results are translated now.
- The release notes in the panel follow the interface language.
- English README; release descriptions are built from the changelog.

## 5.38.0
- Updates from GitHub: Settings → Panel update shows the new release and what changed, downloads the archive and installs it with the same checks and rollback; the version badge lights up when a new release is out.

## 5.37.0
- DPI check: delete saved runs one by one or all at once.

## 5.36
- White SNI: a "best names" summary that opens to show where each name passed and where it did not; the cut test is always on together with White SNI.

## 5.35
- QUIC in the domain check: an own Initial packet in PHP, verdicts OK / CLOSED / TIMEOUT, checks through the tunnel (sockets module).
- The check tables fill while the run goes; one order of the tests everywhere.
- System checks: PHP modules are checked with `extension_loaded()`, the install buttons update the PHP core together with the module.

## 5.34
- Test Route: a real curl request through the interface of the route, any SNI, a pick from the white names, details per row.

## 5.31–5.33
- Editable DPI check lists, own SNI for the hostings test, White SNI as a table by AS.
- Certificates in the domain check: what the server really gives, "foreign name" told apart from "untrusted".
- DNS: the route of each query, answer codes (NXDOMAIN, NODATA, SERVFAIL).

## 5.29–5.30
- DPI check (after dpi-detector) and the Diagnostics tab.

## 5.28
- Clients: registration and policy through RCI.

## 5.24–5.27
- Task dispatcher with a queue and a pause, edits without blocking, compact Settings and Service tabs, sorting and a policy filter for clients, the BGP rule restored after the routes are applied.
