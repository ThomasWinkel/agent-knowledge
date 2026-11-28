---
title: Visio ShapeSheet values and Windows region settings
description: Read when Visio code builds Shape Data lists (Prop.Format), uses INDEX/LOOKUP/LISTSEP or list formulas, or reads numbers with ResultStr - list separator, decimal symbol, INDEX edge cases.
---

# Visio ShapeSheet values and Windows region settings

The Windows region settings of the user (`HKCU\Control Panel\International`: `sList` list separator, `sDecimal` decimal symbol) change some ShapeSheet results, not all. Measured with Visio Pro 2019 C2R x64, English UI, region de-DE (`;` / `,`) and the same with `,` / `.` (en-US style).

## Lists: always `;`, never `LISTSEP()`

| Formula / cell | `sList = ;` | `sList = ,` |
|---|---|---|
| `Prop.x.Format = "A;B;C"` (Type 1, fixed list) | 3 items A, B, C | 3 items A, B, C |
| `Prop.x.Format = "A,B,C"` | 1 item `A,B,C` | 1 item `A,B,C` |
| `INDEX(1,"A;B;C")` | `B` | `B` |
| `INDEX(1,"A;B;C",LISTSEP())` | `B` | empty |
| `INDEX(1,"A,B,C",LISTSEP())` | empty | `B` |
| `LOOKUP("B","A;B;C")` | 1 | 1 |
| `LISTSEP()` | `;` | `,` |

- The Shape Data window splits `Prop.Format` at `;` in every region.
- `INDEX`/`LOOKUP` without delimiter use `;` in every region.
- `LISTSEP()` returns the region's separator; with a fixed `;` list it **breaks** the formula in regions with another separator. Do not use it for lists stored in the ShapeSheet.
- The selected value (`Prop.x.Value`) is the item text, without separator.
- _Unverified:_ other Visio versions and UI languages.

## Lists in formulas: edge cases

Measured with Visio 2019 C2R x64 (region de-DE):

| Formula | Result |
|---|---|
| `INDEX(0,"S1;X1;A2",";")` / `INDEX(2,...)` | `S1` / `A2` (0-based) |
| `INDEX(3,"S1;X1;A2",";")`, `INDEX(-1,...)` | empty, no error |
| `INDEX(3,"S1;X1;A2",";","none")`, `INDEX(-1,...,"none")` | `none` (4th argument = value when out of range) |
| `INDEX(0,"",";","none")` | empty, not `none`: an empty list holds one empty item |
| `INDEX(1,"S1;;A2",";")` | empty: empty items count |
| `LOOKUP("X1","S1;X1;A2",";")` / `LOOKUP("Q",...)` | `1` / `-1` |
| `LOOKUP("both","Name;Designation;Both")`, `LOOKUP("Ä","a;ä;Ä")` | `2`, `1`: case-insensitive, also for umlauts (first match wins) |
| `LOOKUP("Desig","Name;Designation")`, `LOOKUP("",...)` | `-1`, `-1` (whole items only; `""` finds an empty item) |
| `INDEX(MAX(0,LOOKUP(k,L)),L2,"|")` | item of `L2` at the position of `k` in `L`; unknown `k` -> first item |
| `INDEX(1,"a||b||c","||")` | `b`: the delimiter may have several characters |
| `LEN(L)-LEN(SUBSTITUTE(L,";",""))+1` | item count, but `1` for `L = ""`: wrap in `IF(LEN(L)=0,0,...)` |
| `"+"&SUBSTITUTE("S1;X1",";","+")` | `+S1+X1` (all occurrences without a 4th argument) |
| `SUBSTITUTE("a b a","a","-",2)` / `SUBSTITUTE("aAaA","a","-")` / `SUBSTITUTE("x.n","X.N","-")` | `a b -` / `-A-A` / `x.n` (case-sensitive, no flag for it) |
| `STRSAME("s1","S1")` / `STRSAME("s1","S1",TRUE)` | `FALSE` / `TRUE` (case-sensitive unless the 3rd argument is `TRUE`) |
| `FIND("S2","S1;S2")` / `FIND("Q","S1;S2")`, `FIND("S2","")` | `4` / `#VALUE!` (no hit is an error, not 0) |
| `FIND("s2","S1;S2")` / `FIND("s2","S1;S2",1,TRUE)` | `#VALUE!` / `4` (case-sensitive unless the 4th argument is `TRUE`) |
| `IFERROR(FIND("Q","S1;S2"),0)`, `ISERROR(FIND("Q","S1;S2"))` | `0`, `TRUE`: test a hit with `IFERROR(FIND(...),0)>0` |

- A cell reference typed in any case is stored in Visio's spelling: `user.myname&"!"` written to `FormulaU` (also `Formula`) reads back as `User.myName&"!"` (the row's own spelling), `USER.MYNAME.PROMPT` as `User.myName.Prompt`. Text **inside** a formula string (e.g. a formula text kept in a cell and run by `SETF`) is not touched: `SUBSTITUTE` on such text misses other spellings; normalize the text before storing it. Measured Visio 2019 build 20625 (2026-11).
- Delimiter for lists of formula texts (which contain `;` themselves): a rare printable char such as `␞` (U+241E) or `¦` works and survives save + reopen. Control chars (`CHAR(30)`) work live but are **lost on save** to `.vsdx` (after reopen `INDEX` finds nothing). String constants of 1,000,000 chars in a cell work (written, read back, `INDEX` finds the last item).
- Is code `C` an item of a list of `code description` items `L` (`S1 Cabinet;S2`)? `IFERROR(FIND(";"&C&" ",";"&SUBSTITUTE(L,";"," ;")&" ",1,TRUE),0)>0`: every item starts after `;` and ends before ` `, so `S1` does not match `S10` or a word of a description (codes without spaces and `;`).
- Cut a known head `H` off a list `L`: `IF(STRSAME(L,H),"",IF(STRSAME(LEFT(L,LEN(H)+1),H&";"),MID(L,LEN(H)+2,999),L))`. Compare with `H&";"`, not `H` alone (`S1` must not match `S10;X1`), and handle `L = H` on its own.

## Numbers: `ResultStr` follows the region

`User.x = 12.5` gives `ResultStr(visNoCast)` = `12,5000` (de-DE) and `12.5000` (en-US style). Read numbers with `Result(visNumber)` / `Result("mm")` / `ResultIU`, write them with `FormulaU` and `ToString(CultureInfo.InvariantCulture)`.

## Text from a list into a number or color cell

A formula like `LineWeight = INDEX(i,TheDoc!User.Weights)` puts text into a number cell; Visio parses it in the **region** syntax. Measured with Visio 2019 C2R x64, English UI, region `,`/`;` and `.`/`,`:

| List item (text) | Target | `,` decimal, `;` list | `.` decimal, `,` list |
|---|---|---|---|
| `1.5 pt`, `1.5pt`, `1.5` (then `*1pt`) | `LineWeight` | 1.5 pt | 1.5 pt |
| `1,5 pt`, `1,5` (then `*1pt`) | `LineWeight` | 1.5 pt | `#VALUE!` (Error 47) |
| `4` | `LineColor` | color 4 | color 4 |
| `RGB(0,112,192)` | `LineColor` | 0 (black, no error) | `RGB(0, 112, 192)` |
| `#0070C0` | `LineColor` | 0 | 0 |
| `2` / `4` | `LinePattern` / `EndArrow` | 2 / 4 | 2 / 4 |

- Store numbers with `.` in the lists (write them with `InvariantCulture`).
- Colors region-proof: keep `R,G,B` triplets in a `;` list and split with an explicit delimiter: `RGB(INDEX(0,INDEX(i,L),","),INDEX(1,INDEX(i,L),","),INDEX(2,INDEX(i,L),","))` worked in both regions.
- Also working (region `,`/`;`, Visio 2019 build 20625): `SUBSTITUTE(INDEX(i,"RGB(0,0,0);RGB(64,64,64)"),",",LISTSEP())` (the text gets the region's separator before Visio parses it); three lists of numbers `RGB(INDEX(i,Lr)*1,INDEX(i,Lg)*1,INDEX(i,Lb)*1)`. An index out of range (`LOOKUP` = -1) gives an empty item: the `*1` form turns it into `#VALUE!` (Error 47), the `SUBSTITUTE` form into color 0; use `MAX(0,LOOKUP(...))` or INDEX's 4th argument for a default.
- The cells follow a list edit live and keep it after save + reopen.
- `EVALTEXT(x)` evaluates a shape's text, not a string: `EVALTEXT("1.5 pt")`-style use gave 0.

## Test recipe

- Change the separators with `SetLocaleInfo(LOCALE_USER_DEFAULT, LOCALE_SLIST / LOCALE_SDECIMAL, ...)` plus a `WM_SETTINGCHANGE "intl"` broadcast (not a raw registry write), back them up first, restart Visio, restore afterwards.
- No API lists the items of a Shape Data list. UI route: show the Shape Data window (`ActiveWindow.Windows.ItemFromID(1658).Visible = true`), get its owner-drawn `ListBox` (no UIA children) by UI Automation, click the right part of a row (`LB_GETITEMRECT`), then a new `REComboBox20W` window appears; read it with `CB_GETCOUNT` / `CB_GETLBTEXT`. Escape ends the edit.
