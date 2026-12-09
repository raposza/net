<!-- Author Claude/bentzn -->
# Changelog

Releases before 0.2.0 carried no version and no tag; their history is the commit
log.

## 0.10.3 - 2026-12-09

- "Last updated" shows the time to the second, and at the size of its label.

## 0.10.2 - 2026-12-09

- The page shows when the publication on screen was made, as "Last updated"
  with its date and time in UTC, in a card of its own at the top, above Splice.
  It is `publishedAt` of `GET /api/v1/status`, which the page already reads.

## 0.10.1

- The production page no longer shows an empty environment bar. The bar's
  `display: flex` outranked the `hidden` attribute, so where no bar is due its
  empty box and bottom border stayed at the top of the page and, being sticky,
  drew a grey line across the content as it scrolled.

## 0.10.0

- A new source, `cf-docs-splice-release-notes`: the release notes of Splice and
  Canton as the Canton Network documentation publishes them, the
  `docs-main/global-synchronizer/release-notes` directory of
  `canton-network/cf-docs`, collected by git every 900 s. Collected only;
  nothing published reads it yet.
- The git transport, given a `pathPrefix`, banks only the commits that change
  something under it, not every commit of the repository. No source used a
  prefix before this one.

## 0.9.0

- `GET /api/v1/prices` and `/prices.html`: the latest CC/USD price. VOTED is the
  `amuletPrice` of each network's open mining round, read from its DSO document;
  MARKET is the spot ticker of Kraken CC/USD, OKX CC/USDT and Bybit CC/USDT, and
  AGGREGATE CoinGecko's price over venues. Each carries bid, ask and last as the
  source gave them, the source's own time and what that time is, when it was read,
  the endpoint it was read from, and the newest attempt when that failed. The
  sources are `src/main/resources/prices.json`.
- A worker that acquires reads every price source at once every
  `FEED_PRICE_POLL_SECONDS`, default 900, and appends every reading, failed ones
  included, to `readings.jsonl` under `FEED_PRICES_DIR`, by default `prices`
  beside the journal root. Back it up with the journal.
- `GET /api/v1/status` carries `version`, the release the artifact was built as,
  and both pages show it under the site name as `Raposza Net v. <version>`.
- BREAKING, the data repository. `versions.yml` carries what the web page and
  `README.md` show, under the same names. Per network: `current` is now the last
  confirmed upgrade on the SV Operations Schedule whose date has arrived, with
  its `version` and `since`; `svs-on-current` counts the Super Validator nodes
  reporting it, `count` of `of`; `next` is the earliest upgrade still ahead, with
  `version`, `date` and `status`, and replaces `scheduled`; `reported` is the
  version the network's own info document states, which is what `current` held
  until now. `sv-version` and `chain-id-suffix` are gone. Every Super Validator
  node carries its `sequencers`, one `serial`, `url` and `role` per synchronizer
  serial, `role` being `legacy` below the network's `serial-id`, `successor`
  above it and `null` on it. `migration-id`, `serial-id` and the two counts load
  as numbers. Text a source supplied - a node's name and its urls - is written
  with every line break and control character escaped.
- The data repository's `README.md` opens with a link to the web page of its
  environment, and its networks table carries what is scheduled, how many nodes
  report it, since when, the minimum, the next upgrade and its date, and what the
  network reports. Each network's Super Validator heading states how the nodes'
  versions spread. A data commit is made when what the README shows moves - the
  source list is there and not in `versions.yml` - as before.
- `GET /api/v1/planned`: the SV Operations Schedule records from today to 28
  days ahead, cancelled ones included. `GET /api/v1/changes`: every revision
  observed in the last 14 days, newest first, each marked when the poll before
  it lay further back than 15 minutes or twice the source's poll interval,
  whichever is longer, and the spans in which a source
  was not polled at all, so a quiet stretch is never read as nothing having
  happened. A source's first observation is not a change.
- `GET /api/v1/networks` carries per network the roster counts - nodes, how
  many report the scheduled version, how many report none, how many upstream
  could not read, and each version with its count - the source of the scheduled
  and the minimum version, the title and source of the next upgrade, the source
  of what the network reports, and the event of the latest Splice release.
  Sources carry `lastPolledAt` and `lastChangedAt` beside `lastSuccessAt`.
- A Super Validator node whose version upstream could not read - its roster row
  reads "Failed to fetch version" - is an observation failure, not a version
  change. `SvVersionsNormalizer@2` claims `version_status` `UNAVAILABLE` for it,
  the node keeps the version last read, and events and nodes carry
  `versionStatus`. The index gains a column, so the first start of this build
  drops the index and rebuilds it from the evidence store.
- The web page opens with the latest Splice release and, per network, what is
  scheduled beside what the network and its nodes report. Planned events for
  the next four weeks follow, cancelled ones struck through, then the Super
  Validators, one collapsible table per network, the sources with when each was
  last polled, last succeeded and last changed, and at the bottom every change of
  the last two weeks with a network filter. Every value links to the record it
  was published from, and to the upstream document polled. Each network has a
  colour of its own, MainNet darkest. The page takes its design tokens and its
  two typefaces from a vendored copy of `raposza-design` in
  `web/vendor/raposza-design/`.
- Every page - the networks page, `/prices.html` and `/api.html` - loads
  `/_gc/count.js` with `data-goatcounter="/_gc/count"`, for visitor counting.
  The service serves neither path; a deployment serves both from the page's own
  origin, and where nothing does the request fails and nothing is sent.

## 0.8.0

- BREAKING, the data repository. `history.yml` is gone. The commit log of the
  data branch is the record of every state `versions.yml` has held, and nothing
  in it is rewritten. The first publication of this build removes the file in a
  commit of its own, whether or not a value moved.
- The data repository's `README.md` is the data, as the web page shows it: the
  latest Splice release, the networks with what each reports running beside what
  is scheduled, every Super Validator node with its scan and sequencer hosts, and
  the sources. A link at its top leads to `REAL_README.md`, which carries the
  consumer contract `README.md` carried until now. Text a source supplied is
  escaped where it is written into the README.
- A data commit is made when `versions.yml` moves, its `timestamp` aside, when
  what `README.md` shows moves - the sequencer hosts are there and not in
  `versions.yml` - or when the contract is reworded.

## 0.7.1

- The web page carries a Super Validators section, one table per network: each
  node's version, its scan host, and its sequencer host per physical
  synchronizer serial, highest serial first. A serial other than the one the
  network reports as current is marked. The sequencer is the host a participant
  connects to and the one that changes at every serial.
- `GET /api/v1/networks` carries `sequencers` on every Super Validator node,
  beside `scan` and `version`: one `serial` and `url` per physical synchronizer
  serial, highest first, read from the network's DSO document. Events carry the
  same field. Additive; null where an environment has not collected that
  document.
- The three DSO documents are read, one normalizer per network, which checks
  the document's own `isDevNet` flag against the network it reads and refuses a
  body it does not recognise whole.
- The index gains a column, so the first start of this build drops the index and
  rebuilds it from the evidence store.

## 0.7.0

- Three sources, `sync-global-dso-mainnet`, `-testnet` and `-devnet`: the `/dso`
  document each network's docs host serves, which carries every Super
  Validator's node state - the sequencer url per synchronizer serial among it.
  Polled every 300 s and banked only when `sv_node_states` changes, because the
  document also carries the open mining round, which moves on its own. Collected
  only; nothing derived from them is published yet.
- A source may name a `stableKey`: the one top-level JSON member that decides
  whether a body is new. The whole body is still what is banked. The http
  collector records itself as `HttpCollector@1.1`.
- The build refuses any repository but Maven Central, any plugin without a pinned
  version, and any version range or snapshot. The lifecycle plugins are pinned,
  `maven-compiler-plugin` is 3.16.0 and `maven-shade-plugin` 3.6.2, and
  `plexus-utils` 3.6.1 and 4.0.3 are forced into the plugins that loaded an
  affected version (GHSA-6fmv-xxpf-w3cw).
- Jackson 2.22.3, which fixes the advisories published against 2.22.0 for
  `jackson-core` and `jackson-databind`.

## 0.6.3

- `GET /api/v1/networks` carries `spliceLatest` beside the network list: the
  highest Splice release the tags endpoint carries, derived as `splice-latest` in
  the data repository is. It is not repeated per network. Additive; nothing is
  removed or renamed.
- The web page reads the latest release from that field and no longer fetches
  `/api/v1/events`.
- `/api.html` browses the api with Swagger UI over `/openapi.json`. Swagger UI is
  served from a vendored copy under `web/vendor/swagger-ui/` with its licence,
  version and a `SHA256SUMS`; nothing is loaded from a third party.

## 0.6.2

- An OpenAPI 3.1 document of the `/api/v1` surface, served at `/openapi.json`:
  the six read endpoints, the `X-Raposza-Publication` header, the 404 body, and
  the status, network, event and source records. Enumerations are closed only
  where the code fixes the values; fields whose values come from upstream are
  strings with examples. The web page footer links to it, and `test.sh` checks
  that it is served.

## 0.6.1

- The web page shows the latest Splice release at the top: the highest version
  the Splice tags endpoint carries, derived the same way as `splice-latest` in
  the data repository's `versions.yml`. A release existing is not a network
  running it, and the page says so.
- The Scheduled section is removed from the web page. The events remain in
  `/api/v1/events`.
- Every source id in the Sources table links to the exact endpoint that was
  polled, so a reader can check a published value against upstream by opening
  it. The page itself still fetches nothing but the api.

## 0.6.0

- The published source list carries the `url` of each source. It was id,
  publisher, authority and cadence, which names a source without saying what was
  fetched. The field is added to `/sources`, to the dataset's `sources.json`, and
  to the registry list the api serves before a publication exists. Nothing is
  removed or renamed.
- The README of the data repository renders that url as a link under every source
  line, so a reader checking a published value against upstream can open the
  exact endpoint that was polled rather than a host name.

## 0.5.1

- The Super Validator rosters of TestNet and DevNet were published almost empty.
  Events from different sources describing one thing are joined at publication
  on kind and upstream reference, and a node's upstream reference is its name -
  which the same operator reuses on every network it runs on. The three rosters
  therefore collapsed into one and kept the first network's, so MainNet
  published 13 nodes, DevNet published the single node whose name appears
  nowhere else, and TestNet published none. The join now keys on the network as
  well. A release reference carries no network, so the two Splice sources join
  exactly as before.
- The test that asserted the DevNet roster concatenated each source's published
  events instead of joining them, which is not the path the service takes. It
  now goes through `Events.joined` as `Events.published` does, and asserts the
  size of all three rosters.

## 0.5.0

- `current` IS NOW AN OBSERVATION. It is the version the network reports it is
  running, from the synchronizer's own deployment endpoint, and no longer the
  latest scheduled upgrade whose date had passed. On the bodies this release was
  built against the two disagree: DevNet reports 0.8.3 where the schedule's
  latest arrived entry is 0.8.1. `minimum` and `scheduled` are unchanged and
  still come from the operations schedule, which is the only source for either.
- `versions.yml` gains, per network: `sv-version`, the Super Validator
  application version beside the synchronizer's; `serial-id`, which upstream
  increments once per logical synchronizer upgrade and which now carries what
  the migration id used to - release names, DNS entries, database names, chain
  ids and port numbers; `migration-id`, which upstream states is frozen and
  configured once; `chain-id-suffix`; `successor` and `legacy`, the versions
  being upgraded to and from, null while no upgrade is in flight since upstream
  supports the two coexisting rather than cutting over; and `super-validators`,
  every node with the version it reports and the url it answers on.
- AN ORGANIZATION IS CONNECTED TO A NODE, NOT TO A NETWORK. A roster carrying
  more than one version is normal during an upgrade, and the per-network figure
  cannot tell a consumer whether its own node has moved. That is why the roster
  is published per node rather than reduced to one number.
- Six new sources, two per network: the deployment endpoint and the Super
  Validator roster of MainNet, TestNet and DevNet. Authority OFFICIAL, publisher
  the Global Synchronizer Foundation, polled every 300 s. Each is pinned to one
  network and a body that names another is refused rather than banked under the
  wrong name.
- The roster is comma-separated text served as `text/plain`, so the media type
  says nothing and the shape is the only check: the header must be the one the
  parser was written against and every row must hold three fields. An HTML error
  page and a truncated response both arrive as `text/plain`.
- New event fields, which are new columns: `sv_version`, `migration_id`,
  `serial_id`, `chain_id_suffix`, `successor_version`, `legacy_version` and
  `scan_url`. An
  index built with the previous schema is dropped and rebuilt from the evidence
  store and the journal, as it is for any schema change.
- The network record served by the api gains `deployment` and `superValidators`
  beside the `splice` and `next` blocks it already carried.
- Every statement in the data `README.md` about what a deployment field means is
  taken from the Splice release notes, and nothing there is inferred from a
  field name. The first cut of this release left `serial_id` out and described
  `migration-id` as the number a deployment is pinned to and can be wrong about;
  upstream states the reverse of both, and the banked bodies agree with
  upstream.

## 0.4.0

- BREAKING, the data repository. `state.json` and `versions.txt` are gone. What
  the repository carries is `versions.yml`, the current state as the values a
  consumer acts on, and `history.yml`, every state that file has held. A consumer
  that wants the whole event catalogue reads the api; the repository is the small
  answer and the long record, and nothing in between.
- `versions.yml` states, per network, `current` - the version that is scheduled
  to be running - `minimum`, the minimum version in force, and `scheduled`, the
  next upgrade ahead as a date and a version or `null`. Beside them
  `splice-latest`, the highest version the Splice tags endpoint carries, and
  `timestamp`, which is when the Raposza service emitted the file and nothing
  else.
- EVERY VERSION IS A QUOTED STRING. Unquoted, `0.7` is a number to every yaml
  parser there is, and the minimum version is stated to a minor in some cases.
  `timestamp` and the scheduled `date` are left unquoted so they load as a
  timestamp and a date.
- `history.yml` is a list under one `history:` key, newest first, each entry a
  full snapshot of `versions.yml` including its timestamp. An entry is added only
  when a value changes, so consecutive entries are never equal and the first one
  always states what `versions.yml` states now. A file that does not open with
  the expected line is refused rather than rewritten: an unreadable history can
  be repaired by hand, an overwritten one cannot.
- The data branch is ordinary git again. Nothing is amended and nothing is
  force-pushed, so the commit log and the files agree about what the feed has
  said.
- Nothing is written to the repository at all unless the publication was derived
  from banked observations. An environment that has observed nothing leaves the
  files as they were, which is why no value there is ever a placeholder.
- The change unit is `versions.yml` without its `timestamp` line. The reduced
  file carries no source health and no per-record stamps, so a poll that banks
  nothing changes nothing, and the comparison no longer has to hunt repeated
  publication stamps through a whole document.
- The data branch holds exactly the three files above and no others. A file
  belonging to an earlier shape of the publication would otherwise survive its
  own removal for ever: the working clone carries it, nothing rewrites it, and
  every commit keeps it. Names beginning with a dot are left alone.
- The data `README.md` gains a Fields section: what every field in
  `versions.yml` means, in words, including that `timestamp` is the Raposza
  timestamp - when the service emitted the file, not when anything changed.

## 0.3.0

- The published dataset is no longer written by hand. The dataset, the api and
  the page carry the events the index derives from banked bodies of the SV
  Operations Schedule, with provenance on each, and the per-network summary is
  derived from those events and from nothing else.
- `metadata.content` no longer reads `PLACEHOLDER`. It reads `OBSERVED` when the
  index was read and carried events, `EMPTY` when it was read and carried none,
  and `UNAVAILABLE` when it could not be read. An environment that has banked
  nothing and one whose index is broken both serve empty tables, and a consumer
  has to be able to tell them apart.
- BREAKING, the network record. `splice.currentVersion` and the whole
  `synchronizer` block are gone. No source this feed reads reports what a
  network is running, or anything at all about its synchronizer, so both were
  invented values under names that read as facts. What replaces them is named
  for what it is: `splice.scheduledVersion` with `scheduledPrecision`,
  `scheduledFrom` and `scheduledEventId`, the same four for `splice.minimum`,
  and a `next` block carrying the earliest upgrade still ahead. EVERY VERSION
  PUBLISHED IS SCHEDULED, NOT RUNNING, and a date that has arrived is not
  evidence that anything happened.
- The three networks are always published, with null values where the schedule
  says nothing about one, so the dataset directory no longer gains and loses
  files as the calendar moves.
- BREAKING, the event record. `type` became `kind`; `slot` is gone, identity for
  this source being the upstream record id; `subject` became `version`, carrying
  `value`, `precision` and `change`; `authority` and `confidence` are gone,
  being properties of a claim rather than of an event; and `lastObservedAt` is
  now `lastBankedAt`, under that name because that is what it is. Added:
  `withdrawn`, `title`, `description`, `upstream` and `effective.to`.
- Two Splice sources are read into records, and one release is published from
  both. `splice-tags` carries identity and the whole history: every tag becomes a
  `SOFTWARE_RELEASE` event keyed by the tag name, with `commit_sha`, the version
  where the name is one and `REQUIRES_REVIEW` where it is not. The Atom feed
  `splice-release-notes` carries what tags cannot - a time, published as
  `commit_time`, and the notes as the description. It holds a rolling window of
  the newest entries, so it completes nothing and an entry leaving it withdraws
  nothing.
- `commit_time` IS THE TAGGED COMMIT'S TIME, NOT WHEN THE RELEASE BECAME
  AVAILABLE. Measured on 0.8.2: the feed stamps 16:29:55Z and the tag appeared on
  the tags endpoint 46 minutes later, when the release build finished. When a
  consumer could first have obtained a release is `firstObservedAt`.
- Events derived from different sources describing one thing are joined at
  publication, on kind and upstream reference: one published event, one
  provenance record per source. The primary is the source declared first, its
  values stand, and the other fills in only what it left null.
- New event fields `commit_sha` and `commit_time`, which are new columns. An
  index built with the previous schema is dropped and rebuilt from the evidence
  store and the journal, as it is for any schema change.
- `versions.txt`, a third file in the data repository: four lines a person can
  read, carrying nothing `feed.json` does not.
- The heartbeat carries `uptimeHours`, the publisher's own uptime, so a branch
  that is quiet can be told from a writer that restarted.
- Each published source carries `pollSeconds`, which is what lets the data
  `README.md` state how often a source is polled instead of asserting it.
- The data `README.md` is rewritten: a first paragraph on wiring BaseNet to the
  feed with a cron job, and a provenance section naming every source, its
  cadence, how a poll is banked and how records are made. The `What the versions
  mean` section is gone; the scheduled-not-running statement it carried is part
  of provenance now, and the stability paragraph no longer claims that nothing
  at all is promised before 1.0.0.
- The web page carries upcoming events only, and says what a publication is made
  of. Everything else, including what has passed and what was withdrawn
  upstream, is in `/api/v1/events`.

## 0.2.1

- The git publication channel committed on every publication instead of only on
  a change. The publication id and the creation stamp are repeated on every
  network and every event, and the comparison blanked them in the metadata block
  alone, so every document differed from the last. Measured on a live
  environment as one commit a minute. Both values are now blanked wherever they
  appear, matched by value rather than by field name, so a timestamp that later
  carries a real moment counts as a change with no list of field names to keep
  current.

## 0.2.0

- The git publication channel, the third delivery channel beside the api and the
  web page. Each publication is mirrored into a data repository holding two
  files: the whole dataset as one json document, and a README carrying the
  consumer contract. A commit is made only when the dataset MOVED, which is
  decided over a form of the document with the publication id and the creation
  stamp blanked, because those move on every publication by design.
- A heartbeat on a branch of its own, off by default. A repository that is
  correctly silent looks exactly like one whose writer has stopped, so the
  heartbeat commits a timestamp on a fixed interval and never touches the data
  branch. An interval below 60 s disables it rather than being clamped.
- `SECURITY.md`, and this file.
- New configuration: `FEED_PUBLISH_GIT`, `FEED_GIT_REMOTE`,
  `FEED_GIT_BRANCH_DATA`, `FEED_GIT_BRANCH_HEARTBEAT`, `FEED_GIT_PUBLISH_DIR`,
  `FEED_GIT_KEY`, `FEED_GIT_KNOWN_HOSTS`, `FEED_GIT_PUSH_INTERVAL`,
  `FEED_HEARTBEAT_SECONDS`. All of them default to off or to a local path, so an
  environment that sets none publishes to nothing.

The published dataset is unchanged and is still placeholder content:
`metadata.content` reads `PLACEHOLDER` in every publication.
