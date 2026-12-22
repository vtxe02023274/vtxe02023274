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
</table>

**More:**
[fntview](https://github.com/vtxe02023274/fntview) (BMFont bitmap font viewer and converter, SDF / MSDF) ·
[tiledcheck](https://github.com/vtxe02023274/tiledcheck) (lint Tiled maps locally or in GitHub Actions)

### Open source contributions

167 merged pull requests, including:

- [phaserjs/phaser#7404](https://github.com/phaserjs/phaser/pull/7404): `getTileAtWorldXY` on staggered maps returns the tile under the point; odd rows were one tile off and the top half of a tile often hit the row above
- [pixijs/pixijs#12324](https://github.com/pixijs/pixijs/pull/12324): add a safariFontDelay option so HTMLText can skip the fixed 100ms font wait in Safari
- [colyseus/schema#245](https://github.com/colyseus/schema/pull/245): reject collections of collections with a clear error when the schema is defined
- [WerWolv/ImHex#2936](https://github.com/WerWolv/ImHex/pull/2936): the pattern language accepts the Instruction type in every syntax, not only default
- [NLog/NLog#6380](https://github.com/NLog/NLog/pull/6380): parse integer literals outside the Int32 range in conditions instead of throwing OverflowException
- [yhirose/cpp-httplib#2703](https://github.com/yhirose/cpp-httplib/pull/2703): a Range request skips the ranges that start past the end of the content and answers 206 with the rest, as RFC 9110 says, instead of rejecting the whole set with 416

<details>
<summary>112 more</summary>

- [melonjs/melonJS#1759](https://github.com/melonjs/melonJS/pull/1759): place tile objects on isometric maps where Tiled draws them
- [melonjs/melonJS#1766](https://github.com/melonjs/melonJS/pull/1766): project isometric collision shapes with the map tile ratio instead of a fixed 2:1
- [diasurgical/DevilutionX#8808](https://github.com/diasurgical/DevilutionX/pull/8808): fix the build with UNPACKED_MPQS=ON by always including the mod identity header
- [adamhathcock/sharpcompress#1497](https://github.com/adamhathcock/sharpcompress/pull/1497): flush the final block when a DeflateStream is disposed with leaveOpen: true
- [fallahn/tmxlite#187](https://github.com/fallahn/tmxlite/pull/187): resolve tileset and template paths relative to their own file so templates in subfolders load
- [philterd/phileas-dotnet#200](https://github.com/philterd/phileas-dotnet/pull/200): stop the ZIP code filter from flagging five digits hyphen-joined to a longer identifier such as `2026-00847`
- [mini-software/MiniExcel#1052](https://github.com/mini-software/MiniExcel/pull/1052): honor ReadEmptyFieldsAsDefault for CSV files read with a header row
- [MapsterMapper/Mapster#1036](https://github.com/MapsterMapper/Mapster/pull/1036): escape control characters in char and string constants so translated expressions and generated code compile
- [RevenantX/LiteNetLib#621](https://github.com/RevenantX/LiteNetLib/pull/621): cut strings before a surrogate pair when truncating to maxLength so NetDataWriter no longer throws on emoji at the limit
- [ncalc/ncalc#645](https://github.com/ncalc/ncalc/pull/645): keep Guid values in ToExpressionString output instead of dropping them
- [quartznet/quartznet#4363](https://github.com/quartznet/quartznet/pull/4363): a calendar with no base calendar no longer equals the same calendar layered over one, making the six calendar Equals symmetric
- [mini-software/MiniExcel#1059](https://github.com/mini-software/MiniExcel/pull/1059): strip enclosing quotes before unescaping CSV fields so fields made only of quotes round-trip
- [kaplayjs/kaplay#1184](https://github.com/kaplayjs/kaplay/pull/1184): make AudioPlay.time() follow playback speed, detune and seek instead of reporting a stale position
- [porsager/postgres#1286](https://github.com/porsager/postgres/pull/1286): retry a LISTEN reconnect when its first attempt fails
- [nissl-lab/npoi#1938](https://github.com/nissl-lab/npoi/pull/1938): XSSFWorkbook.ForceFormulaRecalculation keeps the value that was assigned
- [quartznet/quartznet#4380](https://github.com/quartznet/quartznet/pull/4380): port the symmetric calendar Equals fix to the 3.x line, shipping in 3.22.11
- [ncalc/ncalc#646](https://github.com/ncalc/ncalc/pull/646): escape quotes, backslashes and line breaks when serializing string literals, so ToExpressionString output parses back
- [RevenantX/LiteNetLib#622](https://github.com/RevenantX/LiteNetLib/pull/622): throw instead of silently writing a wrapped length when an array has more than 65535 elements for its ushort length header
- [quartznet/quartznet#4398](https://github.com/quartznet/quartznet/pull/4398): calendars in different time zones no longer compare equal, so the five typed calendar Equals check TimeZone like BaseCalendar does
- [adamhathcock/sharpcompress#1503](https://github.com/adamhathcock/sharpcompress/pull/1503): write tar mtimes before 1970 or after 2242 in base-256 for GNU format instead of overwriting the size field, and read GNU tar's base-256 times
- [fallahn/tmxlite#188](https://github.com/fallahn/tmxlite/pull/188): zstd-compressed tile layers no longer fall through to the zlib path, so maps saved with zstd load their tiles
- [mini-software/MiniExcel#1066](https://github.com/mini-software/MiniExcel/pull/1066): column names past IV, such as IW and XFD, now resolve to their real column index instead of failing
- [xoofx/Tomlyn#143](https://github.com/xoofx/Tomlyn/pull/143): write the fractional seconds of DateTime and DateTimeOffset values, so sub-second times round-trip instead of being cut to whole seconds
- [xoofx/SharpYaml#182](https://github.com/xoofx/SharpYaml/pull/182): decimal members read with UseSchema keep their full precision instead of going through double and stopping at about 15 digits
- [scriban/scriban#695](https://github.com/scriban/scriban/pull/695): string.slice1 and the Liquid slice filter return an empty string when a negative start lands before the string, instead of throwing
- [duckdb/duckdb-node-neo#538](https://github.com/duckdb/duckdb-node-neo/pull/538): DATE infinity values print as infinity and -infinity, matching DuckDB, instead of as dates one day past the DATE range
- [fallahn/tmxlite#189](https://github.com/fallahn/tmxlite/pull/189): stop on truncated zlib data instead of growing the buffer until allocation fails, and stop reading past the end of short base64 layer data
- [genaray/Arch#324](https://github.com/genaray/Arch/pull/324): exclusive queries no longer match archetypes that also have a component whose id sits in a higher bitset word, which showed up once a project had more than 32 component types
- [mini-software/MiniExcel#1067](https://github.com/mini-software/MiniExcel/pull/1067): the data reader's GetChars returns the field length when called with a null buffer, as IDataRecord documents, instead of always returning 0
- [duckdb/duckdb-node-neo#547](https://github.com/duckdb/duckdb-node-neo/pull/547): TIMESTAMP_S and TIMESTAMP_MS infinity values print as infinity and -infinity, matching DuckDB, instead of as out-of-range timestamps
- [adamhathcock/sharpcompress#1506](https://github.com/adamhathcock/sharpcompress/pull/1506): tar entry names, link targets and the ustar prefix keep their leading and trailing spaces instead of being trimmed, so entries such as " notes.txt" and "notes.txt " no longer collapse into one file
- [perpetualKid/GetText.NET#60](https://github.com/perpetualKid/GetText.NET/pull/60): fix the built-in plural rules for Arabic, Icelandic and Tachelhit, so counts such as 103, 21 or 0 pick the right translated form
- [ncalc/ncalc#648](https://github.com/ncalc/ncalc/pull/648): ToExpressionString writes DateTime values in a form the #...# date literal parser accepts and keeps milliseconds, so expressions with dates parse back in 12-hour cultures too
- [colyseus/schema#261](https://github.com/colyseus/schema/pull/261): encode a lone surrogate (a string cut in the middle of an emoji) as U+FFFD so the length header matches and the values after it decode correctly
- [fallahn/tmxlite#190](https://github.com/fallahn/tmxlite/pull/190): read tile probability as Tiled's relative weight, so fractional weights such as 0.5 no longer become 0 and a weight of 2 no longer ranks below the default
- [fallahn/tmxlite#191](https://github.com/fallahn/tmxlite/pull/191): text objects without a color attribute default to black like Tiled, so text drawn with Tiled's default color no longer loads as white
- [mini-software/MiniExcel#1072](https://github.com/mini-software/MiniExcel/pull/1072): CSV rows with more fields than the header row, such as a trailing separator, now leave out the extra fields instead of throwing KeyNotFoundException
- [philterd/phileas-dotnet#204](https://github.com/philterd/phileas-dotnet/pull/204): the redaction format replaces `%l` with the label or an empty string and supports `%v` for the original value, instead of leaving both in the output
- [perpetualKid/GetText.NET#61](https://github.com/perpetualKid/GetText.NET/pull/61): GetParticularPluralString fills the count into the translated string like GetPluralString, and GetParticularString uses the catalog's FormatProvider, so context plurals no longer show a raw {0}
- [Hexagon/croner-rust#94](https://github.com/Hexagon/croner-rust/pull/94): cron descriptions say "every N" only when a stepped field holds the same values as */N, so ranges such as 1-6/2 are no longer described as every 2 months
- [adhocore/gronx#88](https://github.com/adhocore/gronx/pull/88): an open-ended weekday step such as 1/2 runs up to 7, so it now also matches Sunday like 1-7/2
- [perpetualKid/GetText.NET#62](https://github.com/perpetualKid/GetText.NET/pull/62): compiled plural rules evaluate && and || as short-circuiting logical operators like the interpreted rules, so 2 && 4 is true and a guarded division by zero no longer throws
- [Hexagon/croner-rust#98](https://github.com/Hexagon/croner-rust/pull/98): cron descriptions no longer call a step wider than its field "every N", so */100 minutes reads as minute 0, and every second or minute of stepped hours reads "Every minute, of every 2 hours"
- [mini-software/MiniExcel#1076](https://github.com/mini-software/MiniExcel/pull/1076): the exception for too many empty cells in a range names `OpenXmlConfiguration.MaxSynthesizedCells` and how to turn it off, and the limit is documented in the README and upgrade notes
- [perpetualKid/GetText.NET#63](https://github.com/perpetualKid/GetText.NET/pull/63): plural rules give <, >, <= and >= higher precedence than == and != like GNU gettext, so 3 != 2 < 1 evaluates to 1 instead of 0
- [Hexagon/croner-rust#99](https://github.com/Hexagon/croner-rust/pull/99): cron descriptions of a stepped year range name its years, so 2024-2030/2 reads "every 2 years from 2024 to 2030" instead of dropping the range
- [RevenantX/LiteNetLib#627](https://github.com/RevenantX/LiteNetLib/pull/627): NetPacketProcessor writes a null array of nested, INetSerializable or delegate-registered types as an empty array instead of throwing NullReferenceException
- [mini-software/MiniExcel#1080](https://github.com/mini-software/MiniExcel/pull/1080): template fill keeps merged ranges whose top-left cell has no `<c>` element, such as blank cells written by ClosedXML, instead of dropping them
- [yhirose/cpp-httplib#2702](https://github.com/yhirose/cpp-httplib/pull/2702): the Digest auth client matches challenge parameter names case-insensitively, so `Realm`, `Nonce` or `Algorithm=SHA-256` are no longer ignored, which made the client give up or fall back to MD5
- [ncalc/ncalc#656](https://github.com/ncalc/ncalc/pull/656): an escaped backslash before `u` stays a literal backslash, so `'C:\\users\\u0041'` evaluates to `C:\users\u0041` again instead of `C:\usersA`, and serialized strings with such text parse back
- [RevenantX/LiteNetLib#628](https://github.com/RevenantX/LiteNetLib/pull/628): NetSerializer throws when a nested-type array or list has more than 65535 elements instead of writing a wrapped count and every element, which shifted all following fields on the reading side
- [perpetualKid/GetText.NET#64](https://github.com/perpetualKid/GetText.NET/pull/64): plural rules with tokens left after the expression, such as `n 1` or `n != 1)`, are rejected instead of silently cut short, and a .mo file with an invalid rule leaves the catalog unchanged instead of half loaded
- [Hexagon/croner-rust#100](https://github.com/Hexagon/croner-rust/pull/100): cron descriptions of a list of steps use the values it matches, so */3,*/6 reads as every 3 minutes instead of listing all 20 minutes, and stepped lists covering the whole field, such as */2,1-59/2, read as every minute
- [porsager/postgres#1356](https://github.com/porsager/postgres/pull/1356): dates before year 1 and after year 9999 are sent in the form PostgreSQL accepts (year 0044 BC, 10000), so a value read from the database can be written back
- [fallahn/tmxlite#192](https://github.com/fallahn/tmxlite/pull/192): template instances keep their own rotation, visibility, tile and text even when the value equals the default, like Tiled, so an instance can undo a template's rotation or hidden flag
- [Thraka/SadConsole#384](https://github.com/Thraka/SadConsole/pull/384): lowering a ScrollBar's maximum clamps its value, so removing items from a ListBox scrolled to the bottom no longer throws IndexOutOfRangeException
- [fallahn/tmxlite#193](https://github.com/fallahn/tmxlite/pull/193): image collection tiles that use only part of their image (Tiled 1.9+) read their sub-rectangle position and size instead of the whole image
- [perpetualKid/GetText.NET#65](https://github.com/perpetualKid/GetText.NET/pull/65): the extractor writes an interpolation's alignment the way it is formatted at run time, so `$"{x, 10}"` is extracted as `{0,10}` and finds its translation, and a nested interpolated string no longer lends its alignment or format to the outer one
- [porsager/postgres#1363](https://github.com/porsager/postgres/pull/1363): a `max_pipeline` below 1 is read as 1, so with `max_pipeline: 0` (the v3 way to turn pipelining off) queries waiting for a connection are sent instead of hanging forever
- [fallahn/tmxlite#194](https://github.com/fallahn/tmxlite/pull/194): the legacy `terrain` attribute of a tile keeps its empty corners, so values such as `0,,,` or `,,0,` read as four corners with -1 for the empty ones instead of shifting into the wrong places
- [phaserjs/phaser#7401](https://github.com/phaserjs/phaser/pull/7401): BitmapText and DynamicBitmapText round their glyph vertices like other game objects, so text at fractional positions is sharp with `roundPixels: true`
- [phaserjs/phaser#7403](https://github.com/phaserjs/phaser/pull/7403): a tile with `flipY` on a WebGL tilemap layer is flipped in place instead of being drawn off to the side
- [phaserjs/phaser#7406](https://github.com/phaserjs/phaser/pull/7406): the camera's `worldView` uses the camera origin, so with zoom and an origin other than 0.5 culling works on the area that is actually rendered
- [phaserjs/phaser#7407](https://github.com/phaserjs/phaser/pull/7407): a nested Container drawn after a sibling with its own blend mode no longer picks up that blend mode
- [phaserjs/phaser#7408](https://github.com/phaserjs/phaser/pull/7408): `createFromObjects` places objects on isometric maps where Tiled shows them, for any tile ratio, with tile objects anchored at their bottom center
- [phaserjs/phaser#7409](https://github.com/phaserjs/phaser/pull/7409): `getTilesWithinShape` works on isometric layers, testing each tile's diamond instead of returning an empty list
- [chickensoft-games/GodotEnv#316](https://github.com/chickensoft-games/GodotEnv/pull/316): installs Godot 4.8 and newer on macOS, which ship separate arm64 and x86_64 editors instead of a universal build
- [porsager/postgres#1365](https://github.com/porsager/postgres/pull/1365): a helper in a `set` or `select` list builds after an earlier item that uses `case`, `and`, `is`, `left()` or `filter (...)`, instead of throwing `x.replace is not a function`
- [yhirose/cpp-httplib#2704](https://github.com/yhirose/cpp-httplib/pull/2704): a multipart part whose `filename*` carries a language tag (`UTF-8'en'%41.txt`) is accepted as RFC 8187 allows, instead of failing the whole request with 400
- [MapsterMapper/Mapster#1042](https://github.com/MapsterMapper/Mapster/pull/1042): negative constants and unnamed enum values stay one operand in generated code, so `(DayOfWeek)(-1)` and `(-5).ToString()` no longer turn into a subtraction or a negated string that does not compile
- [fallahn/tmxlite#195](https://github.com/fallahn/tmxlite/pull/195): infinite maps saved with the XML layer format now load the tiles inside their `<chunk>` elements instead of coming back empty
- [mini-software/MiniExcel#1081](https://github.com/mini-software/MiniExcel/pull/1081): `aaa`, `aaaa` (day of the week) and `e` (era year) are read as date codes, so formats such as `m/d (aaa)` and `e/m/d` return a `DateTime` instead of the serial number
- [yhirose/cpp-httplib#2707](https://github.com/yhirose/cpp-httplib/pull/2707): `If-Range` with a date resumes a download only when the date matches the file's `Last-Modified` exactly, as RFC 9110 requires, so a file replaced by an older one is sent in full instead of as a mismatched range
- [mini-software/MiniExcel#1083](https://github.com/mini-software/MiniExcel/pull/1083): template fill keeps the sheet's conditional formatting instead of dropping every rule
- [adamhathcock/sharpcompress#1514](https://github.com/adamhathcock/sharpcompress/pull/1514): `ZipArchive` reads the Unix modification time from the central directory `UT` field written by Info-ZIP, so it matches `ZipReader` instead of falling back to the local DOS time
- [dynamicexpresso/DynamicExpresso#379](https://github.com/dynamicexpresso/DynamicExpresso/pull/379): parse exponents in `float` and `decimal` literals such as `1e3f` and `2.5e-3M`, and `.5d`, like C#
- [fallahn/tmxlite#196](https://github.com/fallahn/tmxlite/pull/196): work out a tileset's columns from the image width like Tiled when the `columns` attribute is missing, so maps saved by Tiled 0.15 or older no longer crash with a division by zero
- [perpetualKid/GetText.NET#66](https://github.com/perpetualKid/GetText.NET/pull/66): the extractor escapes an interpolation's format clause like the rest of the message id, so `$@"{time:hh\:mm}"` no longer writes an invalid `\:` escape that `msgfmt` rejects
- [yhirose/cpp-httplib#2708](https://github.com/yhirose/cpp-httplib/pull/2708): a redirect to the same host in different letter case (`localhost` to `LOCALHOST`) counts as the same origin, so the client's auth and `Cookie` headers are kept instead of being stripped as for a cross-host redirect
- [perpetualKid/GetText.NET#67](https://github.com/perpetualKid/GetText.NET/pull/67): a `.mo` header with a quoted or dotted charset, such as `charset="utf-8"` or `charset=ANSI_X3.4-1968`, is honored, instead of the quoted one being ignored and the file decoded as UTF-8, or the dotted one cut short and the catalog failing to load
- [adamhathcock/sharpcompress#1521](https://github.com/adamhathcock/sharpcompress/pull/1521): a zip entry's Info-ZIP Unicode Path field is used only when its CRC matches the entry name, so an entry renamed by another tool keeps its new name and a truncated field no longer throws while the headers are read
- [NLog/NLog#6392](https://github.com/NLog/NLog/pull/6392): `${url-encode}` encodes a character outside the BMP, such as an emoji, as one UTF-8 sequence instead of two replacement characters
- [adamhathcock/sharpcompress#1522](https://github.com/adamhathcock/sharpcompress/pull/1522): the USTAR tar writer fills the full 155 byte prefix and 100 byte name fields, so names that fit exactly no longer throw `InvalidFormatException`
- [axuno/SmartFormat#538](https://github.com/axuno/SmartFormat/pull/538): Macedonian plurals are registered under `mk`, so `mk` and `mk-MK` no longer throw, and 111, 211, ... use the `other` form as CLDR says
- [NLog/NLog#6394](https://github.com/NLog/NLog/pull/6394): `${filesystem-normalize}` keeps a letter or digit outside the BMP, such as `𠮷`, instead of replacing each half of its surrogate pair with `_`
- [adamhathcock/sharpcompress#1523](https://github.com/adamhathcock/sharpcompress/pull/1523): the gzip `MTIME` field is read and written as unsigned, as RFC 1952 says, so times after January 2038 no longer come back as 1901
- [yhirose/cpp-httplib#2711](https://github.com/yhirose/cpp-httplib/pull/2711): a response with `Content-Encoding: x-gzip` is decoded as gzip, as RFC 9110 says, instead of being handed back still compressed
- [fallahn/tmxlite#197](https://github.com/fallahn/tmxlite/pull/197): reloading a `Map` resets its version, class, infinite flag and parallax origin, so a finite map loaded after an infinite one no longer looks for its tiles in chunks
- [pmndrs/drei#2900](https://github.com/pmndrs/drei/pull/2900): `Bounds` frames perspective cameras with `tan` instead of `atan` of the half field of view, so fitted objects sit at the distance `margin` asks for instead of 13% to 32% further away (landed in v11 via #2917)
- [perpetualKid/GetText.NET#68](https://github.com/perpetualKid/GetText.NET/pull/68): the built-in Macedonian plural rule uses `n % 100 != 11`, so 111, 211 and 1011 pick the plural form as CLDR says instead of the singular
- [adamhathcock/sharpcompress#1524](https://github.com/adamhathcock/sharpcompress/pull/1524): an empty pax `path=` or `linkpath=` deletes the field as POSIX says, instead of an empty name that ended the archive early and dropped the remaining entries
- [perpetualKid/GetText.NET#69](https://github.com/perpetualKid/GetText.NET/pull/69): a repeated MO header field keeps its first value, like GNU gettext, instead of throwing and leaving the whole catalog unloaded
- [phaserjs/phaser#7440](https://github.com/phaserjs/phaser/pull/7440): Tiled GIDs on hexagonal maps have the 120 degree rotation bit cleared, so a rotated tile no longer turns into a huge index that throws on load
- [fallahn/tmxlite#198](https://github.com/fallahn/tmxlite/pull/198): object `points` with extra spaces or a missing y coordinate are skipped like Tiled does, instead of reading through a null pointer or past the end of the list
- [hadashiA/VYaml#210](https://github.com/hadashiA/VYaml/pull/210): inside a flow mapping, an implicit key and its `:` can sit on different lines, as YAML allows, instead of failing with "did not find expected ',' or '}'"
- [fallahn/tmxlite#199](https://github.com/fallahn/tmxlite/pull/199): text objects with `halign="justify"` read as a new `Justify` alignment instead of falling back to left
- [adamhathcock/sharpcompress#1527](https://github.com/adamhathcock/sharpcompress/pull/1527): zip DOS times outside 1980 to 2107 are clamped to that range, instead of wrapping so a 1970 file read back as 2098
- [scriban/scriban#696](https://github.com/scriban/scriban/pull/696): `string.truncatewords` returns text with no more words than the count unchanged, and leading whitespace no longer counts as an empty first word
- [xoofx/SharpYaml#186](https://github.com/xoofx/SharpYaml/pull/186): only a plain `<<` is read as a merge key, so a quoted `'<<'` key binds as text, and a `<<` key is written quoted so it round-trips
- [assimp/assimp#7159](https://github.com/assimp/assimp/pull/7159): `fast_atof` reads integer parts longer than 19 digits, so large fixed-point values such as `100000000000000000000.000000` load as 1e20 instead of wrapping or reading as 0
- [porsager/postgres#1380](https://github.com/porsager/postgres/pull/1380): helpers after an escape string (`E'it\'s'`) or a dollar quoted string that contains a quote find their clause instead of throwing `x.replace is not a function`
- [xoofx/Tomlyn#146](https://github.com/xoofx/Tomlyn/pull/146): a negative integer whose preserved display kind is hex, octal or binary is written as decimal, so the output reads back instead of failing on two's complement digits
- [axuno/SmartFormat#546](https://github.com/axuno/SmartFormat/pull/546): Icelandic (`is`) plurals follow the CLDR `one` rule, so 21, 31, 101 and decimals such as 1.1 use the `one` form instead of only 1
- [xoofx/markdig#986](https://github.com/xoofx/markdig/pull/986): a link reference definition followed by a title that starts on the next line but never closes keeps its url, instead of the whole definition turning into a paragraph
- [yhirose/cpp-httplib#2716](https://github.com/yhirose/cpp-httplib/pull/2716): `If-None-Match` uses the weak comparison RFC 9110 requires, so a tag sent without `W/` still matches the server's weak ETag and gets 304 instead of the whole file again
- [dynamicexpresso/DynamicExpresso#381](https://github.com/dynamicexpresso/DynamicExpresso/pull/381): a non-negative integer literal next to a `uint` or `ulong` operand converts like in C#, so `10ul + 20`, `49ul == 49` and `8u & 34` parse instead of throwing, and `5u + 20` is `uint`
- [dynamicexpresso/DynamicExpresso#382](https://github.com/dynamicexpresso/DynamicExpresso/pull/382): the bitwise operators `&`, `|` and `^` promote integer operands of different sizes like C#, so `5 & 3L` and `(int?)5 & 3L` parse instead of throwing, and `(byte)3 & (byte)5` is `int`
- [libtcod/libtcod#211](https://github.com/libtcod/libtcod/pull/211): the inverse Gaussian random ranges sort reversed bounds first, so a min greater than max no longer clamps every result to one end
- [nissl-lab/npoi#1979](https://github.com/nissl-lab/npoi/pull/1979): FACTDOUBLE returns correct results beyond the `long` range and `#NUM!` above 300 like Excel, instead of overflowing or crashing with a stack overflow on large inputs
- [fallahn/tmxlite#200](https://github.com/fallahn/tmxlite/pull/200): text objects without a `fontfamily` attribute read as `sans-serif`, the Tiled default, instead of an empty string
- [libtcod/libtcod#214](https://github.com/libtcod/libtcod/pull/214): `TCOD_heightmap_get_interpolated_value` no longer reads outside the map on heightmaps one cell wide or tall
- [libtcod/libtcod#213](https://github.com/libtcod/libtcod/pull/213): `TCOD_color_alpha_blend` leaves the destination unchanged when both colors are fully transparent, so rendering a console with a transparent background to an image no longer crashes on an integer division by zero
- [melonjs/melonJS#1942](https://github.com/melonjs/melonJS/pull/1942): Tiled text objects are aligned inside their box like Tiled draws them, so centered, right, middle and bottom text no longer lands on the box edge or above it, and wrapped text wraps at the box width
- [yhirose/cpp-httplib#2725](https://github.com/yhirose/cpp-httplib/pull/2725): a redirect to a network-path `Location` without a port (`//example.com/next`) goes to the scheme's default port, as RFC 3986 says, instead of keeping the port of the original server
- [adams85/acornima#61](https://github.com/adams85/acornima/pull/61): `\b` and `\B` in regexps converted to .NET use the JavaScript word characters, so word boundaries next to `İ` (U+0130) match like they do in JavaScript
- [hadashiA/VYaml#213](https://github.com/hadashiA/VYaml/pull/213): double-quoted scalars accept the YAML 1.2 escapes `\/` and backslash-tab, so JSON-style `"http:\/\/example.com\/"` parses instead of failing with "found unknown escape character"
- [adamhathcock/sharpcompress#1530](https://github.com/adamhathcock/sharpcompress/pull/1530): gzip files written with a local `LastModified`, or with no time set, store the modification time as UTC, so `gzip -lv` no longer shows it hours off
- [melonjs/melonJS#1944](https://github.com/melonjs/melonJS/pull/1944): Tiled text objects from TMX maps are drawn bold or italic when set, since `bold="1"` and `italic="1"` are now read as true
- [libtcod/libtcod#215](https://github.com/libtcod/libtcod/pull/215): a dice string without a `d`, such as `"5"`, no longer crashes the parser by writing through a null pointer, and `TCOD_random_dice_new` no longer reads past the end of the string
- [libtcod/libtcod#216](https://github.com/libtcod/libtcod/pull/216): `TCOD_heightmap_kernel_transform` keeps a cell's value when its kernel weights add up to zero, such as when every neighbor is outside the map, instead of writing NaN
- [libtcod/libtcod#217](https://github.com/libtcod/libtcod/pull/217): BSP recursive splitting no longer forces a vertical split on a node too narrow for one when the width ratio is exceeded, so both partitions keep the minimum width
- [melonjs/melonJS#1952](https://github.com/melonjs/melonJS/pull/1952): semi-transparent Tiled text colors and map background colors, written as `#AARRGGBB`, are read with the right alpha instead of turning fully transparent
- [dynamicexpresso/DynamicExpresso#383](https://github.com/dynamicexpresso/DynamicExpresso/pull/383): `char` operands convert to numbers like in C#, so `'a' + 1`, `'b' - 'a'`, `-'a'` and `'a' == 97` evaluate instead of throwing a `ParseException`
- [dynamicexpresso/DynamicExpresso#385](https://github.com/dynamicexpresso/DynamicExpresso/pull/385): unary `+` promotes `byte`, `short` and `char` operands to `int`, and `-` on a `uint` gives a `long` instead of throwing, like in C#
- [NLog/NLog#6408](https://github.com/NLog/NLog/pull/6408): a `JsonArrayLayout` nested inside another `JsonArrayLayout` is written as a JSON array instead of a quoted, escaped string
- [hadashiA/VYaml#215](https://github.com/hadashiA/VYaml/pull/215): a single pair inside a flow sequence accepts an empty key and a JSON-like key followed directly by `:`, so `[ : v ]` and `[ {JSON: like}:adjacent ]` parse instead of failing
- [melonjs/melonJS#1953](https://github.com/melonjs/melonJS/pull/1953): Tiled object and group layers with opacity 0 stay invisible instead of drawing fully opaque, and TMX groups with `visible="1"` are shown
- [dynamicexpresso/DynamicExpresso#386](https://github.com/dynamicexpresso/DynamicExpresso/pull/386): a lambda body ends after the comma of a multi-dimensional indexer only when the brackets are closed, so `g => g[1, 1]` parses instead of throwing
- [fallahn/tmxlite#201](https://github.com/fallahn/tmxlite/pull/201): a Tiled color property saved without a color (`value=""`) is read as transparent black instead of logging an invalid color error
- [RevenantX/LiteNetLib#629](https://github.com/RevenantX/LiteNetLib/pull/629): NetSerializer writes a null nested-class property or array/list element as a new instance from the registered constructor, so the reader no longer reads every following field from shifted bytes and `Write` no longer throws on a null element
- [mapeditor/rs-tiled#377](https://github.com/mapeditor/rs-tiled/pull/377): a color property saved without a color (`value=""`) is read as opaque black, matching Tiled, instead of failing to load the map
- [Hexagon/croner-rust#106](https://github.com/Hexagon/croner-rust/pull/106): cron descriptions with both day of month and day of week set read "if it is also one of: Monday and Friday" in AND mode, and "on day 1 and 15, and on Friday" instead of an ambiguous "or" in OR mode
- [dynamicexpresso/DynamicExpresso#387](https://github.com/dynamicexpresso/DynamicExpresso/pull/387): a lambda body that creates a generic type, such as `x => new Dictionary<string, int>()`, no longer ends at the comma inside the type arguments, so it parses instead of throwing
- [dynamicexpresso/DynamicExpresso#388](https://github.com/dynamicexpresso/DynamicExpresso/pull/388): array initializer elements convert to the element type like in C#, so `new long[] { 1, 2 }`, `new object[] { 1, "a" }` and `new int?[] { 1, null }` evaluate instead of failing with `Invalid Operation`
- [libtcod/libtcod#218](https://github.com/libtcod/libtcod/pull/218): `TCOD_zip_get_data` and `TCODZip::getData` skip the rest of a stored block when it is longer than the requested size, as documented, so the next read no longer picks up the leftover bytes
- [dynamicexpresso/DynamicExpresso#389](https://github.com/dynamicexpresso/DynamicExpresso/pull/389): enum operands support the C# comparison, `^`, addition and subtraction operators, so `DayOfWeek.Monday < DayOfWeek.Friday` and `DayOfWeek.Monday + 1` evaluate instead of failing with `Invalid Operation`
- [melonjs/melonJS#1960](https://github.com/melonjs/melonJS/pull/1960): Tiled color and file properties left unset (`value=""`) are read as an empty string instead of `true`
- [RevenantX/LiteNetLib#634](https://github.com/RevenantX/LiteNetLib/pull/634): NetSerializer reads a struct field into a new value for each packet, so fields that `Deserialize` skips no longer keep the previous packet's data
- [Hexagon/croner-rust#110](https://github.com/Hexagon/croner-rust/pull/110): Swedish cron descriptions drop the comma before "och" in lists, call W days "vardagen", and drop "den" before an nth weekday
- [nissl-lab/npoi#1981](https://github.com/nissl-lab/npoi/pull/1981): EDATE matches Excel: drops the time of day, uses the 1900 calendar for early serial numbers and returns `#NUM!` for dates out of range instead of -1 or an exception
- [nissl-lab/npoi#1988](https://github.com/nissl-lab/npoi/pull/1988): EOMONTH, WORKDAY, NETWORKDAYS and YEARFRAC match Excel for out-of-range dates and text dates before 1900, returning `#NUM!` or `#VALUE!` instead of wrong dates or an exception, and a holiday listed twice is no longer subtracted twice
- [mapeditor/rs-tiled#378](https://github.com/mapeditor/rs-tiled/pull/378): JSON maps with an image layer that has no image load with no image, instead of failing to parse
- [sveinungf/spreadcheetah#198](https://github.com/sveinungf/spreadcheetah/pull/198): list-value data validation doubles double quotes inside values, so a value like `say "hi"` no longer breaks the dropdown formula
- [yhirose/cpp-httplib#2735](https://github.com/yhirose/cpp-httplib/pull/2735): `WebSocketClient::connect()` with no read timeout set waits for the upgrade response only up to the connection timeout, as documented, instead of blocking until the server closes the socket
- [adamhathcock/sharpcompress#1548](https://github.com/adamhathcock/sharpcompress/pull/1548): `TarWriter` throws when the source stream ends before the entry size it declared, instead of padding short and letting the next entry vanish into the previous one's data
- [melonjs/melonJS#1966](https://github.com/melonjs/melonJS/pull/1966): Tiled gids with the hexagonal 120° rotation flag set have it cleared, so they load the right tile instead of warning about the cell capacity or throwing no matching tileset found
- [xoofx/SharpYaml#194](https://github.com/xoofx/SharpYaml/pull/194): a `char` that would read back as a null or a number, such as `~` or `7`, is written quoted so it round-trips
- [xoofx/Tomlyn#148](https://github.com/xoofx/Tomlyn/pull/148): date-times with more than seven fractional second digits are truncated as the TOML spec says, instead of failing to parse
- [xoofx/markdig#1001](https://github.com/xoofx/markdig/pull/1001): an ordered list marker indented 4 columns no longer opens a sibling item, matching CommonMark
- [scriban/scriban#701](https://github.com/scriban/scriban/pull/701): `string.starts_with` and `string.ends_with` compare ordinally like `string.contains`, so results no longer depend on the machine's culture
- [xoofx/markdig#1012](https://github.com/xoofx/markdig/pull/1012): a tab that starts exactly at the content column of an indented code block inside a quote or list item stays a tab, matching CommonMark
- [scriban/scriban#705](https://github.com/scriban/scriban/pull/705): `string.slice` returns an empty string for a negative length or a start before the string, instead of throwing or keeping characters
- [nissl-lab/npoi#1989](https://github.com/nissl-lab/npoi/pull/1989): `WORKDAY.INTL` accepts a seven-character weekend string such as `"0000011"` and an omitted weekend argument, like Excel, instead of misreading `"0000011"` as weekend number 11, returning `#NUM!` or throwing
- [adamhathcock/sharpcompress#1556](https://github.com/adamhathcock/sharpcompress/pull/1556): tar and zip writers drop only a leading drive letter such as `C:`, so entry names like `logs/12:30.txt` keep their colons and directories instead of becoming `30.txt`
- [adamhathcock/sharpcompress#1557](https://github.com/adamhathcock/sharpcompress/pull/1557): `ZipArchive` opens zip files with data in front of them, such as self-extracting archives, instead of finding no entries or failing to locate the Zip64 header
- [SamboyCoding/Tomlet#68](https://github.com/SamboyCoding/Tomlet/pull/68): a table header on the last line of a file with no trailing newline parses instead of throwing `TomlEndOfFileException`
- [sveinungf/spreadcheetah#199](https://github.com/sveinungf/spreadcheetah/pull/199): text that only looks like an `_xHHHH_` escape is written with `_x005F_`, so Excel shows `file_x0020_name.txt` as entered instead of `file name.txt`
- [zzzprojects/html-agility-pack#614](https://github.com/zzzprojects/html-agility-pack/pull/614): `HtmlEntity.DeEntitize` decodes numeric entities above U+FFFF, so `&#128077;` becomes an emoji instead of staying as written
- [adams85/acornima#63](https://github.com/adams85/acornima/pull/63): `ToJavaScript` drops the parentheses around `import()` in `new` callees and around `let`/`async` at the start of `for` loop heads, so the output no longer parses or means something else
- [dynamicexpresso/DynamicExpresso#392](https://github.com/dynamicexpresso/DynamicExpresso/pull/392): overloads that differ only by optional parameters resolve like C#, so `TimeSpan.FromSeconds(5)` works on .NET 9+ instead of failing as ambiguous
- [dynamicexpresso/DynamicExpresso#391](https://github.com/dynamicexpresso/DynamicExpresso/pull/391): `~` on an enum returns the enum type like C#, so `~DayOfWeek.Monday` is a `DayOfWeek` instead of an `int`

</details>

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

專注在線上遊戲的伺服器端：封包協定、連線同步、遊戲邏輯與營運工具，也做網頁和命令列都能用的 2D 遊戲素材工具。

| 專案 | 說明 |
|---|---|
| [sidescroll-net](https://github.com/vtxe02023274/sidescroll-net) | 橫向捲軸多人連線的權威伺服器：客戶端預測、內插、延遲補償、快照差量與視野裁切（[線上試玩](https://vtxe02023274.github.io/sidescroll-net/)） |
| [pktspec](https://github.com/vtxe02023274/pktspec) | 用一份 YAML 描述遊戲封包，產生 Java、C#、TypeScript、C++ 讀寫程式、Wireshark 外掛與文件 |
| [isotiles](https://github.com/vtxe02023274/isotiles) | 網頁版等角與交錯式地圖編輯器，讀寫 Tiled 地圖（[線上試用](https://vtxe02023274.github.io/isotiles/)） |
| [aseview](https://github.com/vtxe02023274/aseview) | Aseprite 檢視與匯出 sprite sheet、GIF，網頁與命令列都能用（[線上試用](https://vtxe02023274.github.io/aseview/)） |

其他作品：fntview、tiledcheck（說明見上方英文區）。已有 167 個 PR 合併進 Phaser、PixiJS、ImHex、NLog、cpp-httplib 等開源專案。

<div align="center">
<sub>如果有幫到你，歡迎點個星星 · If something here helps you, a star is always appreciated</sub>
</div>
