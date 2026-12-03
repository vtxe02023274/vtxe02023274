<div align="center">

<img src="banner.svg" alt="Leng Niu: game server developer, netcode, protocols and 2D game tools" width="100%" />

<br/>

**English** · [繁體中文](#繁體中文)

</div>

### About me

- I work on the **server side of online games**: network protocols, game logic, in-game economies and the tools that keep a live server running
- I build **netcode** for real-time games: authoritative servers, client prediction, lag compensation and bandwidth tuning
- I make **2D game asset tools** for maps, sprites and bitmap fonts that run in the browser or on the command line
- I work with **MySQL / SQL Server** for game data: schema design, backups and performance

### Featured projects

<table>
<tr>
<td width="50%" valign="top">

#### [sidescroll-net](https://github.com/vtxe02023274/sidescroll-net)
Authoritative server for 2D side-scrolling multiplayer: client prediction with zero corrections, interpolation, lag compensation, delta snapshots and view culling.

`TypeScript` `WebSocket` · [**Live demo**](https://vtxe02023274.github.io/sidescroll-net/)

</td>
<td width="50%" valign="top">

#### [pktspec](https://github.com/vtxe02023274/pktspec)
Describe game packets once in YAML, including bit fields and conditional fields, then generate encoders and decoders for Java, C#, TypeScript and C++, a Wireshark dissector and a reference document. `diff` flags changes that break old clients and `fuzz` writes test corpora.

`TypeScript` `Java` `C#` `C++` `YAML`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [isotiles](https://github.com/vtxe02023274/isotiles)
Isometric and staggered map editor in the browser. Reads and writes Tiled maps and renders them pixel for pixel like Tiled.

`TypeScript` `Canvas` · [**Live demo**](https://vtxe02023274.github.io/isotiles/)

</td>
<td width="50%" valign="top">

#### [aseview](https://github.com/vtxe02023274/aseview)
View Aseprite files and export sprite sheets, GIFs per tag, scaled and per layer, in the browser or from the command line.

`TypeScript` `CLI` · [**Live demo**](https://vtxe02023274.github.io/aseview/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [fntview](https://github.com/vtxe02023274/fntview)
Check, convert and make BMFont bitmap fonts, including SDF and MSDF, or build one from a .ttf.

`TypeScript` `Canvas` · [**Live demo**](https://vtxe02023274.github.io/fntview/)

</td>
<td width="50%" valign="top">

#### [tiledcheck](https://github.com/vtxe02023274/tiledcheck)
Lint Tiled maps for missing files, out of range tiles, overlapping or unused tilesets, locally or in GitHub Actions.

`TypeScript` `CLI` `GitHub Action`

</td>
</tr>
</table>

### Open source contributions

- [colyseus/schema#245](https://github.com/colyseus/schema/pull/245) (merged): reject collections of collections with a clear error when the schema is defined
- [melonjs/melonJS#1759](https://github.com/melonjs/melonJS/pull/1759) (merged): place tile objects on isometric maps where Tiled draws them
- [pixijs/pixijs#12324](https://github.com/pixijs/pixijs/pull/12324) (merged): add a safariFontDelay option so HTMLText can skip the fixed 100ms font wait in Safari
- [melonjs/melonJS#1766](https://github.com/melonjs/melonJS/pull/1766) (merged): project isometric collision shapes with the map tile ratio instead of a fixed 2:1
- [diasurgical/DevilutionX#8808](https://github.com/diasurgical/DevilutionX/pull/8808) (merged): fix the build with UNPACKED_MPQS=ON by always including the mod identity header
- [adamhathcock/sharpcompress#1497](https://github.com/adamhathcock/sharpcompress/pull/1497) (merged): flush the final block when a DeflateStream is disposed with leaveOpen: true
- [fallahn/tmxlite#187](https://github.com/fallahn/tmxlite/pull/187) (merged): resolve tileset and template paths relative to their own file so templates in subfolders load
- [philterd/phileas-dotnet#200](https://github.com/philterd/phileas-dotnet/pull/200) (merged): stop the ZIP code filter from flagging five digits hyphen-joined to a longer identifier such as `2026-00847`
- [mini-software/MiniExcel#1052](https://github.com/mini-software/MiniExcel/pull/1052) (merged): honor ReadEmptyFieldsAsDefault for CSV files read with a header row
- [MapsterMapper/Mapster#1036](https://github.com/MapsterMapper/Mapster/pull/1036) (merged): escape control characters in char and string constants so translated expressions and generated code compile
- [RevenantX/LiteNetLib#621](https://github.com/RevenantX/LiteNetLib/pull/621) (merged): cut strings before a surrogate pair when truncating to maxLength so NetDataWriter no longer throws on emoji at the limit
- [ncalc/ncalc#645](https://github.com/ncalc/ncalc/pull/645) (merged): keep Guid values in ToExpressionString output instead of dropping them
- [quartznet/quartznet#4363](https://github.com/quartznet/quartznet/pull/4363) (merged): a calendar with no base calendar no longer equals the same calendar layered over one, making the six calendar Equals symmetric
- [NLog/NLog#6380](https://github.com/NLog/NLog/pull/6380) (merged): parse integer literals outside the Int32 range in conditions instead of throwing OverflowException
- [mini-software/MiniExcel#1059](https://github.com/mini-software/MiniExcel/pull/1059) (merged): strip enclosing quotes before unescaping CSV fields so fields made only of quotes round-trip
- [kaplayjs/kaplay#1184](https://github.com/kaplayjs/kaplay/pull/1184) (merged): make AudioPlay.time() follow playback speed, detune and seek instead of reporting a stale position
- [porsager/postgres#1286](https://github.com/porsager/postgres/pull/1286) (merged): retry a LISTEN reconnect when its first attempt fails
- [nissl-lab/npoi#1938](https://github.com/nissl-lab/npoi/pull/1938) (merged): XSSFWorkbook.ForceFormulaRecalculation keeps the value that was assigned
- [WerWolv/ImHex#2936](https://github.com/WerWolv/ImHex/pull/2936) (merged): the pattern language accepts the Instruction type in every syntax, not only default
- [quartznet/quartznet#4380](https://github.com/quartznet/quartznet/pull/4380) (merged): port the symmetric calendar Equals fix to the 3.x line, shipping in 3.22.11
- [ncalc/ncalc#646](https://github.com/ncalc/ncalc/pull/646) (merged): escape quotes, backslashes and line breaks when serializing string literals, so ToExpressionString output parses back
- [RevenantX/LiteNetLib#622](https://github.com/RevenantX/LiteNetLib/pull/622) (merged): throw instead of silently writing a wrapped length when an array has more than 65535 elements for its ushort length header
- [quartznet/quartznet#4398](https://github.com/quartznet/quartznet/pull/4398) (merged): calendars in different time zones no longer compare equal, so the five typed calendar Equals check TimeZone like BaseCalendar does
- [adamhathcock/sharpcompress#1503](https://github.com/adamhathcock/sharpcompress/pull/1503) (merged): write tar mtimes before 1970 or after 2242 in base-256 for GNU format instead of overwriting the size field, and read GNU tar's base-256 times
- [fallahn/tmxlite#188](https://github.com/fallahn/tmxlite/pull/188) (merged): zstd-compressed tile layers no longer fall through to the zlib path, so maps saved with zstd load their tiles
- [mini-software/MiniExcel#1066](https://github.com/mini-software/MiniExcel/pull/1066) (merged): column names past IV, such as IW and XFD, now resolve to their real column index instead of failing
- [xoofx/Tomlyn#143](https://github.com/xoofx/Tomlyn/pull/143) (merged): write the fractional seconds of DateTime and DateTimeOffset values, so sub-second times round-trip instead of being cut to whole seconds
- [xoofx/SharpYaml#182](https://github.com/xoofx/SharpYaml/pull/182) (merged): decimal members read with UseSchema keep their full precision instead of going through double and stopping at about 15 digits
- [scriban/scriban#695](https://github.com/scriban/scriban/pull/695) (merged): string.slice1 and the Liquid slice filter return an empty string when a negative start lands before the string, instead of throwing
- [duckdb/duckdb-node-neo#538](https://github.com/duckdb/duckdb-node-neo/pull/538) (merged): DATE infinity values print as infinity and -infinity, matching DuckDB, instead of as dates one day past the DATE range
- [fallahn/tmxlite#189](https://github.com/fallahn/tmxlite/pull/189) (merged): stop on truncated zlib data instead of growing the buffer until allocation fails, and stop reading past the end of short base64 layer data
- [genaray/Arch#324](https://github.com/genaray/Arch/pull/324) (merged): exclusive queries no longer match archetypes that also have a component whose id sits in a higher bitset word, which showed up once a project had more than 32 component types
- [mini-software/MiniExcel#1067](https://github.com/mini-software/MiniExcel/pull/1067) (merged): the data reader's GetChars returns the field length when called with a null buffer, as IDataRecord documents, instead of always returning 0
- [duckdb/duckdb-node-neo#547](https://github.com/duckdb/duckdb-node-neo/pull/547) (merged): TIMESTAMP_S and TIMESTAMP_MS infinity values print as infinity and -infinity, matching DuckDB, instead of as out-of-range timestamps
- [adamhathcock/sharpcompress#1506](https://github.com/adamhathcock/sharpcompress/pull/1506) (merged): tar entry names, link targets and the ustar prefix keep their leading and trailing spaces instead of being trimmed, so entries such as " notes.txt" and "notes.txt " no longer collapse into one file
- [perpetualKid/GetText.NET#60](https://github.com/perpetualKid/GetText.NET/pull/60) (merged): fix the built-in plural rules for Arabic, Icelandic and Tachelhit, so counts such as 103, 21 or 0 pick the right translated form
- [ncalc/ncalc#648](https://github.com/ncalc/ncalc/pull/648) (merged): ToExpressionString writes DateTime values in a form the #...# date literal parser accepts and keeps milliseconds, so expressions with dates parse back in 12-hour cultures too
- [colyseus/schema#261](https://github.com/colyseus/schema/pull/261) (merged): encode a lone surrogate (a string cut in the middle of an emoji) as U+FFFD so the length header matches and the values after it decode correctly
- [fallahn/tmxlite#190](https://github.com/fallahn/tmxlite/pull/190) (merged): read tile probability as Tiled's relative weight, so fractional weights such as 0.5 no longer become 0 and a weight of 2 no longer ranks below the default
- [fallahn/tmxlite#191](https://github.com/fallahn/tmxlite/pull/191) (merged): text objects without a color attribute default to black like Tiled, so text drawn with Tiled's default color no longer loads as white
- [mini-software/MiniExcel#1072](https://github.com/mini-software/MiniExcel/pull/1072) (merged): CSV rows with more fields than the header row, such as a trailing separator, now leave out the extra fields instead of throwing KeyNotFoundException
- [philterd/phileas-dotnet#204](https://github.com/philterd/phileas-dotnet/pull/204) (merged): the redaction format replaces `%l` with the label or an empty string and supports `%v` for the original value, instead of leaving both in the output
- [perpetualKid/GetText.NET#61](https://github.com/perpetualKid/GetText.NET/pull/61) (merged): GetParticularPluralString fills the count into the translated string like GetPluralString, and GetParticularString uses the catalog's FormatProvider, so context plurals no longer show a raw {0}
- [Hexagon/croner-rust#94](https://github.com/Hexagon/croner-rust/pull/94) (merged): cron descriptions say "every N" only when a stepped field holds the same values as */N, so ranges such as 1-6/2 are no longer described as every 2 months
- [adhocore/gronx#88](https://github.com/adhocore/gronx/pull/88) (merged): an open-ended weekday step such as 1/2 runs up to 7, so it now also matches Sunday like 1-7/2
- [perpetualKid/GetText.NET#62](https://github.com/perpetualKid/GetText.NET/pull/62) (merged): compiled plural rules evaluate && and || as short-circuiting logical operators like the interpreted rules, so 2 && 4 is true and a guarded division by zero no longer throws
- [Hexagon/croner-rust#98](https://github.com/Hexagon/croner-rust/pull/98) (merged): cron descriptions no longer call a step wider than its field "every N", so */100 minutes reads as minute 0, and every second or minute of stepped hours reads "Every minute, of every 2 hours"
- [mini-software/MiniExcel#1076](https://github.com/mini-software/MiniExcel/pull/1076) (merged): the exception for too many empty cells in a range names `OpenXmlConfiguration.MaxSynthesizedCells` and how to turn it off, and the limit is documented in the README and upgrade notes
- [perpetualKid/GetText.NET#63](https://github.com/perpetualKid/GetText.NET/pull/63) (merged): plural rules give <, >, <= and >= higher precedence than == and != like GNU gettext, so 3 != 2 < 1 evaluates to 1 instead of 0
- [Hexagon/croner-rust#99](https://github.com/Hexagon/croner-rust/pull/99) (merged): cron descriptions of a stepped year range name its years, so 2024-2030/2 reads "every 2 years from 2024 to 2030" instead of dropping the range
- [RevenantX/LiteNetLib#627](https://github.com/RevenantX/LiteNetLib/pull/627) (merged): NetPacketProcessor writes a null array of nested, INetSerializable or delegate-registered types as an empty array instead of throwing NullReferenceException
- [mini-software/MiniExcel#1080](https://github.com/mini-software/MiniExcel/pull/1080) (merged): template fill keeps merged ranges whose top-left cell has no `<c>` element, such as blank cells written by ClosedXML, instead of dropping them
- [yhirose/cpp-httplib#2702](https://github.com/yhirose/cpp-httplib/pull/2702) (merged): the Digest auth client matches challenge parameter names case-insensitively, so `Realm`, `Nonce` or `Algorithm=SHA-256` are no longer ignored, which made the client give up or fall back to MD5
- [ncalc/ncalc#656](https://github.com/ncalc/ncalc/pull/656) (merged): an escaped backslash before `u` stays a literal backslash, so `'C:\\users\\u0041'` evaluates to `C:\users\u0041` again instead of `C:\usersA`, and serialized strings with such text parse back
- [RevenantX/LiteNetLib#628](https://github.com/RevenantX/LiteNetLib/pull/628) (merged): NetSerializer throws when a nested-type array or list has more than 65535 elements instead of writing a wrapped count and every element, which shifted all following fields on the reading side
- [perpetualKid/GetText.NET#64](https://github.com/perpetualKid/GetText.NET/pull/64) (merged): plural rules with tokens left after the expression, such as `n 1` or `n != 1)`, are rejected instead of silently cut short, and a .mo file with an invalid rule leaves the catalog unchanged instead of half loaded
- [Hexagon/croner-rust#100](https://github.com/Hexagon/croner-rust/pull/100) (merged): cron descriptions of a list of steps use the values it matches, so */3,*/6 reads as every 3 minutes instead of listing all 20 minutes, and stepped lists covering the whole field, such as */2,1-59/2, read as every minute
- [porsager/postgres#1356](https://github.com/porsager/postgres/pull/1356) (merged): dates before year 1 and after year 9999 are sent in the form PostgreSQL accepts (year 0044 BC, 10000), so a value read from the database can be written back
- [fallahn/tmxlite#192](https://github.com/fallahn/tmxlite/pull/192) (merged): template instances keep their own rotation, visibility, tile and text even when the value equals the default, like Tiled, so an instance can undo a template's rotation or hidden flag
- [Thraka/SadConsole#384](https://github.com/Thraka/SadConsole/pull/384) (merged): lowering a ScrollBar's maximum clamps its value, so removing items from a ListBox scrolled to the bottom no longer throws IndexOutOfRangeException
- [fallahn/tmxlite#193](https://github.com/fallahn/tmxlite/pull/193) (merged): image collection tiles that use only part of their image (Tiled 1.9+) read their sub-rectangle position and size instead of the whole image
- [perpetualKid/GetText.NET#65](https://github.com/perpetualKid/GetText.NET/pull/65) (merged): the extractor writes an interpolation's alignment the way it is formatted at run time, so `$"{x, 10}"` is extracted as `{0,10}` and finds its translation, and a nested interpolated string no longer lends its alignment or format to the outer one
- [yhirose/cpp-httplib#2703](https://github.com/yhirose/cpp-httplib/pull/2703) (merged): a Range request skips the ranges that start past the end of the content and answers 206 with the rest, as RFC 9110 says, instead of rejecting the whole set with 416
- [porsager/postgres#1363](https://github.com/porsager/postgres/pull/1363) (merged): a `max_pipeline` below 1 is read as 1, so with `max_pipeline: 0` (the v3 way to turn pipelining off) queries waiting for a connection are sent instead of hanging forever
- [fallahn/tmxlite#194](https://github.com/fallahn/tmxlite/pull/194) (merged): the legacy `terrain` attribute of a tile keeps its empty corners, so values such as `0,,,` or `,,0,` read as four corners with -1 for the empty ones instead of shifting into the wrong places
- [phaserjs/phaser#7401](https://github.com/phaserjs/phaser/pull/7401) (merged): BitmapText and DynamicBitmapText round their glyph vertices like other game objects, so text at fractional positions is sharp with `roundPixels: true`
- [phaserjs/phaser#7403](https://github.com/phaserjs/phaser/pull/7403) (merged): a tile with `flipY` on a WebGL tilemap layer is flipped in place instead of being drawn off to the side
- [phaserjs/phaser#7404](https://github.com/phaserjs/phaser/pull/7404) (merged): `getTileAtWorldXY` on staggered maps returns the tile under the point; odd rows were one tile off and the top half of a tile often hit the row above
- [phaserjs/phaser#7406](https://github.com/phaserjs/phaser/pull/7406) (merged): the camera's `worldView` uses the camera origin, so with zoom and an origin other than 0.5 culling works on the area that is actually rendered
- [phaserjs/phaser#7407](https://github.com/phaserjs/phaser/pull/7407) (merged): a nested Container drawn after a sibling with its own blend mode no longer picks up that blend mode
- [phaserjs/phaser#7408](https://github.com/phaserjs/phaser/pull/7408) (merged): `createFromObjects` places objects on isometric maps where Tiled shows them, for any tile ratio, with tile objects anchored at their bottom center
- [phaserjs/phaser#7409](https://github.com/phaserjs/phaser/pull/7409) (merged): `getTilesWithinShape` works on isometric layers, testing each tile's diamond instead of returning an empty list
- [chickensoft-games/GodotEnv#316](https://github.com/chickensoft-games/GodotEnv/pull/316) (merged): installs Godot 4.8 and newer on macOS, which ship separate arm64 and x86_64 editors instead of a universal build
- [porsager/postgres#1365](https://github.com/porsager/postgres/pull/1365) (merged): a helper in a `set` or `select` list builds after an earlier item that uses `case`, `and`, `is`, `left()` or `filter (...)`, instead of throwing `x.replace is not a function`
- [yhirose/cpp-httplib#2704](https://github.com/yhirose/cpp-httplib/pull/2704) (merged): a multipart part whose `filename*` carries a language tag (`UTF-8'en'%41.txt`) is accepted as RFC 8187 allows, instead of failing the whole request with 400
- [MapsterMapper/Mapster#1042](https://github.com/MapsterMapper/Mapster/pull/1042) (merged): negative constants and unnamed enum values stay one operand in generated code, so `(DayOfWeek)(-1)` and `(-5).ToString()` no longer turn into a subtraction or a negated string that does not compile
- [fallahn/tmxlite#195](https://github.com/fallahn/tmxlite/pull/195) (merged): infinite maps saved with the XML layer format now load the tiles inside their `<chunk>` elements instead of coming back empty
- [mini-software/MiniExcel#1081](https://github.com/mini-software/MiniExcel/pull/1081) (merged): `aaa`, `aaaa` (day of the week) and `e` (era year) are read as date codes, so formats such as `m/d (aaa)` and `e/m/d` return a `DateTime` instead of the serial number

### Tech stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Netty](https://img.shields.io/badge/Netty-0F5C8C?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square)
![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D6?style=flat-square)

---

## 繁體中文

### 關於我

- 專注在**線上遊戲的伺服器端**：封包協定、遊戲邏輯、經濟系統，以及營運用的管理工具
- 做即時遊戲的**連線同步**：權威伺服器、客戶端預測、延遲補償與流量優化
- 做 **2D 遊戲素材工具**：地圖、sprite、點陣字型，網頁和命令列都能用
- 處理遊戲資料用的 **MySQL／SQL Server**：結構設計、備份與效能調整

### 作品

| 專案 | 說明 |
|---|---|
| [sidescroll-net](https://github.com/vtxe02023274/sidescroll-net) | 橫向捲軸多人連線的權威伺服器：客戶端預測（修正量 0）、內插、延遲補償、快照差量與視野裁切（[線上試玩](https://vtxe02023274.github.io/sidescroll-net/)） |
| [pktspec](https://github.com/vtxe02023274/pktspec) | 用一份 YAML 描述遊戲封包（支援位元欄位與條件欄位），產生 Java、C#、TypeScript、C++ 讀寫程式、Wireshark 外掛與文件；`diff` 檢查新舊版相容、`fuzz` 產生測試資料 |
| [isotiles](https://github.com/vtxe02023274/isotiles) | 網頁版等角與交錯式地圖編輯器，讀寫 Tiled 地圖，渲染與 Tiled 逐像素一致（[線上試用](https://vtxe02023274.github.io/isotiles/)） |
| [aseview](https://github.com/vtxe02023274/aseview) | Aseprite 檢視與匯出：sprite sheet、逐標籤 GIF、放大、逐圖層，網頁與命令列都能用（[線上試用](https://vtxe02023274.github.io/aseview/)） |
| [fntview](https://github.com/vtxe02023274/fntview) | BMFont 點陣字型檢查與轉檔，支援 SDF／MSDF，也能從 .ttf 產生字型（[線上試用](https://vtxe02023274.github.io/fntview/)） |
| [tiledcheck](https://github.com/vtxe02023274/tiledcheck) | Tiled 地圖檢查：缺檔、超出範圍的圖塊、重疊或沒用到的 tileset，可放進 GitHub Actions |

### 開源貢獻

- [colyseus/schema#245](https://github.com/colyseus/schema/pull/245)（已合併）：多人連線狀態同步庫，巢狀集合在定義時就給出清楚的錯誤，不再到執行時才莫名失敗
- [melonjs/melonJS#1759](https://github.com/melonjs/melonJS/pull/1759)（已合併）：HTML5 遊戲引擎，等角地圖上的圖塊物件改成放在 Tiled 畫的位置，不再偏移
- [pixijs/pixijs#12324](https://github.com/pixijs/pixijs/pull/12324)（已合併）：2D 繪圖引擎，HTMLText 新增 safariFontDelay 選項，字型已載入時 Safari 不必再固定等 100ms
- [melonjs/melonJS#1766](https://github.com/melonjs/melonJS/pull/1766)（已合併）：HTML5 遊戲引擎，等角地圖的碰撞形狀依圖塊比例投影，非 2:1 圖塊不再左右拉伸
- [diasurgical/DevilutionX#8808](https://github.com/diasurgical/DevilutionX/pull/8808)（已合併）：經典 ARPG 的開源移植，開啟 UNPACKED_MPQS 時一律引入 mod 標頭檔，修好編譯失敗
- [adamhathcock/sharpcompress#1497](https://github.com/adamhathcock/sharpcompress/pull/1497)（已合併）：.NET 壓縮函式庫，DeflateStream 以 leaveOpen: true 關閉時補寫最後的壓縮區塊，不再輸出空資料
- [fallahn/tmxlite#187](https://github.com/fallahn/tmxlite/pull/187)（已合併）：C++ Tiled 地圖讀取庫，物件範本與其圖塊集改從各自所在目錄解析路徑，放在子資料夾的範本不再讀不到
- [philterd/phileas-dotnet#200](https://github.com/philterd/phileas-dotnet/pull/200)（已合併）：.NET 個資遮蔽函式庫，郵遞區號過濾器不再把 `2026-00847` 這類用連字號接在較長編號後的五位數誤判為郵遞區號
- [mini-software/MiniExcel#1052](https://github.com/mini-software/MiniExcel/pull/1052)（已合併）：.NET Excel／CSV 讀寫庫，有標題列的 CSV 也套用 ReadEmptyFieldsAsDefault，空欄位改回型別預設值
- [MapsterMapper/Mapster#1036](https://github.com/MapsterMapper/Mapster/pull/1036)（已合併）：.NET 物件對應庫，運算式轉成 C# 程式碼時跳脫字元與字串常數裡的換行等控制字元，產生的程式碼不再無法編譯
- [RevenantX/LiteNetLib#621](https://github.com/RevenantX/LiteNetLib/pull/621)（已合併）：C# 可靠 UDP 網路庫，字串依 maxLength 截斷時不再切開代理字元對，長度上限處有 emoji 的訊息不再送出失敗
- [ncalc/ncalc#645](https://github.com/ncalc/ncalc/pull/645)（已合併）：.NET 運算式求值庫，ToExpressionString 輸出時保留 Guid 值，不再被吞掉變成空字串
- [quartznet/quartznet#4363](https://github.com/quartznet/quartznet/pull/4363)（已合併）：.NET 排程函式庫，沒有基底的行事曆不再等於套了基底的同一份行事曆，六種行事曆的 Equals 改為對稱
- [NLog/NLog#6380](https://github.com/NLog/NLog/pull/6380)（已合併）：.NET 日誌函式庫，條件式裡超出 Int32 範圍的整數改為正常解析，不再丟出 OverflowException
- [mini-software/MiniExcel#1059](https://github.com/mini-software/MiniExcel/pull/1059)（已合併）：.NET Excel／CSV 讀寫庫，CSV 欄位先去掉外層引號再還原跳脫，全是引號的欄位不再少一個引號
- [kaplayjs/kaplay#1184](https://github.com/kaplayjs/kaplay/pull/1184)（已合併）：JavaScript 遊戲框架，AudioPlay.time() 會跟著播放速度、detune 與跳轉位置更新，不再回報過時的播放時間
- [porsager/postgres#1286](https://github.com/porsager/postgres/pull/1286)（已合併）：Node.js PostgreSQL 驅動，LISTEN 第一次重連失敗時會繼續重試
- [nissl-lab/npoi#1938](https://github.com/nissl-lab/npoi/pull/1938)（已合併）：.NET 試算表函式庫，XSSFWorkbook.ForceFormulaRecalculation 會保留設定的值
- [WerWolv/ImHex#2936](https://github.com/WerWolv/ImHex/pull/2936)（已合併）：十六進位編輯器，模式語言的 Instruction 型別在所有語法都能用，不再只有 default 語法
- [quartznet/quartznet#4380](https://github.com/quartznet/quartznet/pull/4380)（已合併）：.NET 排程函式庫，把行事曆 Equals 對稱的修正移植到 3.x 版，隨 3.22.11 發布
- [ncalc/ncalc#646](https://github.com/ncalc/ncalc/pull/646)（已合併）：.NET 運算式求值庫，序列化字串時跳脫引號、反斜線和換行，ToExpressionString 的輸出能再解析回來
- [RevenantX/LiteNetLib#622](https://github.com/RevenantX/LiteNetLib/pull/622)（已合併）：C# 可靠 UDP 網路庫，陣列超過 65535 個元素、放不進 ushort 長度欄位時直接丟例外，不再默默寫出錯誤的長度
- [quartznet/quartznet#4398](https://github.com/quartznet/quartznet/pull/4398)（已合併）：.NET 排程函式庫，不同時區的同一份行事曆不再被判定相等，五種行事曆的 Equals 跟 BaseCalendar 一樣比對時區
- [adamhathcock/sharpcompress#1503](https://github.com/adamhathcock/sharpcompress/pull/1503)（已合併）：.NET 壓縮函式庫，tar 的修改時間早於 1970 或晚於 2242 年時，GNU 格式改用 base-256 寫入，不再蓋到大小欄位，也能讀回 GNU tar 寫的這類時間
- [fallahn/tmxlite#188](https://github.com/fallahn/tmxlite/pull/188)（已合併）：C++ Tiled 地圖讀取庫，zstd 壓縮的圖層不再掉進 zlib 分支，用 zstd 存的地圖能正確讀出圖塊
- [mini-software/MiniExcel#1066](https://github.com/mini-software/MiniExcel/pull/1066)（已合併）：.NET Excel／CSV 讀寫庫，IV 之後的欄名（如 IW、XFD）能正確換算成欄位索引，不再失敗
- [xoofx/Tomlyn#143](https://github.com/xoofx/Tomlyn/pull/143)（已合併）：.NET TOML 函式庫，DateTime 與 DateTimeOffset 寫出時保留小數秒，不再被截成整秒
- [xoofx/SharpYaml#182](https://github.com/xoofx/SharpYaml/pull/182)（已合併）：.NET YAML 函式庫，開啟 UseSchema 時 decimal 欄位保留完整精度，不再先轉成 double 只剩約 15 位
- [scriban/scriban#695](https://github.com/scriban/scriban/pull/695)（已合併）：.NET 樣板引擎，string.slice1 與 Liquid 的 slice 遇到超出字串開頭的負數起點時回傳空字串，不再丟例外
- [duckdb/duckdb-node-neo#538](https://github.com/duckdb/duckdb-node-neo/pull/538)（已合併）：DuckDB 的 Node.js 用戶端，DATE 的正負無限大印成 infinity 與 -infinity，跟 DuckDB 一致，不再印成超出範圍一天的日期
- [fallahn/tmxlite#189](https://github.com/fallahn/tmxlite/pull/189)（已合併）：C++ Tiled 地圖讀取庫，截斷的 zlib 資料改為回報錯誤不再無限加大緩衝區，base64 圖層資料不足時不再讀過結尾
- [genaray/Arch#324](https://github.com/genaray/Arch/pull/324)（已合併）：C# ECS 函式庫，排他查詢不再誤配到多帶一個高編號元件的 archetype，元件種類超過 32 個時才會出現
- [mini-software/MiniExcel#1067](https://github.com/mini-software/MiniExcel/pull/1067)（已合併）：.NET Excel／CSV 讀寫庫，資料讀取器的 GetChars 在緩衝區為 null 時照 IDataRecord 規範回傳欄位長度，不再一律回 0
- [duckdb/duckdb-node-neo#547](https://github.com/duckdb/duckdb-node-neo/pull/547)（已合併）：DuckDB 的 Node.js 用戶端，TIMESTAMP_S 與 TIMESTAMP_MS 的正負無限大印成 infinity 與 -infinity，跟 DuckDB 一致，不再印成超出範圍的時間
- [adamhathcock/sharpcompress#1506](https://github.com/adamhathcock/sharpcompress/pull/1506)（已合併）：.NET 壓縮函式庫，tar 的檔名、連結目標和 ustar 前綴保留開頭與結尾的空白，" notes.txt" 和 "notes.txt " 不再被讀成同一個檔案
- [perpetualKid/GetText.NET#60](https://github.com/perpetualKid/GetText.NET/pull/60)（已合併）：.NET gettext 翻譯庫，修正阿拉伯語、冰島語與塔切希特語的內建複數規則，數量 103、21、0 等不再選錯翻譯句
- [ncalc/ncalc#648](https://github.com/ncalc/ncalc/pull/648)（已合併）：.NET 運算式求值庫，ToExpressionString 把 DateTime 寫成 #...# 日期常值能解析的格式並保留毫秒，12 小時制地區的輸出也能再解析回來
- [colyseus/schema#261](https://github.com/colyseus/schema/pull/261)（已合併）：多人連線狀態同步庫，從表情符號中間截斷留下的孤立代理字元改編碼成 U+FFFD，長度標頭對得上，後面的欄位不再解錯
- [fallahn/tmxlite#190](https://github.com/fallahn/tmxlite/pull/190)（已合併）：C++ Tiled 地圖讀取庫，圖塊機率改照 Tiled 的相對權重讀取，0.5 這類小數權重不再變成 0，權重 2 也不再比預設值低
- [fallahn/tmxlite#191](https://github.com/fallahn/tmxlite/pull/191)（已合併）：C++ Tiled 地圖讀取庫，沒有 color 屬性的文字物件改照 Tiled 預設為黑色，用預設顏色的文字不再讀成白色
- [mini-software/MiniExcel#1072](https://github.com/mini-software/MiniExcel/pull/1072)（已合併）：.NET Excel／CSV 讀寫庫，有標題列的 CSV 某列欄位比標題多（例如結尾多一個分隔符號）時略過多出的欄位，不再丟 KeyNotFoundException
- [philterd/phileas-dotnet#204](https://github.com/philterd/phileas-dotnet/pull/204)（已合併）：.NET 個資遮蔽函式庫，遮蔽格式的 `%l` 換成分類標籤（沒有就留空），並支援用 `%v` 帶出原始值，不再把兩者原樣留在輸出
- [perpetualKid/GetText.NET#61](https://github.com/perpetualKid/GetText.NET/pull/61)（已合併）：.NET gettext 翻譯庫，帶情境的複數翻譯會像一般複數翻譯一樣代入數量，帶情境的翻譯也改用目錄設定的 FormatProvider，畫面不再出現原樣的 {0}
- [Hexagon/croner-rust#94](https://github.com/Hexagon/croner-rust/pull/94)（已合併）：Rust cron 解析庫，帶步長的欄位只有值跟 */N 相同時才描述成「每 N」，1-6/2 這類範圍不再被說成每 2 個月
- [adhocore/gronx#88](https://github.com/adhocore/gronx/pull/88)（已合併）：Go cron 解析庫，星期欄沒寫終點的步長（例如 1/2）會算到 7，跟 1-7/2 一樣也會排到星期日
- [perpetualKid/GetText.NET#62](https://github.com/perpetualKid/GetText.NET/pull/62)（已合併）：.NET gettext 翻譯庫，編譯後的複數規則把 && 和 || 當成會短路的邏輯運算，跟直譯版一致，2 && 4 為真，被條件保護的除以零不再丟例外
- [Hexagon/croner-rust#98](https://github.com/Hexagon/croner-rust/pull/98)（已合併）：Rust cron 解析庫，步長比欄位範圍還大時不再描述成「每 N」，*/100 分改說成第 0 分；帶步長的小時前面接每秒或每分時，文法改成「Every minute, of every 2 hours」
- [mini-software/MiniExcel#1076](https://github.com/mini-software/MiniExcel/pull/1076)（已合併）：.NET Excel／CSV 讀寫庫，範圍內空儲存格太多時丟出的例外會寫出控制它的 `OpenXmlConfiguration.MaxSynthesizedCells` 和關閉方法，README 與升級說明也補上這個上限
- [perpetualKid/GetText.NET#63](https://github.com/perpetualKid/GetText.NET/pull/63)（已合併）：.NET gettext 翻譯庫，複數規則的比較運算（<、>、<=、>=）優先於 == 與 !=，跟 GNU gettext 一致，3 != 2 < 1 得 1 不再得 0
- [Hexagon/croner-rust#99](https://github.com/Hexagon/croner-rust/pull/99)（已合併）：Rust cron 解析庫，帶步長的年份範圍會描述出年份，2024-2030/2 說成「every 2 years from 2024 to 2030」，不再丟掉範圍
- [RevenantX/LiteNetLib#627](https://github.com/RevenantX/LiteNetLib/pull/627)（已合併）：C# 可靠 UDP 網路庫，NetPacketProcessor 遇到巢狀型別、INetSerializable 或自訂讀寫型別的 null 陣列時寫成空陣列，不再丟 NullReferenceException
- [mini-software/MiniExcel#1080](https://github.com/mini-software/MiniExcel/pull/1080)（已合併）：.NET Excel／CSV 讀寫庫，範本填值時左上角儲存格沒有 `<c>` 元素（例如 ClosedXML 寫出的空白格）的合併範圍會保留，不再被丟掉
- [yhirose/cpp-httplib#2702](https://github.com/yhirose/cpp-httplib/pull/2702)（已合併）：C++ 單檔 HTTP 函式庫，Digest 驗證的 challenge 參數名稱不分大小寫，`Realm`、`Nonce`、`Algorithm=SHA-256` 這類寫法不再被忽略，客戶端不會因此放棄或退回 MD5
- [ncalc/ncalc#656](https://github.com/ncalc/ncalc/pull/656)（已合併）：.NET 運算式求值庫，跳脫的反斜線後面接 `u` 時保持原樣，`'C:\\users\\u0041'` 重新得到 `C:\users\u0041`，不再被解成 `C:\usersA`，含這類文字的字串序列化後也能再解析回來
- [RevenantX/LiteNetLib#628](https://github.com/RevenantX/LiteNetLib/pull/628)（已合併）：C# 可靠 UDP 網路庫，NetSerializer 遇到超過 65535 個元素的巢狀型別陣列或清單時丟出例外，不再寫入截斷後的數量卻寫出全部元素，讓讀端後面的欄位錯位
- [perpetualKid/GetText.NET#64](https://github.com/perpetualKid/GetText.NET/pull/64)（已合併）：.NET gettext 翻譯庫，複數規則在運算式之後還有多餘內容（例如 `n 1`、`n != 1)`）時直接報錯，不再默默截斷；規則無效的 .mo 檔載入失敗時翻譯目錄維持原狀，不再只載入一半
- [Hexagon/croner-rust#100](https://github.com/Hexagon/croner-rust/pull/100)（已合併）：Rust cron 解析庫，多個步長組成的清單依實際符合的值描述，*/3,*/6 說成每 3 分鐘，不再列出 20 個分鐘；涵蓋整個欄位的步長清單（例如 */2,1-59/2）說成每分鐘
- [porsager/postgres#1356](https://github.com/porsager/postgres/pull/1356)（已合併）：Node.js PostgreSQL 驅動，西元 1 年以前和 9999 年以後的日期改用 PostgreSQL 接受的寫法送出（例如 0044 BC、10000），從資料庫讀出的值可以原樣寫回
- [fallahn/tmxlite#192](https://github.com/fallahn/tmxlite/pull/192)（已合併）：C++ Tiled 地圖讀取庫，範本實例自己設的旋轉、顯示、圖塊和文字即使等於預設值也會保留，跟 Tiled 一致，實例可以取消範本的旋轉或隱藏
- [Thraka/SadConsole#384](https://github.com/Thraka/SadConsole/pull/384)（已合併）：C# 文字介面遊戲引擎，ScrollBar 的最大值調低時會把目前值一起夾回範圍內，捲到底的 ListBox 移除項目不再丟 IndexOutOfRangeException
- [fallahn/tmxlite#193](https://github.com/fallahn/tmxlite/pull/193)（已合併）：C++ Tiled 地圖讀取庫，圖片集合中只用圖片一部分的圖塊（Tiled 1.9 起）改讀它自己的子矩形位置和大小，不再當成整張圖
- [perpetualKid/GetText.NET#65](https://github.com/perpetualKid/GetText.NET/pull/65)（已合併）：.NET gettext 翻譯庫，抽取器寫出的插值對齊寫法跟執行時一致，`$"{x, 10}"` 抽成 `{0,10}`，翻譯查得到；外層插值也不再誤用巢狀插值字串的對齊和格式
- [yhirose/cpp-httplib#2703](https://github.com/yhirose/cpp-httplib/pull/2703)（已合併）：C++ 單檔 HTTP 函式庫，Range 請求略過起點超出內容長度的範圍，其餘照 RFC 9110 回 206，不再整組回 416
- [porsager/postgres#1363](https://github.com/porsager/postgres/pull/1363)（已合併）：Node.js PostgreSQL 驅動，`max_pipeline` 小於 1 時當成 1，沿用 v3 寫法設成 0 的人，等連線的查詢會送出，不再永遠卡住
- [fallahn/tmxlite#194](https://github.com/fallahn/tmxlite/pull/194)（已合併）：C++ Tiled 地圖讀取庫，舊版圖塊 `terrain` 屬性的空角落改讀成 -1，`0,,,`、`,,0,` 這類寫法不再把角落錯位
- [phaserjs/phaser#7401](https://github.com/phaserjs/phaser/pull/7401)（已合併）：HTML5 遊戲引擎，BitmapText 與 DynamicBitmapText 的字形頂點跟其他物件一樣取整，開 `roundPixels: true` 時小數座標的文字不再模糊
- [phaserjs/phaser#7403](https://github.com/phaserjs/phaser/pull/7403)（已合併）：HTML5 遊戲引擎，WebGL 圖塊圖層上設 `flipY` 的圖塊改在原位翻轉，不再畫到旁邊
- [phaserjs/phaser#7404](https://github.com/phaserjs/phaser/pull/7404)（已合併）：HTML5 遊戲引擎，交錯地圖的 `getTileAtWorldXY` 回傳點所在的圖塊，奇數列不再偏一格，圖塊上半部也不再落到上一列
- [phaserjs/phaser#7406](https://github.com/phaserjs/phaser/pull/7406)（已合併）：HTML5 遊戲引擎，攝影機 `worldView` 改用攝影機原點計算，縮放且原點不是 0.5 時，裁切範圍跟實際畫面一致
- [phaserjs/phaser#7407](https://github.com/phaserjs/phaser/pull/7407)（已合併）：HTML5 遊戲引擎，巢狀 Container 畫在自帶混合模式的兄弟物件之後，不再沿用那個混合模式
- [phaserjs/phaser#7408](https://github.com/phaserjs/phaser/pull/7408)（已合併）：HTML5 遊戲引擎，等角地圖的 `createFromObjects` 照 Tiled 的位置放物件，任何圖塊比例都對，圖塊物件以底部中心對齊
- [phaserjs/phaser#7409](https://github.com/phaserjs/phaser/pull/7409)（已合併）：HTML5 遊戲引擎，`getTilesWithinShape` 支援等角圖層，逐格用菱形判斷，不再回傳空陣列
- [chickensoft-games/GodotEnv#316](https://github.com/chickensoft-games/GodotEnv/pull/316)（已合併）：Godot 版本管理工具，macOS 上可安裝 4.8 起分 arm64、x86_64 兩版、不再有 universal 版的 Godot
- [porsager/postgres#1365](https://github.com/porsager/postgres/pull/1365)（已合併）：Node.js PostgreSQL 驅動，`set`、`select` 清單前面的項目用了 `case`、`and`、`is`、`left()` 或 `filter (...)` 時，後面的輔助函式照常組出 SQL，不再丟 `x.replace is not a function`
- [yhirose/cpp-httplib#2704](https://github.com/yhirose/cpp-httplib/pull/2704)（已合併）：C++ 單檔 HTTP 函式庫，multipart 的 `filename*` 帶語言標籤（`UTF-8'en'%41.txt`）時照 RFC 8187 接受，不再讓整個請求回 400
- [MapsterMapper/Mapster#1042](https://github.com/MapsterMapper/Mapster/pull/1042)（已合併）：.NET 物件對應庫，負數常數與未命名的列舉值在產生的程式碼裡保持為一個運算元，`(DayOfWeek)(-1)`、`(-5).ToString()` 不再變成減法或對字串取負而編譯失敗
- [fallahn/tmxlite#195](https://github.com/fallahn/tmxlite/pull/195)（已合併）：C++ Tiled 地圖載入庫，用 XML 圖層格式存的無限地圖會讀出 `<chunk>` 裡的圖塊，不再載入成空地圖
- [mini-software/MiniExcel#1081](https://github.com/mini-software/MiniExcel/pull/1081)（已合併）：.NET Excel 讀寫庫，`aaa`、`aaaa`（星期）與 `e`（年號年份）當成日期碼，`m/d (aaa)`、`e/m/d` 這類格式讀出 `DateTime`，不再是序號

<div align="center">
<sub>如果有幫到你，歡迎點個星星 · If something here helps you, a star is always appreciated</sub>
</div>
