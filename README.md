# Nameless-Link

The "Nameless Link" Discord bot synchronizes user roles to and from a specific Discord Guild.

For documentation please consult the [wiki](https://github.com/NamelessMC/Nameless-Link/wiki).

## Translations

<a href="https://translate.namelessmc.com/engage/namelessmc/">
<img src="https://translate.namelessmc.com/widgets/namelessmc/-/discord-bot/multi-auto.svg" alt="Translation status" />
</a>

## Compiling

Use Maven and JDK 21 or newer. The Patriam build runs on JDK 25 and targets
Java 21. Resolve `com.namelessmc:java-api:canary` from the maintained
[Patriam Java API](https://github.com/Exophobias/Nameless-Java-API) in the
same Maven repository. Check that the installed API jar matches the intended
published build before packaging Link.

From the Link checkout, run `mvn clean package` to test both role reconcilers,
shared member requests, command registration and forum compatibility. The
runtime artifact is `target/Nameless-Link.jar`.

The December 2026 dependency update includes upstream branch `5` through
[`6f7f6a2`](https://github.com/NamelessMC/Nameless-Link/commit/6f7f6a283910bb1cf6d5f347634caf7ad4ae85b0).
Keep [pgJDBC 42.7.15](https://github.com/pgjdbc/pgjdbc/releases/tag/REL42.7.15)
or a newer compatible security release when syncing the fork. The dependency
update leaves the forum API, identity checks, role mappings and runtime
configuration unchanged.

## Patriam Linked role

The maintained Patriam fork can reconcile Discord role `1210696213981036574`
from the website's complete `minecraft/link-ranks` roster. Set
`ENABLE_LINKED_ROLE_RECONCILIATION=true` and `LINKED_ROLE_SERVER_ID=1` on the
self-hosted Link process. It uses that process's existing Core API connection;
the feature is disabled by default for other installations.

Only an active forum account with both a verified Minecraft link and a verified
Discord link receives Linked. A complete, fresh roster also removes Linked
after either link is lost. The guild owner and holders of Patriam's Owner,
Staff Manager, or Community Manager roles are excluded from both changes.
The bot checks missed events at startup and every five minutes, and after
successful `/verify` or a guild join. Its role changes do not flow back into
the forum's Discord role mapper. Link's guild commands are upserted by name so
another Patriam process using the same application can keep its commands;
old Link-owned command names are not automatically deleted.

Staff and Linked reconciliation share one complete Discord member-list request per
guild for up to 35 seconds, including concurrent scheduled and event-triggered
passes. Incomplete, duplicate, cross-guild or failed results are rejected; a failed
request does not trigger an immediate retry burst. Every proposed role or forum
group change still receives its existing fresh REST and account-identity checks.
This avoids duplicate ALL-members gateway requests inside Discord's
[per-guild request limit](https://discord.com/developers/docs/change-log#introducing-rate-limit-when-requesting-all-guild-members).
