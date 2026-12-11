# Questionable BINKs

BINK1998-layout images (368 bytes, 7 header DWORDs, 384-bit parameters, version stamp 1998-02-06) with 35 hash bits and 69 signature bits. Every image in the main set uses 28 and 55, so these are kept apart.

Why they are questionable:

- The hash and signature bit lengths are not the BINK1998 family values. All 12 hard gates pass, but the `bit_lengths_are_family_values` report fails on every one of them.
- The same curve and public key appear under several identifiers (`0`, `1` and `2` for one key; `0`, `0x1C7`, `0x7FF` and `0x5C5C5C5C` for the other). `0x5C5C5C5C` is four backslash bytes.
- `000001C7-d46327a5` was found in a file named `MSO.DLL` inside the Platform SDK, not in a licensing component; treat its attribution with care.

They come from Terminal Services licensing components (`lserver.dll`, `lserver.exe`, `lrwizdll.dll`). The likely use is license key packs for the TS License Server rather than product keys, but that is an inference from where they were found, not a verified fact.

| File | Identifier | Key | Media | Products |
|------|------------|-----|------:|----------|
| `00000000-aa682874` | `0x00000000` | `aa682874` | 35 | FabriKam 3.1, Small Business Server 2003 R2, System Center 2016 Technical Preview 5, Visual FoxPro 7.0, Visual Studio.NET, Windows Advanced Server, Windows Essential Business Server 2008, Windows MultiPoint Server 2012, Windows Server 2003, Windows Server 2003 R2, Windows Server 2008, Windows Server 2008 R2, Windows Server 2012 R2, Windows Server 2016, Windows Server 2022, Windows Server Technical Preview, Windows Small Business Server 2008, Windows Small Business Server 2011, Windows Storage Server 2008, Windows Vista |
| `00000000-d46327a5` | `0x00000000` | `d46327a5` | 32 | FabriKam 3.1, Small Business Server 2003 R2, System Center 2016 Technical Preview 5, Visual FoxPro 7.0, Visual Studio.NET, Windows Advanced Server, Windows Essential Business Server 2008, Windows MultiPoint Server 2012, Windows Server 2003, Windows Server 2003 R2, Windows Server 2008, Windows Server 2012 R2, Windows Server 2016, Windows Server 2022, Windows Server Technical Preview, Windows Small Business Server 2008, Windows Storage Server 2008, Windows Vista |
| `00000001-aa682874` | `0x00000001` | `aa682874` | 3 | Windows MultiPoint Server 2012, Windows Server 2008 R2, Windows Small Business Server 2011 |
| `00000002-aa682874` | `0x00000002` | `aa682874` | 3 | Windows Essential Business Server 2008, Windows Server 2008, Windows Small Business Server 2008 |
| `000001C7-d46327a5` | `0x000001C7` | `d46327a5` | 1 | Platform SDK and DDKs |
| `000007FF-d46327a5` | `0x000007FF` | `d46327a5` | 6 | Windows Server 2003, Windows Server 2003 R2, Windows Server 2008 R2, Windows Small Business Server 2011 |
| `5C5C5C5C-d46327a5` | `0x5C5C5C5C` | `d46327a5` | 5 | Windows Essential Business Server 2008, Windows Server 2008, Windows Server 2008 R2, Windows Small Business Server 2008, Windows Small Business Server 2011 |

Sources and records follow the root README's conventions; `binks.csv` has the same columns.
