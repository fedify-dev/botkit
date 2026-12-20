BotKit changelog
================

Version 0.6.0
-------------

To be released.

### @fedify/botkit

 -  Added `Session.move()` to move a bot's followers to a linked actor,
    persist its `movedTo` redirect, and show its new home on the profile.
    Moved bots reject new follows and cannot publish, reply, or share new
    messages.  Publishing, sharing, and follow acceptance are serialized
    with moves within the same instance.  `Session.republishMove()`
    resends failed migration notifications. Custom repositories must now
    implement the required `getSuccessor()` and atomic, write-once
    `setSuccessor()` methods.  [[#47], [#50], [#57]]
 -  Added an `aliases` option to `CreateBotOptions` and `BotProfile` so
    existing accounts can move their followers to a BotKit bot.  Actor URIs
    listed in the option are published as `alsoKnownAs`, and are available
    through `Bot.aliases` and `Session.bot.aliases`.  [[#47], [#48], [#55]]
 -  Added automatic re-following when an account a bot follows moves to a
    verified new account, with an `onFolloweeMove` event after submitting the
    new follow request and unfollowing the old account.  [[#47], [#49], [#56]]
 -  Added names, inline summaries, and custom URLs when publishing or updating
    messages.  Updated messages can remove these fields by setting them to
    `null`, and the new `inline` template composes paragraphless rich text for
    summaries.  [[#40], [#42]]
 -  Added the `federationOptions` option to `createBot()` and
    `createInstance()` for private-address access in tests, circuit breaking,
    OpenTelemetry providers, and HTTP Signature negotiation.  [[#41], [#43]]
 -  Changed [FEP-044f] quote authorization handling to use Fedify's
    *@fedify/interaction-controls* package.  Quote authorization stamps are
    now checked against their owner's [FEP-fe34] origin, so stamps whose IDs
    have no comparable origin, such as opaque URIs, are no longer accepted.
    [[#52], [#53]]
 -  Fixed a bug where a remote server could approve a quote with a quote
    authorization stamp other than the one named in its `Accept` activity,
    as long as the substituted stamp was on the same origin.  [[#52], [#53]]
 -  Fixed delivery of follow requests, acceptances, rejections, and unfollows
    between bots hosted on the same instance, including follow requests to
    account migration targets on that instance.  [[#49], [#56]]
 -  Upgraded Fedify to 2.4.7, which adds support for [FEP-ef61] portable
    objects and hardens HTTP Signature verification and document loading.

[FEP-044f]: https://w3id.org/fep/044f
[FEP-fe34]: https://w3id.org/fep/fe34
[FEP-ef61]: https://w3id.org/fep/ef61
[#40]: https://github.com/fedify-dev/botkit/issues/40
[#41]: https://github.com/fedify-dev/botkit/issues/41
[#42]: https://github.com/fedify-dev/botkit/pull/42
[#43]: https://github.com/fedify-dev/botkit/pull/43
[#47]: https://github.com/fedify-dev/botkit/issues/47
[#48]: https://github.com/fedify-dev/botkit/issues/48
[#49]: https://github.com/fedify-dev/botkit/issues/49
[#50]: https://github.com/fedify-dev/botkit/issues/50
[#52]: https://github.com/fedify-dev/botkit/issues/52
[#53]: https://github.com/fedify-dev/botkit/pull/53
[#55]: https://github.com/fedify-dev/botkit/pull/55
[#56]: https://github.com/fedify-dev/botkit/pull/56
[#57]: https://github.com/fedify-dev/botkit/pull/57

### @fedify/botkit-postgres

 -  Added persistent account migration state through `getSuccessor()` and
    atomic, write-once `setSuccessor()`, keeping moved bots inactive across
    restarts.  [[#47], [#50], [#57]]

### @fedify/botkit-redis

 -  Added persistent account migration state through `getSuccessor()` and
    atomic, write-once `setSuccessor()`, keeping moved bots inactive across
    restarts.  [[#47], [#50], [#57]]

### @fedify/botkit-sqlite

 -  Added persistent account migration state through `getSuccessor()` and
    atomic, write-once `setSuccessor()`, keeping moved bots inactive across
    restarts.  [[#47], [#50], [#57]]


Version 0.5.10
--------------

Released on December 20, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.3.17, which fixes a security vulnerability in
    RFC 9421 HTTP signature verification.  Fedify now requires signatures
    to cover the relevant parts of the request.
    [[Fedify GHSA-hf54-gfqq-c65c]]

[Fedify GHSA-hf54-gfqq-c65c]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-hf54-gfqq-c65c


Version 0.5.9
-------------

Released on November 18, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.3.16, which includes six security fixes:

     -  WebFinger lookups now time out after 10 seconds.  Actor handle
        resolution shares one 10-second limit across alias checks.
        [[GHSA-9pmv-w936-hj3f]]

     -  Each outgoing activity delivery attempt now times out after 30
        seconds, including redirects and HTTP signature retries.  Timed-out
        attempts follow the configured retry schedule.
        [[GHSA-fq5h-gjhp-g75x]]

     -  NodeInfo lookups now time out after 10 seconds by default and stop
        following redirects when a URL repeats.  On Node.js, NodeInfo runs
        at most two operating system DNS lookups at once.
        [[GHSA-64hq-2hgr-q4pm]]

     -  Origin checks now also apply to embedded JSON-LD objects whose
        parent has no `id`.
        [[GHSA-r388-57j3-5fgp]]

     -  `@fedify/backfill` now fetches cross-origin embedded objects by
        their IDs instead of returning the embedded copies directly.
        [[GHSA-x58x-xx7h-7rh4]]

     -  `@fedify/backfill` now ignores document loader results whose ID
        origin differs from the requested origin, including results
        reached through cross-origin redirects.
        [[GHSA-h3jv-px69-2gpj]]

[GHSA-9pmv-w936-hj3f]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-9pmv-w936-hj3f
[GHSA-fq5h-gjhp-g75x]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-fq5h-gjhp-g75x
[GHSA-64hq-2hgr-q4pm]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-64hq-2hgr-q4pm
[GHSA-r388-57j3-5fgp]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-r388-57j3-5fgp
[GHSA-x58x-xx7h-7rh4]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-x58x-xx7h-7rh4
[GHSA-h3jv-px69-2gpj]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-h3jv-px69-2gpj


Version 0.5.8
-------------

Released on October 24, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.3.15, which fixes a security vulnerability where DNS
    rebinding bypassed the SSRF protection in document loading, outbound
    activity delivery, and NodeInfo queries.  Because the hostname was
    resolved once to check that it was public and again to connect, an
    attacker could reach internal services with a hostname that answered
    with a public address for the check and a private one for the
    connection.  On Node.js and Bun, connections are now made only to the
    addresses that passed the check; Bun deployments behind an HTTP proxy
    should use Bun 1.4.3 or later, and Bun versions before 1.3.11 can no
    longer reach HTTPS servers on non-default ports.  On Deno, `fetch()`
    offers no way to choose the addresses it connects to, so Deno
    deployments must also run Deno 2.8.1 or later with `--deny-net`
    covering private IPv4 ranges, `[::1]`, and `[::]`, listen on a Unix
    domain socket, and block IPv6 private ranges at the network layer.
    [[GHSA-r48c-xx2h-fv4g]]

[GHSA-r48c-xx2h-fv4g]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-r48c-xx2h-fv4g


Version 0.5.7
-------------

Released on October 14, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.3.14, which fixes the following security
    vulnerabilities:

     -  Inboxes accepted signed activities whose IDs had a different origin
        from their actors, so such an activity could supply embedded objects
        that were trusted as authentic or reserve the idempotency entry of
        the genuine activity.  \[[GHSA-4qhx-hhwf-8685]]

     -  Key ownership checks accepted another actor's document when
        resolving an actor ID, so an attacker whose actor document was
        reached through a victim's actor ID could sign activities that passed
        authentication as the victim.  As a consequence, an actor whose ID
        redirects to a document with a different `id` can no longer have its
        keys confirmed through that redirect, and keys cached by the built-in
        key cache are fetched and verified again after upgrading.
        [[GHSA-8863-8468-7hq7]]

[GHSA-4qhx-hhwf-8685]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-4qhx-hhwf-8685
[GHSA-8863-8468-7hq7]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-8863-8468-7hq7


Version 0.5.6
-------------

Released on October 1, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.3.10, which fixes a security vulnerability where
    `Context.routeActivity()` verified a dereferenced copy of an activity but
    routed the caller's unauthenticated original, so an application with an
    inbox queue or with forwarding enabled could process an activity whose
    actor, object, and addressing were chosen by an attacker as long as its
    `id` matched that of a genuine activity.
    [[GHSA-39gj-rchc-q5m3]]

[GHSA-39gj-rchc-q5m3]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-39gj-rchc-q5m3


Version 0.5.5
-------------

Released on September 30, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.3.9, which fixes a security vulnerability that let a
    remote host exhaust server resources by serving an unbounded chain of
    JSON-LD alternate-document links, and that caused the caller's abort signal
    to be ignored once such a link was followed.
    [[GHSA-97w4-f4rq-mgqm]]

[GHSA-97w4-f4rq-mgqm]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-97w4-f4rq-mgqm


Version 0.5.4
-------------

Released on September 23, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.3.8, which fixes three security vulnerabilities:
    forged activities could be accepted as coming from any actor, remote
    ActivityPub and JSON-LD documents were parsed without a size limit, and
    outbound activity delivery could be redirected to private network
    addresses.
    [[GHSA-q9f8-5hc7-898f], [GHSA-mc44-6cfg-2v6w], [GHSA-f59r-8gcj-68f2]]

[GHSA-q9f8-5hc7-898f]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-q9f8-5hc7-898f
[GHSA-mc44-6cfg-2v6w]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-mc44-6cfg-2v6w
[GHSA-f59r-8gcj-68f2]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-f59r-8gcj-68f2


Version 0.5.3
-------------

Released on September 4, 2026.

### @fedify/botkit

 -  Fixed multi-bot instances so their instance actor is discoverable through
    WebFinger.  Servers that dereference a signature's key owner through
    WebFinger rather than by URI, such as GoToSocial, rejected every request
    the instance actor signed, so follows from those servers never completed.
    [[#45], [#46] by Les Orchard\]
 -  Reserved the instance actor's name against bot usernames as well as bot
    identifiers.  `Instance.createBot()` now throws a `TypeError` for a
    username that matches the instance actor, which would otherwise have lost
    its own WebFinger mapping.  Single-bot instances have no instance actor,
    so `createBot()` is unaffected.  [[#45], [#46] by Les Orchard\]

[#45]: https://github.com/fedify-dev/botkit/issues/45
[#46]: https://github.com/fedify-dev/botkit/pull/46


Version 0.5.2
-------------

Released on August 22, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.3.5, which addresses two security vulnerabilities:
     -  Fixed an SSRF vulnerability in authenticated document loaders where
        public document URLs could redirect signed requests to loopback,
        link-local, or private addresses.  \[[CVE-2026-77632]]
     -  Prevented remote actors from causing unbounded circuit-breaker state
        growth through failed deliveries, which could eventually exhaust
        storage or memory.  \[[CVE-2026-69132]]

[CVE-2026-77632]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-cxc3-7q96-6cpx
[CVE-2026-69132]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-fx98-wc5v-jrg5


Version 0.5.1
-------------

Released on July 19, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.3.3, which addresses CVE-2026-62857, an SSRF
    vulnerability in NodeInfo lookups that could allow a malicious remote
    server to access non-public network resources.
    [[GHSA-hqph-j65v-8cq5]]

[GHSA-hqph-j65v-8cq5]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-hqph-j65v-8cq5


Version 0.5.0
-------------

Released on July 8, 2026.

### @fedify/botkit

 -  Redesigned the bot's web pages with a new, self-contained design language.

    The profile, post, and follower pages now use BotKit's own quiet, modern
    design instead of Pico CSS.  The look is driven by the bot's accent color,
    adapts to light and dark color schemes automatically, and foregrounds the
    bot's own identity rather than BotKit's brand.  Reposts are now clearly
    distinguished from the bot's own posts.  The full system is described in
    the new *DESIGN.md* document.

    The stylesheet and web fonts are bundled with the package and served
    locally, so the pages no longer load anything from an external CDN and
    work with no build step on either Deno or Node.js.

     -  Added the `PagesOptions.theme` option, which selects the color
        scheme (`"auto"`, `"light"`, or `"dark"`; default `"auto"`).

 -  Added support for hosting multiple bots on a single instance.
    [[#16], [#24]]

    The new `createInstance()` function creates an *instance* that owns the
    shared infrastructure (the key–value store, the message queue, the
    repository, and HTTP handling), on which multiple bots can be hosted,
    each with its own actor identity and event handlers.

     -  Added `createInstance()` function.
     -  Added `Instance` interface.
     -  Added `InstanceWithVoidContextData` interface.
     -  Added `CreateInstanceOptions` interface.
     -  Added `Instance.createBot()` method, which creates a static bot from
        an identifier and a `BotProfile`, or a dynamic `BotGroup` from
        a `BotDispatcher` function that resolves bots on demand (e.g. one
        bot per region, backed by a database).
     -  Added `BotProfile` interface.
     -  Added `BotDispatcher` type.
     -  Added `BotGroup` interface.
     -  Added `CreateBotGroupOptions` interface, whose `mapUsername` option
        resolves WebFinger usernames to dynamic bot identifiers.
     -  Added `BotEventHandlers` interface, which `Bot` and `BotGroup` both
        extend.
     -  Added `DEFAULT_INSTANCE_ACTOR_IDENTIFIER` constant.  Multi-bot
        instances expose an instance actor under a reserved identifier,
        whose key signs shared-inbox related requests; it can be overridden
        through the `CreateInstanceOptions.instanceActorIdentifier` option.
     -  Added `@fedify/botkit/instance` module.

    Activities delivered to the shared inbox are routed to the bots they are
    relevant to: the followed or unfollowed bot, the owner of the liked or
    replied-to message, mentioned bots, addressed bots, and bots following
    the author.  Multi-bot instances serve a bot list at the web root and
    each bot's pages under `/@{username}`.

    The existing `createBot()` function keeps working for single-bot
    deployments and preserves their behavior, including the web pages served
    at the root.

 -  Added support for consent-respecting quote posts using [FEP-044f].
    [[#27], [#28], [#29], [#30], [#31], [#32], [#33]]

    BotKit now serializes quote policies on outgoing messages, handles
    incoming `QuoteRequest` activities, automatically accepts or rejects them
    according to each message's policy, and stores `QuoteAuthorization` stamps
    for accepted quotes.  Applications can set a default
    `CreateBotOptions.quotePolicy`, override it per message with
    `Session.publish()` or `AuthorizedMessage.update()`, and moderate pending
    requests with the new `Bot.onQuoteRequest` event handler.

    When publishing a quote, BotKit now sets the FEP-044f `quote` property,
    sends a `QuoteRequest` to the quoted message's author, applies accepted
    `QuoteAuthorization` stamps to the stored message, and strips rejected
    quote targets from the stored message before delivering an `Update`.
    BotKit also verifies `QuoteAuthorization` stamps on received third-party
    quote posts and handles deleted stamps by forwarding the `Delete` activity
    before stripping the quote from the bot's own post.

     -  Added `QuotePolicy`, `QuotePolicyOption`, `QuoteRequest`, and
        `QuoteRequestEventHandler` types.  [[#27], [#28], [#31]]
     -  Added `Bot.onQuoteRequest` event handler.  [[#27], [#28], [#31]]
     -  Added `QuoteAcceptedEventHandler` and `QuoteRejectedEventHandler`
        types.  [[#27], [#29], [#32]]
     -  Added `Bot.onQuoteAccepted` and `Bot.onQuoteRejected` event handlers.
        [[#27], [#29], [#32]]
     -  Added `QuoteRevokedEventHandler` type and `Bot.onQuoteRevoked` event
        handler.  [[#27], [#30], [#33]]
     -  Added `ReadonlyBot.quotePolicy`, `CreateBotOptions.quotePolicy`, and
        `BotProfile.quotePolicy` properties.  [[#27], [#28], [#31]]
     -  Added `SessionPublishOptions.quotePolicy` and
        `AuthorizedMessageUpdateOptions.quotePolicy` options.
        [[#27], [#28], [#31]]
     -  Added `Message.quotePolicy` and `AuthorizedMessage.quoteApprovalState`
        properties.  [[#27], [#29], [#32]]
     -  Added `Message.quoteApproved` property for inspecting whether a
        received quote post has valid FEP-044f approval.
        [[#27], [#30], [#33]]
     -  Added `AuthorizedMessage.unauthorizeQuote()` method for revoking an
        existing quote authorization stamp by the quoted message or its URI.
        [[#27], [#28], [#31]]
     -  Added `@fedify/botkit/quote` module.  [[#27], [#28], [#31]]

 -  The `Repository` interface now stores data for multiple bot actors:
    every method takes the identifier of the owning bot actor as its first
    parameter, and data belonging to different identifiers are isolated from
    each other.  This is a breaking change for custom `Repository`
    implementations.  [[#16], [#24]]

     -  Added `identifier` parameter to all `Repository` methods.
     -  Added `Repository.findFollowedBots()` method, a reverse lookup
        answering which bots follow a given actor.
     -  Added quote authorization storage methods:
        `Repository.addQuoteAuthorization()`,
        `Repository.getQuoteAuthorization()`,
        `Repository.findQuoteAuthorization()`, and
        `Repository.removeQuoteAuthorization()`.
     -  Added quote authorization reference methods:
        `Repository.addQuoteAuthorizationReference()`,
        `Repository.findQuoteAuthorizationReference()`,
        `Repository.findQuoteAuthorizationReferenceIdentifiers()`,
        `Repository.findQuoteAuthorizationReferenceAttribution()`, and
        `Repository.removeQuoteAuthorizationReference()`.
        [[#27], [#29], [#30], [#32], [#33]]
     -  Added optional `Repository.migrate()` method for adopting data
        stored by BotKit 0.4 or earlier.
     -  Added `Repository.forIdentifier()` method and `ActorScopedRepository`
        class, a view of a repository bound to a single bot actor.
     -  `KvRepository` now stores data under bot-scoped keys.  Its second
        constructor parameter is now a `KvRepositoryOptions` object with
        a single `prefix` option, replacing the removed
        `KvStoreRepositoryPrefixes` interface.
     -  `createBot()` migrates data stored by BotKit 0.4 or earlier to the
        bot-scoped layout on startup.

 -  Local object URIs now carry the identifier of the owning bot actor,
    e.g. `/ap/actor/{identifier}/note/{id}` instead of `/ap/note/{id}`.
    URIs in the old format are still recognized in incoming activities and
    are permanently redirected to their canonical URIs when dereferenced,
    so links stored by remote servers keep working after an upgrade.
    [[#16], [#24]]

 -  The `Session.bot` property is now typed as `ReadonlyBot`, a read-only
    view of the bot's identity and profile, instead of `Bot`.  This is
    a breaking change for code that reached the full `Bot` through
    a session; such code should hold on to the `Bot` returned by
    `createBot()` instead.  [[#16], [#24]]

     -  Added `ReadonlyBot` interface.

 -  Fixed the npm package's TypeScript declaration files so runtime Temporal
    polyfill code is no longer emitted into _\*.d.ts_ files.

 -  Added a Cloudflare Workers deployment guide and updated the documentation
    landing page to list Cloudflare Workers as a deployment target.

 -  Upgraded Fedify to 2.3.1, Hono to 4.12.27, and LogTape to 2.2.3.

[#16]: https://github.com/fedify-dev/botkit/issues/16
[#24]: https://github.com/fedify-dev/botkit/pull/24
[#27]: https://github.com/fedify-dev/botkit/issues/27
[#28]: https://github.com/fedify-dev/botkit/issues/28
[#29]: https://github.com/fedify-dev/botkit/issues/29
[#30]: https://github.com/fedify-dev/botkit/issues/30
[#31]: https://github.com/fedify-dev/botkit/pull/31
[#32]: https://github.com/fedify-dev/botkit/pull/32
[#33]: https://github.com/fedify-dev/botkit/pull/33

### @fedify/botkit-sqlite

 -  Added a `quote_authorizations` table for [FEP-044f] quote authorization
    stamps.  [[#27], [#28], [#31]]

 -  Added a `quote_authorization_refs` table for received [FEP-044f] quote
    authorization stamps that have been applied to local quote posts.
    [[#27], [#29], [#32]]

 -  All tables now have a `bot_id` column and composite primary keys, so
    a single database stores the data of multiple bots.  Opening a database
    created by version 0.4 or earlier rebuilds the affected tables in place,
    and `SqliteRepository.migrate()` assigns the carried-over rows to a bot
    actor identifier; `createBot()` calls it automatically on startup.
    [[#16], [#24]]

### @fedify/botkit-postgres

 -  Added a `quote_authorizations` table for [FEP-044f] quote authorization
    stamps.  [[#27], [#28], [#31]]

 -  Added a `quote_authorization_refs` table for received [FEP-044f] quote
    authorization stamps that have been applied to local quote posts.
    [[#27], [#29], [#32]]

 -  All tables now have a `bot_id` column and composite primary keys, so
    a single schema stores the data of multiple bots.  Initializing a schema
    created by version 0.4 upgrades it in place, and
    `PostgresRepository.migrate()` assigns the carried-over rows to a bot
    actor identifier; `createBot()` calls it automatically on startup.
    [[#16], [#24]]

 -  Upgraded Postgres.js to 3.4.9.

### @fedify/botkit-redis

 -  Added the new *@fedify/botkit-redis* package, which provides
    `RedisRepository`, a Redis-backed implementation of BotKit's
    `Repository` interface for bots running on Deno or Node.js.  It supports
    URL-managed and caller-managed Redis clients, configurable key prefixes,
    bot-scoped storage, quote authorization storage, reverse lookups, and
    poll votes.  [[#12], [#35]]

[#12]: https://github.com/fedify-dev/botkit/issues/12
[#35]: https://github.com/fedify-dev/botkit/pull/35


Version 0.4.13
--------------

Released on December 20, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.1.33, which fixes a security vulnerability in
    RFC 9421 HTTP signature verification.  Fedify now requires signatures
    to cover the relevant parts of the request.  \[[GHSA-hf54-gfqq-c65c]]

[GHSA-hf54-gfqq-c65c]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-hf54-gfqq-c65c


Version 0.4.12
--------------

Released on November 18, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.1.32, which includes four security fixes:

     -  WebFinger lookups now time out after 10 seconds.  Actor handle
        resolution shares one 10-second limit across alias checks.
        [[GHSA-9pmv-w936-hj3f]]

     -  Each outgoing activity delivery attempt now times out after 30
        seconds, including redirects and HTTP signature retries.  Timed-out
        attempts follow the configured retry schedule.
        [[GHSA-fq5h-gjhp-g75x]]

     -  NodeInfo lookups now time out after 10 seconds by default and stop
        following redirects when a URL repeats.  On Node.js, NodeInfo runs
        at most two operating system DNS lookups at once.
        [[GHSA-64hq-2hgr-q4pm]]

     -  Origin checks now also apply to embedded JSON-LD objects whose
        parent has no `id`.  \[[GHSA-r388-57j3-5fgp]]


Version 0.4.11
--------------

Released on October 24, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.1.31, which fixes a security vulnerability where DNS
    rebinding bypassed the SSRF protection in document loading, outbound
    activity delivery, and NodeInfo queries.  Because the hostname was
    resolved once to check that it was public and again to connect, an
    attacker could reach internal services with a hostname that answered
    with a public address for the check and a private one for the
    connection.  On Node.js and Bun, connections are now made only to the
    addresses that passed the check; Bun deployments behind an HTTP proxy
    should use Bun 1.4.3 or later, and Bun versions before 1.3.11 can no
    longer reach HTTPS servers on non-default ports.  On Deno, `fetch()`
    offers no way to choose the addresses it connects to, so Deno
    deployments must also run Deno 2.8.1 or later with `--deny-net`
    covering private IPv4 ranges, `[::1]`, and `[::]`, listen on a Unix
    domain socket, and block IPv6 private ranges at the network layer.
    [[GHSA-r48c-xx2h-fv4g]]


Version 0.4.10
--------------

Released on October 14, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.1.30, which fixes the following security
    vulnerabilities:

     -  Inboxes accepted signed activities whose IDs had a different origin
        from their actors, so such an activity could supply embedded objects
        that were trusted as authentic or reserve the idempotency entry of
        the genuine activity.  \[[GHSA-4qhx-hhwf-8685]]

     -  Key ownership checks accepted another actor's document when
        resolving an actor ID, so an attacker whose actor document was
        reached through a victim's actor ID could sign activities that passed
        authentication as the victim.  As a consequence, an actor whose ID
        redirects to a document with a different `id` can no longer have its
        keys confirmed through that redirect, and keys cached by the built-in
        key cache are fetched and verified again after upgrading.
        [[GHSA-8863-8468-7hq7]]


Version 0.4.9
-------------

Released on October 1, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.1.26, which fixes a security vulnerability where
    `Context.routeActivity()` verified a dereferenced copy of an activity but
    routed the caller's unauthenticated original, so an application with an
    inbox queue or with forwarding enabled could process an activity whose
    actor, object, and addressing were chosen by an attacker as long as its
    `id` matched that of a genuine activity.
    [[GHSA-39gj-rchc-q5m3]]


Version 0.4.8
-------------

Released on September 30, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.1.25, which fixes a security vulnerability that let a
    remote host exhaust server resources by serving an unbounded chain of
    JSON-LD alternate-document links, and that caused the caller's abort signal
    to be ignored once such a link was followed.
    [[GHSA-97w4-f4rq-mgqm]]


Version 0.4.7
-------------

Released on September 23, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.1.24, which fixes three security vulnerabilities:
    forged activities could be accepted as coming from any actor, remote
    ActivityPub and JSON-LD documents were parsed without a size limit, and
    outbound activity delivery could be redirected to private network
    addresses.
    [[GHSA-q9f8-5hc7-898f], [GHSA-mc44-6cfg-2v6w], [GHSA-f59r-8gcj-68f2]]


Version 0.4.6
-------------

Released on August 22, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.1.21, which fixes an SSRF vulnerability in
    authenticated document loaders where public document URLs could redirect
    signed requests to loopback, link-local, or private addresses.
    [[CVE-2026-77632]]


Version 0.4.5
-------------

Released on July 19, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.1.19, which fixes an SSRF vulnerability in NodeInfo
    lookups that could allow a malicious remote server to access non-public
    network resources.  [[CVE-2026-62857]]

[CVE-2026-62857]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-hqph-j65v-8cq5


Version 0.4.4
-------------

Released on July 6, 2026.

### @fedify/botkit

 -  Fixed `MemoryRepository`, `KvRepository`, and `MemoryCachedRepository` so
    removing one of multiple active follow requests for the same actor no
    longer deletes the follower too early or fires a premature unfollow event,
    and reassigning a follow request no longer leaves stale followers behind.
    [[#25], [#26]]

[#25]: https://github.com/fedify-dev/botkit/issues/25
[#26]: https://github.com/fedify-dev/botkit/pull/26

### @fedify/botkit-sqlite

 -  Fixed `SqliteRepository` so removing one of multiple active follow requests
    for the same actor no longer fails with a foreign key error, and reassigning
    a follow request no longer leaves stale followers behind.  [[#25], [#26]]

### @fedify/botkit-postgres

 -  Fixed `PostgresRepository` so removing one of multiple active follow
    requests for the same actor no longer reports a follower removal until the
    last active follow request is removed.  [[#25], [#26]]


Version 0.4.3
-------------

Released on June 4, 2026.

 -  Upgraded Fedify to 2.1.15, which fixes an SSRF protection bypass
    vulnerability.  [[CVE-2026-50131]]

[CVE-2026-50131]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-xw9q-2mv6-9fr8


Version 0.4.2
-------------

Released on May 21, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.1.14 to fix a security vulnerability in Linked Data
    Signature verification that could allow certain signed activities to be
    interpreted differently than intended.  [[CVE-2026-42462]]

[CVE-2026-42462]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-9rfg-v8g9-9367


Version 0.4.1
-------------

Released on May 12, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.1.12, which addresses a private network protection
    bypass vulnerability.  This vulnerability allowed certain IPv4-mapped IPv6
    literals (e.g., `http://[::ffff:127.0.0.1]/`) to bypass SSRF (Server-Side
    Request Forgery) protection, potentially allowing attackers to access
    internal network resources.


Version 0.4.0
-------------

Released on March 30, 2026.

### @fedify/botkit

 -  Upgraded Fedify to 2.1.2.

     -  BotKit now targets Fedify 2.0's modular package layout, using
        *@fedify/vocab*, *@fedify/vocab-runtime*, and *@fedify/denokv*
        where appropriate.
     -  `Message.language` and `SessionPublishOptions.language` now use
        `Intl.Locale` instead of `LanguageTag`.
     -  Bot software versions now use plain strings instead of `SemVer`
        objects.
     -  Removed the `parseSemVer()`, `SemVer`, `LanguageTag`, and
        `parseLanguageTag()` public exports.

 -  BotKit now acknowledges unverified remote `Delete` activities signed by
    permanently gone actors with `202 Accepted` instead of `401 Unauthorized`.

     -  This applies only when Fedify reports a `keyFetchError` and the
        remote actor's key fetch returned `410 Gone`.
     -  The unverified activity is not passed to BotKit event handlers, but
        the successful response stops repeated redelivery attempts from the
        remote server.

 -  Added FEP-5711 inverse properties to the bot actor's `outbox` and
    `followers` collections.

 -  Added a remote follow button to the web interface.
    [[#10], [#14] by Hyeonseo Kim]

     -  Added a Follow button on the bot's profile page that allows users to
        follow the bot from their own fediverse instance without manual
        searching.
     -  When clicked, the button opens a modal dialog where users can enter
        their fediverse handle (e.g., `@username@instance.com`).
     -  The feature uses WebFinger to discover the user's instance and
        automatically redirects to the appropriate follow page using the OStatus
        subscribe protocol.

 -  Added `Session.republishProfile()` to broadcast profile changes to
    followers.  [[#18]]

     -  The new method sends an ActivityPub `Update` activity for the bot
        actor to the bot's followers.
     -  This makes profile updates such as display name, bio, avatar, and
        header image propagate without waiting for the next post.

[#10]: https://github.com/fedify-dev/botkit/issues/10
[#14]: https://github.com/fedify-dev/botkit/pull/14
[#18]: https://github.com/fedify-dev/botkit/issues/18

### @fedify/botkit-postgres

 -  Added a new PostgreSQL repository package, *`@fedify/botkit-postgres`*,
    which provides `PostgresRepository`, `PostgresRepositoryOptions`, and
    `initializePostgresRepositorySchema()`.  [[#11], [#19]]

[#11]: https://github.com/fedify-dev/botkit/issues/11
[#19]: https://github.com/fedify-dev/botkit/pull/19


Version 0.3.4
-------------

Released on June 4, 2026.

 -  Upgraded Fedify to 1.9.12, which fixes an SSRF protection bypass
    vulnerability.  [[CVE-2026-50131]]


Version 0.3.3
-------------

Released on May 21, 2026.

 -  Upgraded Fedify to 1.9.11 to fix a security vulnerability in Linked Data
    Signature verification that could allow certain signed activities to be
    interpreted differently than intended.  [[CVE-2026-42462]]


Version 0.3.2
-------------

Released on May 12, 2026.

 -  Upgraded Fedify to 1.9.10, which addresses a private network protection
    bypass vulnerability.  This vulnerability allowed certain IPv4-mapped IPv6
    literals (e.g., `http://[::ffff:127.0.0.1]/`) to bypass SSRF (Server-Side
    Request Forgery) protection, potentially allowing attackers to access
    internal network resources.


Version 0.3.1
-------------

Released on December 20, 2025.

 -  Upgraded Fedify to 1.8.15, which includes a critical security
    fix [CVE-2025-68475] that addresses a ReDoS (Regular Expression Denial
    of Service) vulnerability in HTML parsing.  [[CVE-2025-68475]]

[CVE-2025-68475]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-rchf-xwx2-hm93


Version 0.3.0
-------------

Released on August 28, 2025.

 -  BotKit now supports Node.js alongside of Deno.  The minimum required
    version of Node.js is 22.0.0.

### @fedify/botkit

 -  BotKit now supports publishing polls.  [[#7], [#8]]

     -  Added `Poll` interface.
     -  Added `Vote` interface.
     -  Added an overload of the `Session.publish()` method that accepts
        `SessionPublishOptionsWithQuestion` as the second argument.
     -  Added `SessionPublishOptionsWithQuestion` interface.
     -  Added `Bot.onVote` event.
     -  Added `VoteEventHandler` type.
     -  Added `KvStoreRepositoryPrefixes.polls` option.

 -  Added `@fedify/botkit/repository` module that provides repository
    implementations for BotKit.

     -  Added `RepositoryGetMessagesOptions` interface.
     -  Added `RepositoryGetFollowersOptions` interface.
     -  Added `Uuid` type.
     -  Added `KvKey` type.
     -  Added `KvStore` type.
     -  Added `KvStoreRepositoryPrefixes` interface.
     -  Added `Announce` class.
     -  Added `Create` class.
     -  Added `MemoryCachedRepository` class.

 -  Added web frontend followers page.  [[#2], [#13] by Hyeonseo Kim]

     -  Added `/followers` route that displays a list of bot followers.
     -  Made follower count on the main page clickable, linking to `/followers`.

 -  Upgraded Fedify to 1.8.8.

[#2]: https://github.com/fedify-dev/botkit/issues/2
[#7]: https://github.com/fedify-dev/botkit/issues/7
[#8]: https://github.com/fedify-dev/botkit/pull/8
[#13]: https://github.com/fedify-dev/botkit/pull/13

### @fedify/botkit-sqlite

 -  Added `SqliteRepository` class that implements a SQLite-based repository
    for BotKit.
 -  Added `SqliteRepositoryOptions` interface.


Version 0.2.4
-------------

Released on August 26, 2025.

 -  Upgraded Fedifyh to 1.5.7 which fixes a bug where HTTP Signature
    verification failed for requests having `created` or `expires` fields
    in their `Signature` header, causing `500 Internal Server Error` responses
    in inbox handlers.


Version 0.2.3
-------------

Released on August 25, 2025.

 -  Upgraded Fedify to 1.5.6, which fixes a bug where ActivityPub Discovery
    failed to recognize XHTML self-closing `<link>` tags.  The HTML/XHTML parser
    now correctly handles whitespace before the self-closing slash (`/>`),
    improving compatibility with XHTML documents that follow the self-closing
    tag format.


Version 0.2.2
-------------

Released on August 8, 2025.

 -  Upgrade Fedify to 1.5.5, which includes a critical security
    fix [CVE-2025-54888] that addresses an authentication bypass
    vulnerability allowing actor impersonation.  [[CVE-2025-54888]]

[CVE-2025-54888]: https://github.com/fedify-dev/fedify/security/advisories/GHSA-6jcc-xgcr-q3h4


Version 0.2.1
-------------

Released on July 8, 2025.

 -  Fixed a bug where messages from `Session.getOutbox()` didn't have `update()`
    and `delete()` methods.  [[#9]]

[#9]: https://github.com/fedify-dev/botkit/issues/9


Version 0.2.0
-------------

Released on April 21, 2025.

 -  Image attachments in posts became shown in the web interface.

 -  Added custom emoji support.

     -  The return type of `Text.getTags()` method became
        `AsyncIterable<Link | Object>` (was `AsyncIterable<Link>`).
     -  Added `Bot.addCustomEmojis()` method.
     -  Added `CustomEmojiText` class.
     -  Added `customEmoji()` function.
     -  Added `CustomEmojiBase` interface.
     -  Added `CustomEmojiFromUrl` interface.
     -  Added `CustomEmojiFromFile` interface.
     -  Added `CustomEmoji` type.
     -  Added `DeferredCustomEmoji` type.
     -  The `text` tagged template literal function now accepts `Emoji` objects
        (provided by Fedify).

 -  Added emoji reaction support.

     -  Added `Emoji` type.
     -  Added `isEmoji()` predicate function.
     -  Added `emoji()` tagged template literal function.
     -  Added `Message.react()` method.
     -  Added `Reaction` interface.
     -  Added `AuthorizedReaction` interface.
     -  Added `Bot.onReact` event.
     -  Added `Bot.onUnreact` event.
     -  Added `ReactionEventHandler` type.
     -  Added `UndoneReactionEventHandler` type.

 -  Added quote support.

     -  Added `SessionPublishOptions.quoteTarget` option.
     -  Added `Message.quoteTarget` property.
     -  Added `Bot.onQuote` event.
     -  Added `QuoteEventHandler` type.

 -  Added `SessionGetOutboxOptions` interface.

 -  Activities are more precisely propagated.

     -  The `Message.reply()` method now sends the `Create` activity to
        the author of the original message as well.
     -  The `Message.share()` method now sends the `Announce` activity to
        the author of the original message as well.
     -  The `AuthorizedSharedMessage.unshare()` method now sends the `Undo`
        activity to the author of the original message as well.
     -  The `AuthorizedMessage.update()` method now sends the `Update` activity
        to the author of the original message as well if it is a reply.
     -  The `AuthorizedMessage.delete()` method now sends the `Delete` activity
        to the author of the original message as well if it is a reply.


Version 0.1.4
-------------

Released on August 26, 2025.

 -  Upgraded Fedifyh to 1.4.15 which fixes a bug where HTTP Signature
    verification failed for requests having `created` or `expires` fields
    in their `Signature` header, causing `500 Internal Server Error` responses
    in inbox handlers.


Version 0.1.3
-------------

Released on August 25, 2025.

 -  Upgraded Fedify to 1.4.14, which fixes a bug where ActivityPub Discovery
    failed to recognize XHTML self-closing `<link>` tags.  The HTML/XHTML parser
    now correctly handles whitespace before the self-closing slash (`/>`),
    improving compatibility with XHTML documents that follow the self-closing
    tag format.


Version 0.1.2
-------------

Released on August 8, 2025.

 -  Upgraded Fedify to 1.4.13, which includes a critical security
    fix [CVE-2025-54888] that addresses an authentication bypass
    vulnerability allowing actor impersonation.  [[CVE-2025-54888]]


Version 0.1.1
-------------

Released on February 10, 2025.

 -  Fixed a bug where direct and followers-only messages that reply to a bot
    had been forwarded to the bot's followers.


Version 0.1.0
-------------

Initial release.  Released on February 7, 2025.
