# General
This page contains all variables that are currently supported by CTSNC and all its modules.

The variables are sectioned in groups either by function or by the supported plugin.

***

## Internal Variables

### Symbols
* <0> - █
* <1> - ❤
* <2> - ☀
* <3> - ✯
* <4> - ☢
* <5> - ☎
* <6> - ♫
* <7> - ♫
* <8> - «
* <9> - »
* <10> - Ω
* <11> - ☠
* <12> - ☣
* <13> - ➥
* <14> - ➦
* <15> - ➼
* <16> - ✪
* <17> - ✔
* <18> - ✖
* <19> - ☯
* <20> - ☭
* <21> - ✸
* <22> - ✈
* <23> - ●
* <24> - ♦
* <25> - ☻
* <26> - ►
* <27> - ◄
* <28> - ❄
* <29> - ☃

### Blocks
* <b0> - ┃
* <b1> - ▁
* <b2> - ▂
* <b3> - ▃
* <b4> - ▄
* <b5> - ▅
* <b6> - ▆
* <b7> - ▇
* <b8> - █

### Overall
* [ctsnc-nextline]

### Server
* [ctsnc-server-name]
* [ctsnc-server-players-online]
* [ctsnc-server-players-max]
* [ctsnc-server-time]
* [ctsnc-server-ram-free]
* [ctsnc-server-ram-max]
* [ctsnc-server-ram-used]
* [ctsnc-server-players-online-list]
* [ctsnc-server-motd]

### Player World & Position
* [ctsnc-world-name] - 
* [ctsnc-world-players-size]
* [ctsnc-world-time]
* [ctsnc-player-position-x]
* [ctsnc-player-position-y]
* [ctsnc-player-position-z]
* [ctsnc-player-position-pitch]
* [ctsnc-player-position-yaw]
* [ctsnc-player-direction]
* [ctsnc-world-biome]
* [ctsnc-world-sealevel]
* [ctsnc-player-view-direction]

### Player Variables
* [ctsnc-player-name]
* [ctsnc-player-kills] - [Stats module required]
* [ctsnc-player-deaths] - [Stats module required]
* [ctsnc-player-kdr] - [Stats module required]
* [ctsnc-player-exp]
* [ctsnc-player-level]
* [ctsnc-player-ip]
* [ctsnc-player-health]
* [ctsnc-player-maxhealth]
* [ctsnc-player-displayname]
* [ctsnc-player-foodlevel]
* [ctsnc-player-gamemode]
* [ctsnc-player-kills-mobs] - [Stats module required]
* [ctsnc-player-blocks-mined] - [Stats module required]

### BungeeCord
* [ctsnc-bungeecord-players]

### Armor Variables
* [ctsnc-player-armor-helmet]
* [ctsnc-player-armor-chestplate]
* [ctsnc-player-armor-leggings]
* [ctsnc-player-armor-boots]

### Ping
* [ctsnc-ping]

### TPS
* [ctsnc-tps]

***

## Plugin Variables
### VotingPlugin
* [votingplugin-player-points]
- [votingplugin-best-votestreak-day]
- [votingplugin-best-votestreak-week]
- [votingplugin-best-votestreak-month]
* [votingplugin-highest-total-daily]
* [votingplugin-highest-total-weekly]
* [votingplugin-highest-total-monthly]
- [votingplugin-milestone-count]
* [votingplugin-voteparty-votes]
- [votingplugin-day-totalvotes]
- [votingplugin-day-votestreak]
* [votingplugin-week-totalvotes]
* [votingplugin-week-votestreak]
- [votingplugin-month-totalvotes]
- [votingplugin-month-votestreak]

+ _**Requires the VotingPlugin plugin.**_

### GriefPrevention
* [griefprevention-player-claims]
* [griefprevention-player-claims-limit]
* [griefprevention-player-claims-remaining]
* [griefprevention-player-claims-bonus]
- [griefprevention-position-claim-id]
- [griefprevention-position-claim-owner]
- [griefprevention-position-claim-area]
- [griefprevention-position-claim-height]
- [griefprevention-position-claim-width]

+ _**Requires the GriefPrevention plugin.**_

### Autorank
* [autorank-player-time]
* [autorank-playtime-global]
* [autorank-playtime-local]

+ _**Requires the Autorank plugin.**_

### LibsDusguises
* [libsdisguises-player-isdisguised]
* [libsdisguises-player-disguise]

+ _**Requires the LibsDusguises plugin.**_

### PlayerPoints
* [playerpoints-points]

+ _**Requires the PlayerPoints plugin.**_

### PointsAPI
* [pointsapi-points]

+ _**Requires the PointsAPI plugin.**_

### Vault/Iconomy
* [vault-money]

+ _**Requires the Vault plugin.**_

### TokenManager
* [tokenmanager-tokens]

+ _**Requires the TokenManager plugin.**_

### GroupManager
* [groupmanager-group]
* [groupmanager-group-prefix]
* [groupmanager-group-suffix]
* [groupmanager-group-primary]
* [groupmanager-user-prefix]
* [groupmanager-user-suffix]

+ _**Requires the GroupManager plugin.**_

### PermissionsEx
* [permissionsex-group]
* [permissionsex-group-prefix]
* [permissionsex-group-prefix]

+ _**Requires the PermissionsEx plugin.**_

### PlayerHolderAPI
* Any variable that PlaceHolderAPI features.

+ _**Requires the PlayerHolderAPI plugin.**_

### PvPLevels
* [pvplevels-deaths]
* [pvplevels-kills]
* [pvplevels-killstreak]
* [pvplevels-level]

+ _**Requires the PvPLevels plugin.**_

### IslandWorld
* [islandworld-island-have]
* [islandworld-island-canBuild]
* [islandworld-player-points]

+ _**Requires the IslandWorld plugin.**_

### CoinsAPI
* [coinsapi-player-coins]

+ _**Requires the CoinsAPI plugin.**_

### LuckPerms
* [luckperms-group-displayname]"
* [luckperms-group-friendlyname]
- [luckperms-player-prefix]
- [luckperms-player-suffix]
* [luckperms-player-primaryGroup]

+ _**Requires the LuckPermsplugin.**_

### SimpleClans
* [simpleclans-player-joindate]
* [simpleclans-player-lastseen]
* [simpleclans-player-rank]
* [simpleclans-player-tag]
* [simpleclans-player-flags]
* [simpleclans-player-kills-neutral]
* [simpleclans-player-kills-civilian]
* [simpleclans-player-kills-rival]
* [simpleclans-player-deaths]
* [simpleclans-player-kdr]
* [simpleclans-player-inactivedays]
- [simpleclans-clan-name]
- [simpleclans-clan-colortag]
- [simpleclans-clan-capeurl]
- [simpleclans-clan-flags]
- [simpleclans-clan-founded]
- [simpleclans-clan-tag]
- [simpleclans-clan-balance]
- [simpleclans-clan-size]
- [simpleclans-clan-total-neutral]
- [simpleclans-clan-total-civilian]
- [simpleclans-clan-total-rival]
- [simpleclans-clan-total-deaths]
- [simpleclans-clan-total-kdr]

+ _**Requires the SimpleClans plugin.**_

### BungeePerms
* [bungeeperms-group-prefix]
* [bungeeperms-group-suffix]
* [bungeeperms-group-name]
- [bungeeperms-player-rank]

+ _**Requires the BungeePerms plugin.**_

### RPGLives
* [rpglives-player-lives]
* [rpglives-player-maxlives]
* [rpglives-player-regentime]

+ _**Requires the RPGLives plugin.**_

### EZBlocks
* [ezblocks-player-blocksbroken]

+ _**Requires the EZBlocks plugin.**_

### ASkyBlock [requires the ASkyBlock plugin]

### Towny [requires the Towny plugin]

### AutoSell [requires the AutoSell plugin]

### Factions [requires the Factions plugin]

### McMMO [requires the McMMO plugin]

### RPGPlayerLeveling [requires the RPGPlayerLeveling plugin]
