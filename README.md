# BINKs

Extracted BINK (product-key public key) records, one per BINK id, in two layouts: BINK1998 and BINK2002.

## Layout

```
binks.csv      one row per BINK, every field in one table
bins/XX.bin    raw BINK image as read from the source
json/XX.json   structured record: fields, interpretation, validation, sources
txt/XX.txt     human-readable report of the same record
questionable/  BINK1998-layout images with non-standard hash/signature bits, same layout
```

`XX` is the BINK id as two uppercase hex digits (`00`–`89`). The same id names the file in all three folders and the `id` column in `binks.csv`. Ids are not contiguous; 97 are present.

## Families

| Family   | Ids       | Count | Image bytes | `sizeof(BINKEY)` | Header DWORDs | Parameter bits | Hash / sig bits | Auth / PID bits | Version stamp |
|----------|-----------|-------|-------------|------------------|---------------|----------------|-----------------|-----------------|---------------|
| BINK1998 | `00`–`33` | 41    | 368         | 364              | 7             | 384            | 28 / 55         | —               | 1998-02-06    |
| BINK2002 | `40`–`89` | 56    | 488         | 484              | 9             | 512            | 31 / 62         | 10 / 20         | 2002-04-20    |

BINK1998 is the 98/ME/NT/2000/XP x86 key format; BINK2002 is the Server 2003 / XP x64 format. Every curve has the form y² = x³ + x (mod p), with j-invariant 1728.

## Summary

One row per BINK. Media counts the installation files in `sources`; Products names the product families those files belong to. See [Sources](#sources) for the full lists.

| ID_HEX | ID_DECIMAL | Layout | Checksum Passed | Media | Products |
|--------|-----------:|--------|-----------------|-----:|----------|
| 00 | 0 | BINK1998 | Yes | 58 | 2006-05 MSDN Library May, 2006-08 MSDN Library August, 2007-04 MSDN Library April, BizTalk Server 2006, BizTalk Server 2006 R2, BizTalk Server Accelerators and Adapters, Dynamics AX 4.0, Exchange Server 2007, Expression 1, Expression 2 + 20 more |
| 01 | 1 | BINK1998 | Yes | 52 | 2006-05 MSDN Library May, 2006-08 MSDN Library August, 2007-04 MSDN Library April, BizTalk Server 2006, BizTalk Server 2006 R2, BizTalk Server Accelerators and Adapters, Dynamics AX 4.0, Exchange Server 2007, Expression 1, Expression 2 + 19 more |
| 02 | 2 | BINK1998 | Yes | 0 | — |
| 03 | 3 | BINK1998 | Yes | 1 | Windows Services for UNIX 1.0 |
| 04 | 4 | BINK1998 | Yes | 2 | Visual FoxPro 7.0, Visual Studio.NET |
| 05 | 5 | BINK1998 | Yes | 2 | Visual FoxPro 7.0, Visual Studio.NET |
| 06 | 6 | BINK1998 | Yes | 7 | ISA Server 2004, Visual FoxPro 7.0, Visual FoxPro 8.0, Windows Services for UNIX 1.0, Windows Services for UNIX 2.0, eMbedded Visual C++ 4.0 |
| 07 | 7 | BINK1998 | Yes | 6 | ISA Server 2004, Visual FoxPro 7.0, Visual FoxPro 8.0, Windows Services for UNIX 2.0, eMbedded Visual C++ 4.0 |
| 08 | 8 | BINK1998 | Yes | 177 | 2005-07 MSDN Library July, 2006-01 MSDN Library January, Antigen, AutoRoute 2010, AutoRoute 2011, AutoRoute 2013, BizTalk Server 2006, BizTalk Server 2006 R2, BizTalk Server 2009, BizTalk Server 2010 + 62 more |
| 09 | 9 | BINK1998 | Yes | 172 | 2005-07 MSDN Library July, 2006-01 MSDN Library January, Antigen, AutoRoute 2010, AutoRoute 2011, AutoRoute 2013, BizTalk Server 2006, BizTalk Server 2006 R2, BizTalk Server 2009, BizTalk Server 2010 + 61 more |
| 0A | 10 | BINK1998 | Yes | 300 | 2005-07 MSDN Library July, BizTalk Server 2002, BizTalk Server 2004, BizTalk Server Accelerators and Adapters, Data Analyzer 2002, Dynamics AX 4.0, Dynamics CRM 2011, Dynamics CRM 2015, Dynamics CRM 3.0, Dynamics CRM 4.0 + 53 more |
| 0B | 11 | BINK1998 | Yes | 13 | 2005-07 MSDN Library July, Data Analyzer 2002, Dynamics GP 7.5, MapPoint 2004, MapPoint 2006, Office XP, Project 2002, Small Business Server 2003 R2, Visual FoxPro 7.0, Visual Studio.NET + 1 more |
| 0C | 12 | BINK1998 | Yes | 41 | FabriKam 3.1, Office Communicator 2005, Office Communicator 2007, Small Business Server 2003 R2, System Center 2016 Technical Preview 5, Windows Advanced Server, Windows Embedded POSReady, Windows Embedded Standard, Windows Essential Business Server 2008, Windows MultiPoint Server 2012 + 14 more |
| 0D | 13 | BINK1998 | Yes | 15 | POSReady, Office Communicator 2005, Office Communicator 2007, Small Business Server 2003 R2, Visual Studio.NET, Windows CE .NET Platform Builder 4.1, Windows CE .NET Platform Builder 4.2, Windows Embedded POSReady, Windows Embedded Standard, Windows XP + 1 more |
| 0E | 14 | BINK1998 | Yes | 40 | Commerce Server 2002, Content Management Server, FabriKam 3.1, System Center 2016 Technical Preview 5, Windows Essential Business Server 2008, Windows MultiPoint Server 2012, Windows Server 2003, Windows Server 2003 R2, Windows Server 2008, Windows Server 2008 R2 + 8 more |
| 0F | 15 | BINK1998 | Yes | 7 | Commerce Server 2002, Content Management Server |
| 10 | 16 | BINK1998 | Yes | 2 | PassPort Manager, Passport SDK and DDKs |
| 12 | 18 | BINK1998 | Yes | 0 | — |
| 13 | 19 | BINK1998 | Yes | 287 | BizTalk Server 2002, BizTalk Server 2004, BizTalk Server Accelerators and Adapters, Dynamics AX 4.0, Dynamics CRM 2011, Dynamics CRM 2015, Dynamics CRM 3.0, Dynamics CRM 4.0, Dynamics NAV 2009 R2, Dynamics NAV 2016 + 43 more |
| 18 | 24 | BINK1998 | Yes | 4 | Expression 1, Expression 2, Virtual PC for Mac 7.0 |
| 19 | 25 | BINK1998 | Yes | 4 | Expression 1, Expression 2, Virtual PC for Mac 7.0 |
| 1C | 28 | BINK1998 | Yes | 0 | — |
| 1D | 29 | BINK1998 | Yes | 0 | — |
| 20 | 32 | BINK1998 | Yes | 48 | 2005-07 MSDN Library July, BizTalk Server 2004, Commerce Server 2002, Dynamics CRM 3.0, FabriKam 3.1, Office (combined ISOs), Office XP, Platform SDK and DDKs, Project 2002, Publisher 2002 + 13 more |
| 21 | 33 | BINK1998 | Yes | 48 | 2005-07 MSDN Library July, BizTalk Server 2004, Commerce Server 2002, Dynamics CRM 3.0, FabriKam 3.1, Office (combined ISOs), Office XP, Platform SDK and DDKs, Project 2002, Publisher 2002 + 13 more |
| 22 | 34 | BINK1998 | Yes | 47 | 2005-07 MSDN Library July, BizTalk Server 2004, Commerce Server 2002, Dynamics CRM 3.0, FabriKam 3.1, Office (combined ISOs), Office XP, Platform SDK and DDKs, Project 2002, Publisher 2002 + 12 more |
| 23 | 35 | BINK1998 | Yes | 47 | 2005-07 MSDN Library July, BizTalk Server 2004, Commerce Server 2002, Dynamics CRM 3.0, FabriKam 3.1, Office (combined ISOs), Office XP, Platform SDK and DDKs, Project 2002, Publisher 2002 + 12 more |
| 24 | 36 | BINK1998 | Yes | 52 | 2005-07 MSDN Library July, BizTalk Server 2004, Dynamics CRM 3.0, FabriKam 3.1, Office (combined ISOs), Office XP, Platform SDK and DDKs, Project 2002, Publisher 2002, SQL Server 2000 + 12 more |
| 25 | 37 | BINK1998 | Yes | 52 | 2005-07 MSDN Library July, BizTalk Server 2004, Dynamics CRM 3.0, FabriKam 3.1, Office (combined ISOs), Office XP, Platform SDK and DDKs, Project 2002, Publisher 2002, SQL Server 2000 + 12 more |
| 28 | 40 | BINK1998 | Yes | 15 | Content Management Server, Small Business Server 2003 R2, Windows Embedded Standard, Windows Virtual PC, Windows XP, Windows XP Embedded |
| 29 | 41 | BINK1998 | Yes | 15 | Content Management Server, Small Business Server 2003 R2, Windows Embedded Standard, Windows Virtual PC, Windows XP, Windows XP Embedded |
| 2A | 42 | BINK1998 | Yes | 13 | Small Business Server 2003 R2, Windows XP |
| 2B | 43 | BINK1998 | Yes | 13 | Small Business Server 2003 R2, Windows XP |
| 2C | 44 | BINK1998 | Yes | 24 | Small Business Server 2003 R2, Windows Embedded Standard, Windows Virtual PC, Windows XP, Windows XP Embedded |
| 2D | 45 | BINK1998 | Yes | 24 | Small Business Server 2003 R2, Windows Embedded Standard, Windows Virtual PC, Windows XP, Windows XP Embedded |
| 2E | 46 | BINK1998 | Yes | 18 | Small Business Server 2003 R2, Windows Embedded Standard, Windows XP, Windows XP Embedded |
| 2F | 47 | BINK1998 | Yes | 16 | Small Business Server 2003 R2, Windows Embedded Standard, Windows XP, Windows XP Embedded |
| 30 | 48 | BINK1998 | Yes | 2 | Windows XP |
| 31 | 49 | BINK1998 | Yes | 2 | Windows XP |
| 32 | 50 | BINK1998 | Yes | 2 | Windows XP |
| 33 | 51 | BINK1998 | Yes | 2 | Windows XP |
| 40 | 64 | BINK2002 | Yes | 1 | Windows Advanced Server |
| 41 | 65 | BINK2002 | Yes | 1 | Windows Advanced Server |
| 42 | 66 | BINK2002 | Yes | 0 | — |
| 43 | 67 | BINK2002 | Yes | 0 | — |
| 44 | 68 | BINK2002 | Yes | 0 | — |
| 45 | 69 | BINK2002 | Yes | 0 | — |
| 46 | 70 | BINK2002 | Yes | 0 | — |
| 47 | 71 | BINK2002 | Yes | 0 | — |
| 50 | 80 | BINK2002 | Yes | 0 | — |
| 51 | 81 | BINK2002 | Yes | 0 | — |
| 52 | 82 | BINK2002 | Yes | 79 | Application Virtualization, Connected Services Framework, Desktop Optimization Pack, Dynamics CRM 3.0, Dynamics Point of Sale 2009, Office (combined ISOs), Office Accounting, Outlook 2003, Point of Sale 1.0, SQL Server 2005 + 11 more |
| 53 | 83 | BINK2002 | Yes | 79 | Application Virtualization, Connected Services Framework, Desktop Optimization Pack, Dynamics CRM 3.0, Dynamics Point of Sale 2009, Office (combined ISOs), Office Accounting, Outlook 2003, Point of Sale 1.0, SQL Server 2005 + 11 more |
| 54 | 84 | BINK2002 | Yes | 36 | FabriKam 3.1, Small Business Server 2003 R2, Windows Home Server, Windows Server 2003, Windows Server 2003 R2, Windows XP |
| 55 | 85 | BINK2002 | Yes | 36 | FabriKam 3.1, Small Business Server 2003 R2, Windows Home Server, Windows Server 2003, Windows Server 2003 R2, Windows XP |
| 56 | 86 | BINK2002 | Yes | 19 | Windows Home Server, Windows Server 2003, Windows Server 2003 R2 |
| 57 | 87 | BINK2002 | Yes | 19 | Windows Home Server, Windows Server 2003, Windows Server 2003 R2 |
| 58 | 88 | BINK2002 | Yes | 23 | Small Business Server 2003 R2, Windows Home Server, Windows Server 2003, Windows Server 2003 R2 |
| 59 | 89 | BINK2002 | Yes | 23 | Small Business Server 2003 R2, Windows Home Server, Windows Server 2003, Windows Server 2003 R2 |
| 5A | 90 | BINK2002 | Yes | 28 | Windows Home Server, Windows Server 2003, Windows Server 2003 R2 |
| 5B | 91 | BINK2002 | Yes | 28 | Windows Home Server, Windows Server 2003, Windows Server 2003 R2 |
| 64 | 100 | BINK2002 | Yes | 14 | Windows Server 2003, Windows Server 2003 R2, Windows XP |
| 65 | 101 | BINK2002 | Yes | 14 | Windows Server 2003, Windows Server 2003 R2, Windows XP |
| 66 | 102 | BINK2002 | Yes | 4 | Windows Server 2003, Windows XP |
| 67 | 103 | BINK2002 | Yes | 4 | Windows Server 2003, Windows XP |
| 68 | 104 | BINK2002 | Yes | 9 | Windows Server 2003, Windows Server 2003 R2 |
| 69 | 105 | BINK2002 | Yes | 9 | Windows Server 2003, Windows Server 2003 R2 |
| 6A | 106 | BINK2002 | Yes | 8 | Windows Server 2003, Windows Server 2003 R2, Windows XP |
| 6B | 107 | BINK2002 | Yes | 8 | Windows Server 2003, Windows Server 2003 R2, Windows XP |
| 6C | 108 | BINK2002 | Yes | 9 | Windows Server 2003, Windows Server 2003 R2 |
| 6D | 109 | BINK2002 | Yes | 9 | Windows Server 2003, Windows Server 2003 R2 |
| 6E | 110 | BINK2002 | Yes | 112 | 2005-07 MSDN Library July, Access 2003, Access 2007, Access 2010, Access Developer Extensions 2003, Dynamics GP 10.0, Dynamics GP 2010, Dynamics GP 2013, Dynamics GP 9.0, Expression 1 + 49 more |
| 6F | 111 | BINK2002 | Yes | 112 | 2005-07 MSDN Library July, Access 2003, Access 2007, Access 2010, Access Developer Extensions 2003, Dynamics GP 10.0, Dynamics GP 2010, Dynamics GP 2013, Dynamics GP 9.0, Expression 1 + 49 more |
| 70 | 112 | BINK2002 | Yes | 98 | Access 2003, Access 2007, Access 2010, Access Developer Extensions 2003, Dynamics GP 10.0, Dynamics GP 2010, Dynamics GP 2013, Dynamics GP 9.0, Expression 1, Expression 2 + 46 more |
| 71 | 113 | BINK2002 | Yes | 98 | Access 2003, Access 2007, Access 2010, Access Developer Extensions 2003, Dynamics GP 10.0, Dynamics GP 2010, Dynamics GP 2013, Dynamics GP 9.0, Expression 1, Expression 2 + 46 more |
| 72 | 114 | BINK2002 | Yes | 101 | Access 2003, Access 2007, Access 2010, Access Developer Extensions 2003, Dynamics GP 10.0, Dynamics GP 2010, Dynamics GP 2013, Dynamics GP 9.0, Expression 1, Expression 2 + 46 more |
| 73 | 115 | BINK2002 | Yes | 101 | Access 2003, Access 2007, Access 2010, Access Developer Extensions 2003, Dynamics GP 10.0, Dynamics GP 2010, Dynamics GP 2013, Dynamics GP 9.0, Expression 1, Expression 2 + 46 more |
| 74 | 116 | BINK2002 | Yes | 142 | Access 2003, Access 2007, Access 2010, Access Developer Extensions 2003, Dynamics GP 10.0, Dynamics GP 2010, Dynamics GP 2013, Dynamics GP 9.0, Expression 1, Expression 2 + 56 more |
| 75 | 117 | BINK2002 | Yes | 142 | Access 2003, Access 2007, Access 2010, Access Developer Extensions 2003, Dynamics GP 10.0, Dynamics GP 2010, Dynamics GP 2013, Dynamics GP 9.0, Expression 1, Expression 2 + 56 more |
| 76 | 118 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 77 | 119 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 78 | 120 | BINK2002 | Yes | 75 | Desktop Optimization Pack, Exchange Server 2007, Forefront Identity Manager 2010, Forefront Identity Manager 2010 R2, Forefront Security for Exchange Server, Forefront Security for SharePoint, Forefront Security, Office Communications Server, Forefront Threat Management Gateway 2010, ISA Server 2006, Identity Lifecycle Manager 2007 + 14 more |
| 79 | 121 | BINK2002 | Yes | 75 | Desktop Optimization Pack, Exchange Server 2007, Forefront Identity Manager 2010, Forefront Identity Manager 2010 R2, Forefront Security for Exchange Server, Forefront Security for SharePoint, Forefront Security, Office Communications Server, Forefront Threat Management Gateway 2010, ISA Server 2006, Identity Lifecycle Manager 2007 + 14 more |
| 7C | 124 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 7D | 125 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 7E | 126 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 7F | 127 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 80 | 128 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 81 | 129 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 82 | 130 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 83 | 131 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 84 | 132 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 85 | 133 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 86 | 134 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 87 | 135 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 88 | 136 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |
| 89 | 137 | BINK2002 | Yes | 95 | Access 2007, Access 2010, Expression 1, Expression 2, Forefront Endpoint Protection 2010, Groove 2007, Groove Server 2007, InfoPath 2007, InfoPath 2010, MapPoint 2009 + 31 more |

## Record contents

`bins/XX.bin` is the BINK image exactly as extracted: little-endian DWORDs. The header holds the identifier, `sizeof(BINKEY)`, header DWORD count, checksum, version, key DWORD count, hash bits, signature bits and, on BINK2002 only, auth bits and PID bits. Seven curve parameters follow: p, a, b, Gx, Gy, Kx, Ky.

`json/XX.json` has three top-level sections:

- `extraction`: `id`, `sources`, `image_bytes`, and `fields`, which gives each header value and curve parameter with its offset, category, `dec` and `hex`.
- `interpretation`: layout, family, parameter bits, version date, field size and p mod 4, curve equation, j-invariant and class, and key payload bit budget. These are derived from the image alone.
- `validation`: `gates` (hard checks; a single failure rejects the image), `reports` (soft checks, which never reject), and the overall `verdict`.

`txt/XX.txt` renders the same data as a report: the header table, the curve parameters in hex and decimal, the interpretation, the gate and report results, and the sources.

`binks.csv` flattens the header fields, curve parameters (decimal and `_hex`), family, version date (`created`), sources, and validation summary (`gates_passed`, `reports_failed`) into one row per BINK, sorted by `id`. Fields that do not apply to a family are written as `null`.

## Sources

A BINK's sources are the installation media it was found on: 865 distinct files across 85 BINKs. Only the file name is recorded, never the path inside it. Most are disc images (`.iso`, `.img`); BINKs that also ship in standalone installer downloads (`.exe`, `.msi`, `.zip`, ...) list those names the same way. Each BINK lists them sorted with no repeats.

A large MSDN installation-media archive (2,560 disc images and installer downloads). Every container layer was unpacked (ISO/UDF, CAB, MSI/MSP, WIM and its compressed component store, VHD/VHDX, InstallShield, Inno, Wise, SFX archives, help files, ...), and each BINK found was matched to these records byte for byte.

The same list appears in three places:

| Where | Field | Format |
|-------|-------|--------|
| `json/XX.json` | `extraction.sources` | JSON array |
| `txt/XX.txt` | `sources (N) :` block at the end | numbered list |
| `binks.csv` | `sources` column | names joined with ` \| ` |

12 BINKs have no sources (`—` in the [Summary](#summary)).

## Questionable

`questionable/` holds 7 BINK1998-layout images that are not part of the main set. They pass every hard validation gate, but carry 35 hash bits and 69 signature bits where every BINK1998 image has 28 and 55 (the `bit_lengths_are_family_values` report fails). They were found in Terminal Services licensing components (`lserver.dll`, `lserver.exe`, `lrwizdll.dll`) on Windows Server 2003 to 2022 media.

Only two distinct keys are involved: each appears under several identifiers with identical curve and key parameters. Files are named `<identifier>-<key>`, where `<key>` is the first 8 hex digits of the SHA-1 of the seven curve and key parameters. The folder uses the same layout as the root (`bins/`, `json/`, `txt/`, `binks.csv`); see `questionable/README.md`.

## License

[The Unlicense](LICENSE): public domain, do whatever you want. This covers the compilation, the formatting and the documentation in this repo. It cannot grant rights to the underlying key material, which was extracted from Microsoft software.
