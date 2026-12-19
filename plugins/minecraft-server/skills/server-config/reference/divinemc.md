# divinemc.yml

Every option of `divinemc.yml` at Minecraft 26.3, with its shipped default and DivineMC's own description, read from the
server's config classes. A key that is not here does not exist on 26.3.

## Keys that differ on 26.2

[rules.md](rules.md) and [defaults.md](defaults.md) use the 26.2 paths. On 26.3 and newer, write these instead:

| 26.2 | 26.3 |
| --- | --- |
| `async.parallel-world-ticking.thread-count` | `async.parallel-world-ticking.max-concurrent-worlds`, same value |
| `region-settings.thread-count` | `misc.region-settings.linear.flush-threads`; only matters with the `LINEAR` format, so leave it out on `MCA` |
| `region-settings.type`, `.compression-level`, `.linear.io-flush-delay-ms` | `misc.region-settings.type`, `.linear.compression-level`, `.linear.flush-delay-ms`. `B_LINEAR` is gone: convert those worlds with linear-converter |
| `async.chunk-sending.*` | removed, write nothing |
| `misc.lag-compensation.*` | removed, write nothing |
| `performance.optimizations.equipment-tracking` | same path, but `true` is already the default |
| `async.mob-spawning.enable` | same path, but the default is now `false` |

On 26.2 these 26.3 keys do not exist: `async.serialize-plugin-listeners`, `async.player-data-writer.enable`,
`network.extra-yggdrasil.*`, `network.raytrace-entity-culling.hide-culled-players-on-locator-bar`,
`performance.optimizations.skip-full-hopper-minecart`, `misc.region-settings.linear.max-pending-mb`,
`fixes.bug.fix-mc-65198`, `fixes.bug.fix-mc-270656`, `fixes.bug.fix-mc-299642`. `async.guru-mode.enabled` is
`async.guru-mode-enable` there.

## Threading caveats

Pass these on before recommending parallel world ticking (PWT) or regionized chunk ticking (RCT). They describe 26.3.

- Both are experimental and off by default: try them on a staging server first. Both are read at startup, so a change
  needs a restart.
- Event listeners run on several threads at once, and a plugin that keeps its state in plain collections can lose or
  corrupt it. `async.serialize-plugin-listeners: true` runs the listeners of plugins that do not declare
  `folia-supported: true` one at a time, at the cost of threads waiting for each other.
- PWT makes a tick as long as the slowest world instead of the sum of all. If one world carries the load, it gains
  nothing.
- With PWT, a plugin that touches another world waits for that world's tick. One that does it every tick for every
  player makes the worlds tick serially again.
- With both on, two region workers that need each other's world at the same moment get an `IllegalStateException`
  (`Cross-world wait that no level can resolve`) inside the plugin's call.
- RCT still waits for every region before the next tick, so one slow region slows the whole server, unlike Folia.
- RCT does not speed up block events and block entities (pistons, hoppers, furnaces): they stay on the world thread. A
  redstone-heavy server gains little.
- `regionized-chunk-ticking.executor-thread-count` must be above 1 and no more than the CPU threads, or it resets to 4.
- `async.auto-thread-allocation: true` turns both on and ignores the manual thread counts. It needs 6 or more CPU threads.

## Options

| Key | Default | Description |
| --- | --- | --- |
| `async.auto-thread-allocation` | `false` | Enables optimal thread allocation for Parallel World Ticking and Regionized Chunk Ticking. By enabling this, both Parallel World Ticking and Regionized Chunk Ticking will get enabled and thread count in config will get ignored and automatically allocated based on your system's CPU cores. |
| `async.guru-mode.async-pathfinding-affinity` | `[]` | CPU cores the async pathfinding threads are pinned to. Empty leaves them unpinned. |
| `async.guru-mode.enabled` | `false` | Allows pinning the threads of async features to CPU cores (thread affinity). Only enable this when you know exactly what you are doing. NO SUPPORT WILL BE GIVEN IF THIS IS ENABLED To enable this you need also to set system property 'divinemc.async.guru' to true. The affinity options below are added once this is enabled. |
| `async.guru-mode.parallel-entity-tracker-affinity` | `[]` | CPU cores the parallel entity tracker threads are pinned to. Empty leaves them unpinned. |
| `async.guru-mode.parallel-sensors-affinity` | `[]` | CPU cores the parallel sensor phase threads are pinned to. Empty leaves them unpinned. |
| `async.guru-mode.regionized-chunk-ticking-affinity` | `[]` | CPU cores the regionized chunk ticking threads are pinned to, e.g. [2, 3, 4, 5]. Empty leaves them unpinned. |
| `async.mob-spawning.enable` | `false` | Enables optimization that will offload much of the computational effort involved with spawning new mobs to a different thread. |
| `async.parallel-entity-tracker.enable` | `true` | Runs the entity tracker across a thread pool: the read-only visibility scan and the per-entity packet diffs run in parallel, while pairing changes and Bukkit events are applied on the tick thread between them. Each phase is joined before the tick continues, so tracking keeps vanilla ordering and works with entity-based NPC plugins (Citizens). |
| `async.parallel-entity-tracker.keepalive` | `60` | Seconds an idle worker thread is kept alive before being released. |
| `async.parallel-entity-tracker.threads` | `0` | Worker threads used by the tracker. 0 = a quarter of available cores; negative = all cores minus that many. At least 1 thread is always used. |
| `async.parallel-sensors.enable` | `false` | Runs the read-only part of brain AI (sensors: nearest-entity scans, line-of-sight raycasts) on a worker thread pool right before the entity ticking phase, instead of on the main thread during each mob's tick. Sensors are a stable top entry in profiler output on servers with many villagers/piglins, and they only read world state, which makes them safe to batch. |
| `async.parallel-sensors.max-threads` | `0` | The amount of threads to use for the parallel sensor phase. Values <= 0 mean 1/4 of available cores (at least 1). |
| `async.parallel-world-ticking.enable` | `false` | Enables Parallel World Ticking, which executes each world's tick in a separate thread while ensuring that all worlds complete their tick before the next cycle begins. Read more info about this feature at https://bxteam.org/docs/divinemc/features/parallel-world-ticking |
| `async.parallel-world-ticking.max-concurrent-worlds` | `4` | How many worlds may tick at the same time. Every world has its own tick thread; this limits how many of them run at once. A world that waits for another world during its tick keeps its slot while waiting. |
| `async.parallel-world-ticking.show-tps-of-server-instead-of-world` | `true` | Enables showing the TPS of the entire server instead of the world in the TPS bar. |
| `async.parallel-world-ticking.use-per-world-tps-bar` | `true` | Enables per-world TPS bar, which shows the TPS of the world the player is currently in. TPS bar can be turned on/off with /tpsbar command. |
| `async.pathfinding.enable` | `true` | — |
| `async.pathfinding.keepalive` | `60` | — |
| `async.pathfinding.max-threads` | `1` | — |
| `async.pathfinding.queue-size` | `0` | — |
| `async.pathfinding.reject-policy` | `CALLER_RUNS` | The policy to use when the queue is full and a new task is submitted. FLUSH_ALL: All pending tasks will be run on server thread. CALLER_RUNS: Newly submitted task will be run on server thread. |
| `async.player-data-writer.enable` | `true` | Writes player data, statistics and advancements files on a separate thread instead of the tick thread. Every player file is written with a synchronous disk write, so saving many players in one tick stalls it. Files on disk are the same; anything reading a player file waits for its pending write first. |
| `async.portal-search-prefetch.enable` | `true` | Async pre-loads the exit portal search area (chunk and POI data) when an entity enters a nether portal, so the destination search at teleport time hits warm caches instead of reading from disk. |
| `async.regionized-chunk-ticking.enable` | `false` | Enables regionized chunk ticking, similar to like Folia works. Read more info about this feature at https://bxteam.org/docs/divinemc/features/regionized-chunk-ticking |
| `async.regionized-chunk-ticking.executor-thread-count` | `4` | The amount of threads to allocate to regionized chunk ticking. |
| `async.regionized-chunk-ticking.executor-thread-priority` | `7` | Configures the thread priority of the executor |
| `async.serialize-plugin-listeners` | `false` | With parallel world ticking or regionized chunk ticking, event listeners run on several threads at once. Most plugins keep their own state in plain collections that are not safe for that. When enabled, listeners of plugins that do not declare 'folia-supported: true' run one at a time across all threads, which protects such plugins at the cost of waiting between threads whenever their listeners are called. |
| `fixes.bug.fix-mc-118740` | `false` | Fixes MC-118740: https://bugs.mojang.com/browse/MC-118740 Any right click resets attack cooldown. |
| `fixes.bug.fix-mc-183990` | `false` | Fixes MC-183990: https://bugs.mojang.com/browse/MC-183990 AI of some mobs breaks when their target dies. |
| `fixes.bug.fix-mc-200418` | `false` | Fixes MC-200418: https://bugs.mojang.com/browse/MC-200418 Baby zombie villagers stay as jockey variant. |
| `fixes.bug.fix-mc-2025` | `false` | Fixes MC-2025: https://bugs.mojang.com/browse/MC-2025 Mobs going out of fenced areas/suffocate in blocks when loading chunks. |
| `fixes.bug.fix-mc-258859` | `false` | Fixes MC-258859: https://bugs.mojang.com/browse/MC-258859 Fixes slopes visual bug in biomes like Snowy Slopes, Frozen Peaks, Jagged Peaks, and including Terralith. |
| `fixes.bug.fix-mc-270656` | `false` | Fixes MC-270656: https://bugs.mojang.com/browse/MC-270656 Teleporting, flying, swimming or climbing upward after an explosion counts toward the "Who Needs Rockets?" height. |
| `fixes.bug.fix-mc-28289` | `false` | Fixes MC-28289: https://bugs.mojang.com/browse/MC-28289 Switching items at the same time as attacking carries over the attributes and enchantments of the previously held item. |
| `fixes.bug.fix-mc-299642` | `false` | Fixes MC-299642: https://bugs.mojang.com/browse/MC-299642 Turtles with NoGravity sink when they move out of water. |
| `fixes.bug.fix-mc-65198` | `false` | Fixes MC-65198: https://bugs.mojang.com/browse/MC-65198 The crafted item statistic counts too few items when the result is dropped, split or shift-clicked out of a stonecutter or smithing table. |
| `fixes.bug.fix-mc-73719` | `false` | Fixes MC-73719: https://bugs.mojang.com/browse/MC-73719 Ender dragons with NoAI don't visually move on the client and keep their hitboxes at the old position. |
| `fixes.bug.fix-mc-94054` | `false` | Fixes MC-94054: https://bugs.mojang.com/browse/MC-94054 Cave spiders spin around when walking. |
| `fixes.gameplay.always-allow-weird-movement` | `true` | Means ignoring messages like 'moved too quickly' and 'moved wrongly' |
| `fixes.gameplay.fix-incorrect-bounce-logic` | `false` | Fixes incorrect bounce logic in SlimeBlock. |
| `fixes.gameplay.ignore-moved-too-quickly-when-lagging` | `true` | Improves general gameplay experience of the player when the server is lagging, as they won't get lagged back (message 'moved too quickly') |
| `fixes.gameplay.update-suppression-crash-fix` | `true` | — |
| `fixes.misc.disable-leaf-decay` | `false` | Disables leaf block decay. |
| `fixes.misc.force-minecraft-command` | `false` | Whether to force the use of vanilla commands over plugin commands. |
| `misc.old-features.copper-bulb-1gt` | `false` | Whether to delay the copper lamp by 1 tick when the redstone signal changes. |
| `misc.old-features.crafter-1gt` | `false` | Whether to reduce the frequency of the crafter outputting items to 1 tick. |
| `misc.region-settings.linear.compression-level` | `6` | zstd level Linear compresses chunks with (1-22). Higher is smaller and slower; files stay readable at any level. |
| `misc.region-settings.linear.flush-delay-ms` | `10000` | How long written chunks wait in memory before they are flushed to disk. Chunks written within this window are lost if the server crashes. |
| `misc.region-settings.linear.flush-threads` | `2` | Threads that write Linear regions to disk. |
| `misc.region-settings.linear.max-pending-mb` | `256` | Megabytes of written chunks that may wait for a flush before chunk saving waits for the disk. |
| `misc.region-settings.type` | `MCA` | — |
| `misc.secure-seed.enable` | `false` | This feature is based on Secure Seed mod by Earthcomputer. Terrain and biome generation remains the same, but all the ores and structures are generated with 1024-bit seed, instead of the usual 64-bit seed. This seed is almost impossible to crack, and there are no weird links between structures. |
| `misc.secure-seed.hashing-version` | `BLAKE2B` | Type of hashing algorithm to use for secure seed. Valid values: - BLAKE2B: Cryptographically secure, well-tested, and reliable (default) - BLAKE3: Faster than BLAKE2b with better security guarantees. Requires jdk.incubator.vector module |
| `misc.sentry.dsn` | `""` | The DSN for Sentry, a service that provides real-time crash reporting that helps you monitor and fix crashes in real time. Leave blank to disable. Obtain link at https://sentry.io |
| `misc.sentry.log-level` | `WARN` | Logs with a level higher than or equal to this level will be recorded. |
| `misc.sentry.only-log-thrown` | `true` | Only log Throwable exceptions to Sentry. |
| `network.extra-yggdrasil.enabled` | `false` | Lets in players that another Yggdrasil service vouches for when Mojang does not know them. Only works with online-mode: true. Mojang is always asked first, so a Microsoft account keeps its name. NOTE: these players have no Mojang chat key, so they can chat only with enforce-secure-profile: false in server.properties or with no-chat-reports enabled. |
| `network.extra-yggdrasil.protect-known-names` | `true` | Refuses a service's player whose name this server already knows under another UUID |
| `network.extra-yggdrasil.services` | `[]` | API roots of the services in authlib-injector's layout, asked in order, e.g. https://example.com/api/yggdrasil |
| `network.general.disable-disconnect-spam` | `false` | Prevents players being disconnected by 'disconnect.spam' when sending too many chat packets |
| `network.general.dont-respond-ping-before-start` | `true` | Prevents the server from responding to pings before the server is fully booted. |
| `network.general.optimize-non-flush-packet-sending` | `false` | Optimizes non-flush packet sending by using Netty's lazyExecute method to avoid expensive thread wakeup calls when scheduling packet operations. NOTE: This option is NOT compatible with ProtocolLib and may cause issues with other plugins that modify packet handling! |
| `network.general.send-spectator-change-packet` | `true` | When disabled, tab list will not show that the player have entered the spectator mode. Otherwise, it will act as normal spectator change packet. |
| `network.no-chat-reports.add-query-data` | `true` | Should server include extra query data to help clients know that your server is secure |
| `network.no-chat-reports.convert-to-game-message` | `true` | Should the server convert all player messages to system messages |
| `network.no-chat-reports.debug-log` | `false` | — |
| `network.no-chat-reports.demand-on-client` | `false` | Should the server require No Chat Reports on the client side |
| `network.no-chat-reports.disconnect-demand-on-client-message` | `You do not have No Chat Reports, and this server is configured to require it on client!` | Message to send to the client when they are disconnected for not having No Chat Reports |
| `network.no-chat-reports.enabled` | `false` | Enables or disables the No Chat Reports feature |
| `network.protocols.appleskin.appleskin-enable` | `false` | Enables AppleSkin protocol support |
| `network.protocols.appleskin.sync-tick-interval` | `20` | Sync tick interval for AppleSkin protocol |
| `network.protocols.jade.jade-enable` | `false` | Enables Jade protocol support |
| `network.protocols.strict-mode` | `false` | — |
| `network.protocols.syncmatica.quota` | `false` | Enables quota system for SyncMatica |
| `network.protocols.syncmatica.quota-limit` | `40000000` | Quota limit for SyncMatica protocol |
| `network.protocols.syncmatica.syncmatica-enable` | `false` | Enables SyncMatica protocol support |
| `network.protocols.xaeromap.xaero-map-server-id` | `random` | Server ID for Xaero's Map protocol |
| `network.protocols.xaeromap.xaeromap-enable` | `false` | Enables Xaero's Map protocol support |
| `network.raytrace-entity-culling.aabb-expansion` | `0.5` | How much the entity bounding box is expanded before raytracing. Larger values make entities visible slightly earlier around corners (smoother but less strict). |
| `network.raytrace-entity-culling.bounding-box-limit` | `20` | Entities with a bounding box larger than this on any axis are never culled. |
| `network.raytrace-entity-culling.check-interval-ms` | `50` | The interval in milliseconds between visibility passes for each player. Lower values make hidden entities appear faster when they come into view, at the cost of more raytracing work. |
| `network.raytrace-entity-culling.cull-players` | `true` | Whether player entities may be culled too. This is the main anti-ESP protection, but on PvP servers with high-ping players it can give a slight disadvantage when peeking around corners - disable it if that matters more to you. |
| `network.raytrace-entity-culling.enabled` | `false` | Enables Raytrace Entity Culling, a server-side port of tr7zw's EntityCulling mod. Entities that a player provably cannot see (fully hidden behind opaque blocks) are removed from that player's entity tracker. This reduces network bandwidth, improves client FPS and blinds entity-ESP cheats (e.g. freecam/x-ray style hacks cannot see mobs, players or items through walls anymore). Visibility is checked asynchronously via raytracing; when a hidden entity comes into view it is re-tracked within one check interval plus one tracker tick. Players with very high ping may notice entities appearing slightly late when peeking around corners. |
| `network.raytrace-entity-culling.force-visible-radius` | `4.0` | Entities within this radius of the player are always visible, no raytracing done. |
| `network.raytrace-entity-culling.hide-culled-players-on-locator-bar` | `false` | Whether a culled player also disappears from the locator bar of the player who cannot see them. Off (default) keeps vanilla behaviour: the locator bar shows every player in range, including ones hidden behind walls. On hides their direction too. |
| `network.raytrace-entity-culling.max-trace-distance` | `64` | The maximum distance in blocks at which entities are raytraced. Entities beyond this distance are always visible (never culled). NOTE: each player allocates an occlusion cache of (2*distance)^3 / 4 bytes (~512KB at 64), so keep this value reasonable. |
| `network.raytrace-entity-culling.skip-marker-armor-stands` | `true` | Whether invisible armor stands (often used as plugin markers/holograms) are always visible and never raytraced. |
| `network.raytrace-entity-culling.skipped-entity-types` | `[]` | Entity types that are never culled, e.g. ["minecraft:item_frame", "minecraft:villager"]. Glowing entities, entities with always-visible custom names, display entities and fishing bobbers are always skipped regardless of this list. |
| `network.raytrace-entity-culling.threads` | `0` | The number of threads used for visibility raytracing. All players share this pool. Set to 0 to determine automatically based on CPU core count. |
| `network.raytrace-entity-culling.visibility-timeout-ms` | `1000` | Once an entity is proven visible it stays visible for at least this many milliseconds before it can be culled again. Prevents track/untrack packet flicker for entities on the edge of visibility. |
| `performance.chunks.chunk-data-cache-limit` | `32678` | — |
| `performance.chunks.chunk-data-cache-soft-limit` | `8192` | — |
| `performance.chunks.end-biome-cache-capacity` | `1024` | The cache capacity for the end biome cache. Only used if end-biome-cache-enabled is true. |
| `performance.chunks.end-biome-cache-enabled` | `false` | Enables the end biome cache, which can accelerate The End worldgen. |
| `performance.chunks.max-view-distance` | `32` | Changes the maximum view distance for the server, allowing clients to have render distances higher than 32 |
| `performance.chunks.native-acceleration.allow-avx512` | `false` | Enables AVX512 support for natives-math optimizations Read more about AVX512: https://en.wikipedia.org/wiki/AVX-512 |
| `performance.chunks.native-acceleration.enabled` | `false` | Enables native (C2ME) acceleration of world generation math. WARNING: native floating-point math may not be bit-identical to Java's, so worlds generated with this enabled can differ block-by-block from vanilla generation and between machines with different CPU ISA levels. Seed-parity is NOT guaranteed. |
| `performance.chunks.native-acceleration.isa-target-level-override` | `-1` | Overrides the ISA target located by the native loader, which allows forcing AVX512 (x86_64: 8-10 for AVX512, 12-13 for AVX10.2). Value must be between 0-13, and -1 to disable override |
| `performance.chunks.player-near-chunk-detection-range` | `128` | In certain checks, like if a player is near a chunk(primarily used for spawning), it checks if the player is within a certain circular range of the chunk. This configuration allows configurability of the distance(in blocks) the player must be to pass the check. This value is used in the calculation 'range/16' to get the distance in chunks any player must be to allow the check to pass. By default, this range is computed to 8, meaning a player must be within an 8 chunk radius of a chunk position to pass. Keep in mind the result is rounded to the nearest whole number. |
| `performance.dab.activation-distance-mod` | `8` | Modifies an entity's tick frequency. The exact calculation to obtain the tick frequency for an entity is: freq = (distanceToPlayer^2) / (2^value), where value is this configuration setting. Large servers may want to reduce the value to 7, but this value should never be reduced below 6. If you want further away entities to tick more often, set the value to 9 |
| `performance.dab.blacked-entities` | `[villager, axolotl, hoglin, zombified_piglin, goat]` | Use this configuration option to specify that certain entities should not be impacted by DAB. |
| `performance.dab.dont-enable-if-in-water` | `false` | When this is enabled, non-aquatic entities in the water will not be affected by DAB. |
| `performance.dab.enabled` | `false` | Enables DAB feature |
| `performance.dab.maximum-activation-frequency` | `20` | How often in ticks, the furthest entity will get their pathfinders and behaviors ticked. |
| `performance.dab.start-distance` | `12` | This value determines how far away an entity has to be |
| `performance.optimizations.clump-orbs` | `false` | Clumps experience orbs together to reduce entity count |
| `performance.optimizations.command-block-parse-results-caching` | `true` | Caches the parse results of command blocks, can significantly reduce performance impact. |
| `performance.optimizations.create-snapshot-on-retrieving-block-state` | `true` | Whether to create a snapshot (copy) of BlockState data when plugins retrieve them. If false, plugins get direct BlockState access for better performance but risk data corruption from poor plugin design. |
| `performance.optimizations.disable-method-profiler` | `true` | Disables the method profiler to save some performance. Mainly used for debugging purposes. |
| `performance.optimizations.enable-suffocation-optimization` | `true` | Optimizes the suffocation check by selectively skipping the check in a way that still appears vanilla. This option should be left enabled on most servers, but is provided as a configuration option if the vanilla deviation is undesirable. |
| `performance.optimizations.equipment-tracking` | `true` | When enabled, skips repeated checks whether the equipment of an entity changed. |
| `performance.optimizations.hopper-throttle-when-full.enabled` | `false` | When enabled, hoppers will throttle if target container is full. |
| `performance.optimizations.hopper-throttle-when-full.skip-ticks` | `0` | The amount of ticks to skip when the hopper is throttled. |
| `performance.optimizations.reduce-chunk-load-and-lookup` | `true` | If enabled, optimizes chunk loading and block state lookups by reducing the number of chunk accesses required during operations such as Enderman teleportation. |
| `performance.optimizations.sheep-optimization` | `true` | Enables optimization from Carpet Fixes mod, using a prebaked list of all the possible colors and combinations for sheep. |
| `performance.optimizations.skip-full-hopper-minecart` | `false` | When enabled, a hopper minecart with every slot full no longer tries to pull items. InventoryMoveItemEvent, PrepareHopperTransferEvent and InventoryPickupItemEvent are not fired for it. |
| `performance.optimizations.sleeping-block-entity` | `false` | When enabled, block entities will enter a sleep state when they are inactive. |
| `performance.optimizations.use-compact-bit-storage` | `false` | Fixes memory waste caused by sending empty chunks as if they contain blocks. Can significantly reduce memory usage. |
| `performance.virtual-threads.async-executor` | `true` | Uses virtual threads for the MCUtil async executor. |
| `performance.virtual-threads.bukkit-scheduler` | `true` | Uses virtual threads for the Bukkit scheduler. |
| `performance.virtual-threads.chat-scheduler` | `true` | Uses virtual threads for the Chat scheduler. |
| `performance.virtual-threads.command-builder-scheduler` | `true` | Uses virtual threads for the Async Command Builder Thread Pool. |
| `performance.virtual-threads.enabled` | `true` | Enables use of virtual threads that was added in Java 21 |
| `performance.virtual-threads.server-text-filter-pool` | `true` | Uses virtual threads for the server text filter pool. |
| `performance.virtual-threads.tab-complete-scheduler` | `true` | Uses virtual threads for the Tab Complete scheduler. |
| `world-settings.default.features.spectator-dont-get-advancement` | `false` | Prevents spectators from getting advancements |
| `world-settings.default.gameplay-mechanics.projectiles.egg.knockback` | `true` | — |
| `world-settings.default.gameplay-mechanics.projectiles.firework.disable-saving` | `false` | — |
| `world-settings.default.gameplay-mechanics.projectiles.snowball.disable-saving` | `false` | — |
| `world-settings.default.gameplay-mechanics.projectiles.snowball.knockback` | `true` | — |
| `world-settings.default.gameplay-mechanics.reduce-projectile-chunk-loading.per-projectile.max` | `10` | The maximum number of chunks that can be synchronously loaded by a projectile throughout its lifetime. If a value < 0, the feature is disabled. |
| `world-settings.default.gameplay-mechanics.reduce-projectile-chunk-loading.per-projectile.remove-from-world-after-reach-limit` | `false` | Whether to remove projectiles that cross the projectileMax threshold from the world entirely |
| `world-settings.default.gameplay-mechanics.reduce-projectile-chunk-loading.per-projectile.reset-movement-after-reach-limit` | `false` | Whether to set the planar velocity of projectiles that cross the projectileMax threshold to 0, so that they stop attempting to cross chunk boundaries |
| `world-settings.default.gameplay-mechanics.reduce-projectile-chunk-loading.per-tick` | `10` | The maximum number of chunks that can be synchronously loaded by all projectiles in one world in a tick |
| `world-settings.default.unsupported-features.allow-entity-portal-with-passenger` | `true` | Fixes MC-67: https://bugs-legacy.mojang.com/browse/MC-67 Entities with passengers cannot travel through portals |
| `world-settings.default.unsupported-features.allow-tripwire-dupe` | `false` | Bring back MC-59471, MC-129055 on 1.21.2+, which fixed in 1.21.2 snapshots 24w33a and 24w36a |
