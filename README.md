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

The source lists were extended in December 2026 by a recursive scan of a large MSDN installation-media archive (2,560 disc images and installer downloads). Every container layer was unpacked (ISO/UDF, CAB, MSI/MSP, WIM and its compressed component store, VHD/VHDX, InstallShield, Inno, Wise, SFX archives, help files, ...), and each BINK found was matched to these records byte for byte. No image changed; only `sources` and the Products column were updated.

The same list appears in three places:

| Where | Field | Format |
|-------|-------|--------|
| `json/XX.json` | `extraction.sources` | JSON array |
| `txt/XX.txt` | `sources (N) :` block at the end | numbered list |
| `binks.csv` | `sources` column | names joined with ` \| ` |

12 BINKs have no sources (`—` in the [Summary](#summary)). They were only extracted from standalone files, such as PIDGEN DLLs, and were not found on any installation medium scanned: `02`, `12`, `1C`–`1D`, `42`–`47`, `50`–`51`.

The two tables below give the media data in both directions. The Products column in the [Summary](#summary) groups these names by product family.

### By medium (865)

| Medium | BINK ids |
|--------|----------|
| `Office_2003.iso` | 09, 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `Office_2007.iso` | 08, 09, 52, 53, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `Office_2010.iso` | 08, 09 |
| `Office_XP.iso` | 20, 21, 22, 23, 24, 25 |
| `POSREADY.iso` | 0D |
| `cht_vs.net_2003_ent_full.exe` | 08, 09, 0A, 0B, 24, 25 |
| `cs2002-sp3-enu.exe` | 20, 21, 22, 23 |
| `en-au_microsoft_dynamics_nav_2016_x64_7049901.zip` | 0A, 13 |
| `en-uk_accounting_professional_2009_x86_336389.exe` | 08, 09, 52, 53 |
| `en-uk_office_accounting_professional_2008_x86_cd_x14-32769.iso` | 08, 09, 52, 53 |
| `en-us_office_accounting_professional_2008_x86_cd_x14-32771.iso` | 08, 09, 52, 53 |
| `en-us_office_accounting_professional_2009_x86_110458.exe` | 08, 09, 52, 53 |
| `en-us_windows_server_2022_updated_oct_2026_x64_dvd_3fc7f935.iso` | 0C, 0E |
| `en_2007_microsoft_office_suite_service_pack_2_x86.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_2007_office_servers_service_pack_2_x64.exe` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_2007_office_servers_service_pack_2_x86.exe` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_access_2003.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_access_2010_x86_x64_dvd_514921.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_antigen_for_exchange_with_antigen_spam_manager_with_service_pack_1_x86_cd_x13-94569.iso` | 08, 09 |
| `en_antigen_for_exchange_with_antigen_spam_manager_with_sp2_x86_dvd_x15-68187.iso` | 08, 09 |
| `en_antigen_for_smtp_gateways_with_antigen_spam_manager_with_service_pack_1_x86_cd_x13-94574.iso` | 08, 09 |
| `en_antigen_for_smtp_gateways_with_antigen_spam_manager_with_sp2_x86_dvd_x15-68191.iso` | 08, 09 |
| `en_autoroute_2010_x86_x64_dvd_x16-22637.iso` | 08, 09 |
| `en_autoroute_2011_x86_x64_dvd_710796.iso` | 08, 09 |
| `en_ax_4.0_service_pack_1_dvd_x13-83916.iso` | 00, 01, 08, 09, 0A, 13 |
| `en_bcm_sba_sp1.exe` | 52, 53 |
| `en_bcm_update_and_sba_sp2.exe` | 52, 53 |
| `en_bcm_update_and_sba_sp3.exe` | 52, 53 |
| `en_biz_hipaa.exe` | 0A, 13 |
| `en_biz_hipaa_2.0.exe` | 0A, 13 |
| `en_biz_hipaa_3.0.iso` | 08, 09 |
| `en_biz_hl7_1.0.iso` | 08, 09 |
| `en_biztalk2000_acc_dev_ed_suppliers.exe` | 00, 01 |
| `en_biztalk2002_dev.exe` | 0A, 13 |
| `en_biztalk2004.iso` | 0A, 13, 20, 21, 22, 23, 24, 25 |
| `en_biztalk_2006_adapters_for_host_systems_x12-95070.iso` | 08, 09 |
| `en_biztalk_accel_rosettanet_ent_11.exe` | 0A, 13 |
| `en_biztalk_accelerator_for_rosettanet_ent.exe` | 0A, 13 |
| `en_biztalk_accelerator_for_rosettanet_ent_2.0.exe` | 0A, 13 |
| `en_biztalk_accelerator_for_rosettanet_ent_3.0.iso` | 08, 09 |
| `en_biztalk_accelerator_for_rosettanet_std_3.0.iso` | 08, 09 |
| `en_biztalk_accelerator_for_suppliers_sr-1.exe` | 00, 01 |
| `en_biztalk_accelerator_swift_2.1_ent.iso` | 08, 09 |
| `en_biztalk_accelerator_swift_2.1_std.iso` | 08, 09 |
| `en_biztalk_adapter_mqseries_1.0.exe` | 00, 01 |
| `en_biztalk_adapter_sap_1.exe` | 00, 01 |
| `en_biztalk_adapter_sap_2.iso` | 00, 01 |
| `en_biztalk_adaptor_msmqv2.0.exe` | 08, 09 |
| `en_biztalk_financial_services.exe` | 0A, 13 |
| `en_biztalk_financial_services_1.0_sr1_ent.exe` | 0A, 13 |
| `en_biztalk_server_2004_ent.iso` | 0A, 13 |
| `en_biztalk_server_2004_partner.iso` | 0A, 13 |
| `en_biztalk_server_2004_std.iso` | 0A, 13 |
| `en_biztalk_server_2006_accel_hipaa_ent_33.iso` | 08, 09 |
| `en_biztalk_server_2006_accel_hipaa_sta_33.iso` | 08, 09 |
| `en_biztalk_server_2006_accel_hl7_ent_13.iso` | 08, 09 |
| `en_biztalk_server_2006_accel_hl7_sta_13.iso` | 08, 09 |
| `en_biztalk_server_2006_accel_rosettanet_ent_33.iso` | 08, 09 |
| `en_biztalk_server_2006_accel_rosettanet_sta_33.iso` | 08, 09 |
| `en_biztalk_server_2006_accel_swift_ent_23.iso` | 08, 09 |
| `en_biztalk_server_2006_accel_swift_sta_23.iso` | 08, 09 |
| `en_biztalk_server_2006_adapters_enterprise.iso` | 00, 01 |
| `en_biztalk_server_2006_dev.iso` | 08, 09 |
| `en_biztalk_server_2006_ent.iso` | 08, 09 |
| `en_biztalk_server_2006_r2_accelerators_x86_cd_x13-87458.iso` | 08, 09 |
| `en_biztalk_server_2006_r2_adapters_for_host_systems_x86_cd_x13-87460.iso` | 08, 09 |
| `en_biztalk_server_2006_r2_branch_edition_x86_x64_dvd_x13-87384.iso` | 08, 09 |
| `en_biztalk_server_2006_r2_developer_x86_x64_dvd_x14-00846.iso` | 08, 09 |
| `en_biztalk_server_2006_r2_enterprise_edition_x86_x64_dvd_x13-87336.iso` | 08, 09 |
| `en_biztalk_server_2006_r2_line_of_business_adapters_x86_cd_x13-87459.iso` | 00, 01 |
| `en_biztalk_server_2006_r2_standard_edition_x86_x64_dvd_x13-86999.iso` | 08, 09 |
| `en_biztalk_server_2006_sta.iso` | 08, 09 |
| `en_biztalk_server_2009_accelerators_enterprise_edition_x86_and_x64_cd_x15-48264.iso` | 08, 09 |
| `en_biztalk_server_2009_accelerators_standard_edition_x86_and_x64_cd_x15-48725.iso` | 08, 09 |
| `en_biztalk_server_2009_adapters_for_host_systems_2_0_developer_edition_x86_and_x64_cd_x15-46940.iso` | 08, 09 |
| `en_biztalk_server_2009_adapters_for_host_systems_2_0_enterprise_edition_x86_and_x64_cd_x15-48262.iso` | 08, 09 |
| `en_biztalk_server_2009_branch_edition_x86_and_x64_dvd_x15-46791.iso` | 08, 09 |
| `en_biztalk_server_2009_developer_edition_x86_and_x64_dvd_x15-46936.iso` | 08, 09 |
| `en_biztalk_server_2009_enterprise_edition_x86_and_x64_dvd_x15-46665.iso` | 08, 09 |
| `en_biztalk_server_2009_line_of_business_adapters_x86_and_x64_cd_x15-48266_.iso` | 00, 01 |
| `en_biztalk_server_2009_standard_edition_x86_and_x64_dvd_x15-48720.iso` | 08, 09 |
| `en_biztalk_server_2010_branch_edition_x86_x64_dvd_567456.iso` | 08, 09 |
| `en_biztalk_server_2010_developer_edition_x86_x64.exe` | 08, 09 |
| `en_biztalk_server_2010_enterprise_edition_x86_x64_dvd_567456.iso` | 08, 09 |
| `en_biztalk_server_2010_rfid_enterprise_x86_x64_dvd_567456.iso` | 08, 09 |
| `en_biztalk_server_2010_standard_edition_x86_x64_dvd_567456.iso` | 08, 09 |
| `en_biztalk_server_2013_branch_edition_x86_x64_dvd_3195515.iso` | 08, 09 |
| `en_biztalk_server_2013_developer_edition_x86_x64_dvd_3192107.iso` | 08, 09 |
| `en_biztalk_server_2013_enterprise_edition_x86_x64_dvd_3195244.iso` | 08, 09 |
| `en_biztalk_server_2013_r2_branch_edition_x86_and_x64_dvd_4434625.iso` | 08, 09 |
| `en_biztalk_server_2013_r2_developer_edition_x86_and_x64_dvd_4445857.iso` | 08, 09 |
| `en_biztalk_server_2013_r2_enterprise_edition_x86_and_x64_dvd_4434625.iso` | 08, 09 |
| `en_biztalk_server_2013_r2_standard_edition_x86_and_x64_dvd_4434625.iso` | 08, 09 |
| `en_biztalk_server_2013_standard_edition_x86_x64_dvd_3195899.iso` | 08, 09 |
| `en_biztalk_server_2016_branch_x64_dvd_9492855.iso` | 08, 09 |
| `en_biztalk_server_2016_developer_x64_dvd_9520931.iso` | 08, 09 |
| `en_biztalk_server_2016_enterprise_x64_dvd_9492854.iso` | 08, 09 |
| `en_biztalk_server_2016_standard_x64_dvd_9503266.iso` | 08, 09 |
| `en_biztalk_server_rfid_2009_x86_and_x64_cd_x15-51643.iso` | 08, 09 |
| `en_biztalk_swift_2.0.iso` | 08, 09 |
| `en_business_contact_manager_for_outlook_2010_x64_508767.exe` | 08, 09 |
| `en_business_contact_manager_for_outlook_2010_x86_508766.exe` | 08, 09 |
| `en_business_contact_manager_for_outlook_2010_x86_x64_dvd_508772.iso` | 08, 09 |
| `en_business_portal_for_ms_dynamics_gp_10_cd_x13-57868.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_cms2002.exe` | 0E, 0F |
| `en_cms_2002_stand_with_sp1a.iso` | 08, 09 |
| `en_commerce_server_2002_enterprise.iso` | 0E, 0F, 20, 21, 22, 23 |
| `en_commerce_server_2002_std.iso` | 0E, 0F |
| `en_commerce_server_2007_dev.exe` | 08, 09 |
| `en_commerce_svr_dev_2002.exe` | 0E, 0F |
| `en_connected_services_framework_3.0_server_service_pack_1.exe` | 08, 09 |
| `en_connected_services_framework_30_billing_server.iso` | 08, 09 |
| `en_connected_services_framework_30_dev_lite_ed_cd_x12-45230.iso` | 08, 09 |
| `en_connected_services_framework_30_order_server.iso` | 08, 09 |
| `en_connected_services_framework_30_server.iso` | 08, 09 |
| `en_connected_services_framework_dev_25.iso` | 52, 53 |
| `en_content_mgmt_svr_2002_dev.iso` | 0E, 0F |
| `en_content_mgmt_svr_2002_sp1a.iso` | 0E, 0F, 28, 29 |
| `en_crm_3_professional_cd1_x13-18486.iso` | 0A, 13, 20, 21, 22, 23, 24, 25, 52, 53 |
| `en_crm_3_smallbusiness_cd1_x13-18486.iso` | 0A, 13, 20, 21, 22, 23, 24, 25, 52, 53 |
| `en_customer_care_framework_2009_x64_x86_cd_x15-14007.iso` | 08, 09 |
| `en_data_analyzer_2002.iso` | 08, 09, 0A, 0B |
| `en_data_protection_mgr_2006.iso` | 0A, 13, 20, 21, 22, 23, 24, 25, 52, 53 |
| `en_desktop_optimization_pack_2008_r2_dvd_x64_x86_x15-09197.iso` | 78, 79 |
| `en_desktop_optimization_pack_2009_r2_x86_x64_dvd_x16-34441.iso` | 52, 53 |
| `en_desktop_optimization_pack_2009_x86_x64_dvd_x15-44443.iso` | 52, 53, 78, 79 |
| `en_desktop_optimization_pack_2012_x86_x64_dvd_1610122.iso` | 52, 53 |
| `en_desktop_optimization_pack_for_software_assurance_x86_x64_cd_x14-40964.iso` | 78, 79 |
| `en_directx81_sdk.exe` | 08, 09 |
| `en_disc_1_commerce_server_2009_enterprise_edition_x64_x86_cd_x12-58068.iso` | 08, 09 |
| `en_disc_1_windows_small_business_server_2008_standard_and_premium_installation_x64_dvd_x14-76617.iso` | 08, 09, 0A, 13, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_disc_1_windows_small_business_server_2008_standard_and_premium_with_windows_server_2008_sp2_x64_dvd_x15-66463.iso` | 08, 09, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_disc_2_component_technologies_for_server_repair_x64_dvd_x14-78635.iso` | 08, 09, 0A, 13, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_disc_2_windows_essential_business_server_2008_management_server_x64_dvd_x14-73695.iso` | 08, 09, 0C, 0E, 78, 79 |
| `en_disc_2_windows_sbs_2008_component_technologies_for_server_repair_with_windows_server_2008_sp2_x64_dvd_x15-66464.iso` | 08, 09, 0A, 0C, 0E, 13, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_dop_2007_cd_x13-63487.iso` | 78, 79 |
| `en_dynamics_crm_4.0_enterprise_professional_workgroup_x86_dvd_x14-23908.iso` | 0A, 13 |
| `en_dynamics_gp_10.0_service_pack_3_x86_293826.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_dynamics_gp_2010_service_pack_1_x86_dvd_590519.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_dynamics_gp_2010_x86_dvd_518489.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_dynamics_nav_2009_r2_x86_dvd_617226.iso` | 0A, 13 |
| `en_dynamics_point_of_sale_2009_x86.iso` | 08, 09, 0A, 13, 52, 53 |
| `en_dynamics_sl_7.0_feature_pack_dvd_x86_288776.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_dynamics_sl_7_dvd_x13-63700.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_exch2003_ent.iso` | 08, 09, 0A, 13 |
| `en_exch2003_standard.iso` | 0A, 13 |
| `en_exchange_2003_sp1.iso` | 0A, 13 |
| `en_exchange_2007_standard_and_enterprise_x64_dvd_x12-98653.iso` | 00, 01, 0A, 13, 78, 79 |
| `en_exchange_server_2003_sp2.exe` | 08, 09, 0A, 13 |
| `en_exchange_server_2007_with_service_pack_1_enterprise_and_standard_x64.exe` | 08, 09, 0A, 13 |
| `en_exchange_server_2007_with_service_pack_1_enterprise_and_standard_x64_dvd_x13-93829.iso` | 08, 09, 0A, 13, 78, 79 |
| `en_exchange_server_2007_with_sp2_trial_x86.exe` | 08, 09, 78, 79 |
| `en_exchange_server_2007_with_sp2_x64.exe` | 08, 09, 0A, 13 |
| `en_exchange_server_2007_with_sp3_trial_x86.exe` | 08, 09, 78, 79 |
| `en_exchange_server_2007_with_sp3_x64.exe` | 08, 09, 0A, 13 |
| `en_exchange_server_2010_with_sp1_x64_dvd_587827.iso` | 08, 09 |
| `en_expression_studio_1_cd_x13-61288.iso` | 00, 01, 18, 19, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_expression_studio_2_x86_dvd_x14-84157.iso` | 00, 01, 18, 19, 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_expression_web_1_cd_x12-92902.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_expression_web_1_service_pack_1_x86.exe` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_expression_web_2_x86_dvd_x14-84789.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_fabrikam3.1.iso` | 00, 01, 08, 09, 0A, 0C, 0E, 13, 20, 21, 22, 23, 24, 25, 54, 55, 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_forefront_client_security_x86_x64_cd_x13-62435.iso` | 08, 09, 0A, 13 |
| `en_forefront_endpoint_protection_2010_x86_x64_dvd_612261.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_forefront_identity_manager_2010_r2_x86_x64_dvd_848633.iso` | 78, 79 |
| `en_forefront_identity_manager_2010_x86_x64_498735.exe` | 78, 79 |
| `en_forefront_security_for_exchange_server_with_sp2_x64_cd_x15-68183.iso` | 78, 79 |
| `en_forefront_security_for_sharepoint_with_service_pack_1_x64_cd_x13-81579.iso` | 78, 79 |
| `en_forefront_security_for_sharepoint_with_service_pack_2_x64_cd_x14-59564.iso` | 78, 79 |
| `en_forefront_security_for_sharepoint_with_sp3_x64_cd_x15-68295.iso` | 78, 79 |
| `en_forefront_security_office_communications_server_x64_cd_x14-99984.iso` | 78, 79 |
| `en_forefront_threat_management_gateway_2010_enterprise_x64_dvd_456235.iso` | 0A, 13, 78, 79 |
| `en_fr_de_it_es_mobile_info_svr_dev_2002a.exe` | 0A, 13 |
| `en_fr_de_it_ja_es_virtual_pc_2007_sp1_x64.exe` | 52, 53 |
| `en_fr_de_it_ja_es_virtual_pc_2007_sp1_x86.exe` | 52, 53 |
| `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_great_plains_frx_65_forecaster_6.7.iso` | 08, 09, 0A, 0B |
| `en_his_2000.iso` | 0A, 13 |
| `en_his_2000_sp2.iso` | 0A, 13 |
| `en_his_2004_dev.iso` | 08, 09 |
| `en_host_integration_server_2006_x12-95066.iso` | 08, 09 |
| `en_host_integration_server_2009_x86_and_x64_cd_x15-48642.iso` | 08, 09 |
| `en_host_integration_server_2010_developer_edition_x86_x64.exe` | 08, 09 |
| `en_host_integration_server_2010_enterprise_edition_x86_x64_cd_567513.iso` | 08, 09 |
| `en_host_integration_server_2013_developer_edition_x86_and_x64_cd_2642079.iso` | 08, 09 |
| `en_host_integration_server_2013_enterprise_edition_x86_and_x64_cd_2642074.iso` | 08, 09 |
| `en_identity_integration_server_2003.iso` | 08, 09 |
| `en_identity_integration_server_2003_ent_with_sp1.iso` | 08, 09 |
| `en_identity_integration_server_2003_sp1_update.iso` | 08, 09 |
| `en_identity_lifecycle_manager_2007_with_feature_pack_1_x86_cd_x14-25640.iso` | 78, 79 |
| `en_ie7_for_win_srv_2003_ia64.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_ie7_for_win_srv_2003_x64.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_infopath_2003_toolkit_vs.net.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_infopath_2010_x64_515572.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_infopath_2010_x86_x64_dvd_515804.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_install_disc_windows_small_business_server_2011_standard_x64_dvd_611535.iso` | 08, 09, 0C, 0E |
| `en_isa_2004_ent.iso` | 06, 07, 0A, 13, 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_isa_2004_std.iso` | 0A, 13, 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_isa_server_2006_ent_x12-76210.iso` | 08, 09, 6E, 6F, 70, 71, 72, 73, 74, 75, 78, 79 |
| `en_isa_server_2006_std_x12-76254.iso` | 08, 09, 6E, 6F, 70, 71, 72, 73, 74, 75, 78, 79 |
| `en_lcs_2005_ent.iso` | 0A, 13 |
| `en_lcs_2005_ent_with_sp1.iso` | 0A, 13 |
| `en_lcs_2005_std.iso` | 0A, 13 |
| `en_lcs_2005_std_with_sp1.iso` | 0A, 13 |
| `en_lync_server_2013_x64_dvd_1043673.iso` | 0A, 13 |
| `en_mappoint_2004_cd1.iso` | 08, 09, 0A, 0B |
| `en_mappoint_2004_euro_cd1.iso` | 08, 09 |
| `en_mappoint_2006_standard_cd1.iso` | 08, 09, 0A, 0B |
| `en_mappoint_2006_standard_europe_cd1_x11-44216.iso` | 08, 09 |
| `en_mappoint_2009_european_maps_x86_dvd_x15-33609.iso` | 08, 09 |
| `en_mappoint_2009_north_american_maps_x86_dvd_x14-90057.iso` | 08, 09, 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_mappoint_2010_european_maps_x86_x64_dvd_458242.iso` | 08, 09 |
| `en_mappoint_2010_north_american_maps_x86_x64_dvd_x15-76070.iso` | 08, 09 |
| `en_microsoft_autoroute_euro_2013_x86_x64_dvd_1016691_vl.iso` | 08, 09 |
| `en_microsoft_desktop_optimization_pack_2010_refresh_x86_x64_dvd_503264.iso` | 52, 53 |
| `en_microsoft_desktop_optimization_pack_2010_x86_x64_dvd_x16-58156.iso` | 52, 53 |
| `en_microsoft_desktop_optimization_pack_2011_r2_language_update_x86_x64_dvd_820537.iso` | 52, 53 |
| `en_microsoft_desktop_optimization_pack_2011_r2_x86_x64_dvd_715181.iso` | 52, 53 |
| `en_microsoft_desktop_optimization_pack_2011_x86_x64_dvd_644995.iso` | 52, 53 |
| `en_microsoft_desktop_optimization_pack_for_software_assurance_2013_x86_x64_dvd_1992110.iso` | 52, 53 |
| `en_microsoft_desktop_optimization_pack_for_software_assurance_2013_x86_x64_dvd_1992393.iso` | 52, 53 |
| `en_microsoft_dynamics_crm_server_2011_x86_x64_dvd_641442.iso` | 0A, 13 |
| `en_microsoft_dynamics_crm_server_2015_x86_x64_dvd_5853339.iso` | 0A, 13 |
| `en_microsoft_dynamics_gp_2013_x86_and_x64_dvd_1366973.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_microsoft_identity_manager_2016_with_service_pack_1_x64_dvd_9656597.iso` | 78, 79 |
| `en_microsoft_identity_manager_2016_x64_dvd_6818274.iso` | 78, 79 |
| `en_microsoft_mappoint_2011_european_maps_x86_x64_dvd_696052.iso` | 08, 09 |
| `en_microsoft_mappoint_2011_north_american_maps_x86_x64_dvd_644750.iso` | 08, 09 |
| `en_microsoft_mappoint_2013_north_american_maps_x86_x64_dvd_887972.iso` | 08, 09 |
| `en_microsoft_mappoint_euro_2013_x86_x64_dvd_1047857_vl.iso` | 08, 09 |
| `en_microsoft_streets_and_trips_2010_x86_x64_dvd_x15-77691.iso` | 08, 09 |
| `en_microsoft_streets_and_trips_2011_x86_x64_dvd_644763.iso` | 08, 09 |
| `en_miis_host_access_mafp3_cd_x13-88909.iso` | 08, 09 |
| `en_miis_host_access_mgmt.exe` | 08, 09 |
| `en_miishostaccessmafp2.exe` | 08, 09 |
| `en_mobile_information_2001_svr_dev.exe` | 0A, 13 |
| `en_mom_2005.iso` | 0A, 13 |
| `en_mom_2005_with_sp1.iso` | 0A, 13 |
| `en_mom_2005_workgroup_edition.iso` | 0A, 13 |
| `en_mom_2005_workgroup_with_sp1.iso` | 0A, 13 |
| `en_mscont_mgmnt_svr_2001.exe` | 0E, 0F |
| `en_msdn_library_2007_04_cd1_x13-63639.iso` | 00, 01 |
| `en_msdn_library_2007_04_dvd_x13-63638.iso` | 00, 01 |
| `en_msdn_library_aug_2006_cd1.iso` | 00, 01 |
| `en_msdn_library_aug_2006_dvd.iso` | 00, 01 |
| `en_msdn_library_for_visual_studio_2008_service_pack_1_x86_dvd_x15-06188.iso` | 78, 79 |
| `en_msdn_library_for_visual_studio_2008_x86_dvd_x14-29217.iso` | 78, 79 |
| `en_msdn_library_for_vs2005te_for_db_pro_2006_12_dvd_x13-18007.iso` | 00, 01 |
| `en_msdn_library_jan_2006_cd1.iso` | 08, 09 |
| `en_msdn_library_jan_2006_cd2.iso` | 08, 09 |
| `en_msdn_library_jan_2006_dvd.iso` | 08, 09 |
| `en_msdn_library_july2005.iso` | 08, 09, 0A, 0B, 20, 21, 22, 23, 24, 25, 6E, 6F |
| `en_msdn_library_july2005_cd1.iso` | 08, 09 |
| `en_msdn_library_may2006_cd1.iso` | 00, 01 |
| `en_msdn_library_may2006_dvd.iso` | 00, 01 |
| `en_msdn_library_vs.net_03_cd1.iso` | 08, 09 |
| `en_msdn_vs_2005_cd1.iso` | 00, 01 |
| `en_msdn_vs_2005_dvd.iso` | 00, 01 |
| `en_msdyn_sl_65_cd2.iso` | 0A, 13 |
| `en_msdynamics_gp_90_cd1.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_ocs_2007_ent_cd_x13-79085.iso` | 00, 01, 0A, 13 |
| `en_ocs_server_2007_standard_cd_x13-79095.iso` | 00, 01, 0A, 13 |
| `en_office_2003_access_developer_extensions.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_office_2003_bcm.iso` | 08, 09 |
| `en_office_2003_frontpage.iso` | 6E, 6F |
| `en_office_2003_infopath.iso` | 6E, 6F |
| `en_office_2003_onenote.iso` | 6E, 6F |
| `en_office_2003_pro.iso` | 72, 73 |
| `en_office_2003_project_pro.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_office_2003_project_server.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_office_2003_project_std.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_office_2003_proofing_tools.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_office_2003_publisher.iso` | 6E, 6F |
| `en_office_2003_service_pack_3_x86.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_office_2003_sp1.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_office_2003_sps.iso` | 08, 09 |
| `en_office_2003_std.iso` | 72, 73 |
| `en_office_2003_visio_pro.iso` | 6E, 6F |
| `en_office_2003_visio_std.iso` | 6E, 6F |
| `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_2007_servers_service_pack_1_x64.exe` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_2007_servers_service_pack_1_x86.exe` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office__professional__2007_united_states_x86__cd_480201.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_access_2007_cd_x12-19202.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_accounting_express_2007_x13-29738.iso` | 08, 09, 52, 53 |
| `en_office_accounting_express_2009_x86_moa2009usexp.exe` | 08, 09, 52, 53 |
| `en_office_accounting_express_2009_x86_x15-12481.exe` | 08, 09, 52, 53 |
| `en_office_accounting_professional_2007_x12-70023.iso` | 08, 09, 52, 53 |
| `en_office_business_contact_manager_2007_x13-05848.iso` | 08, 09 |
| `en_office_communications_server_2007_r2_standard_enterprise_editions_x64_dvd_302459.iso` | 00, 01, 08, 09 |
| `en_office_communicator_2005.iso` | 00, 01, 0C, 0D |
| `en_office_communicator_2007_cd_x13-78478.iso` | 0C, 0D |
| `en_office_communicator_2007_r2_cd_301647.iso` | 08, 09 |
| `en_office_enterprise_2007_dvd_vl_x12-19574.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_enterprise_2007_united_states_x86_cd_481472.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_forms_server_2007_with_service_pack_1_x86_x64_cd_x14-38622.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_forms_server_2007_x13-38869.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_groove_2007_cd_x12-19198.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_groove_server_2007_x64_x12-30946.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_infopath_2007_cd_x12-19205.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_live_2003_std.iso` | 0A, 13 |
| `en_office_onenote_2003_service_pack_3_x86.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_office_onenote_2003_with_sp1.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_office_onenote_2007_cd_x12-19206.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_outlook_2007_cd_x12-19201.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_professional_2007_cd_x12-42316.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_professional_enterprise_edition_2003_united_states_x86_cd_489281.iso` | 72, 73 |
| `en_office_professional_plus_2007_cd_x12-38663.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_professional_plus_2007_united_states_x86_cd_481425.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_professional_plus_2010_x64_515489.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_professional_plus_2010_x86_515486.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_project_2003_service_pack_3.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_office_project_portfolio_server_2007_x12-79226.iso` | 78, 79 |
| `en_office_project_professional_2007_cd_x12-19204.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_project_server_2003_service_pack_3.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_office_project_server_2007_with_service_pack_1_x86_x64_cd_x14-39407.iso` | 0A, 13, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_project_server_2007_x13-38790.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_project_standard_2007_cd_x12-19209.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_publisher_2007_cd_x12-19211.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_sharepoint_designer_2007_cd_x12-19197.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_sharepoint_server_2007_for_search_x64_cd_x13-38847.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_sharepoint_server_2007_with_sp1_x86_x64_dvd_x14-40187.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_sharepoint_server_2007_with_sp2_x64_dvd_x16-57201.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_sharepoint_server_2007_with_sp2_x86_dvd_x16-57176.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_sharepoint_server_2007_x86_x64_dvd_x13-38823.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_sharepoint_server_language_pack_2007_cd_x13-38810.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_sharepoint_server_language_pack_2007_cd_x13-38842.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_standard_2007_united_states_x86_cd_483881.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_standard_2007_x86_cd_x12-19199.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_standard_2010_with_sp1_x86_x64_dvd_730335.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_standard_2010_x64_515548.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_suite_2007_service_pack_1_x86_cd_x13-87877.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_ultimate_2007_dvd_x12-22244.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_visio_2003_service_pack_3_x86.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_office_visio_professional_2007_cd_x12-19212.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_visio_standard_2007_cd_x12-19207.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_xp_pro.iso` | 20, 21, 22, 23, 24, 25 |
| `en_office_xp_professional_cd_x10-29102.iso` | 08, 09, 0A, 0B, 20, 21, 22, 23, 24, 25 |
| `en_office_xp_sp3.iso` | 20, 21, 22, 23, 24, 25 |
| `en_officexp_proofing_tools.exe` | 20, 21, 22, 23 |
| `en_officexp_sp1.exe` | 20, 21, 22, 23, 24, 25 |
| `en_onenote_2010_x64_515446.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_onenote_2010_x86_515389.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_operations_manager_2000.exe` | 0A, 13 |
| `en_operations_manager_sp1.iso` | 0A, 13 |
| `en_outlook_2003_service_pack_4_bcm_update_sba.exe` | 52, 53 |
| `en_outlook_2003_with_bcm_update.iso` | 08, 09, 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_outlook_2010_x64_516849.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_outlook_2010_x86_516729.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_oxpsp2a.exe` | 20, 21, 22, 23, 24, 25 |
| `en_passprtsdk.exe` | 10 |
| `en_platform_sdk_june_2001.exe` | 00, 01 |
| `en_platform_sdk_november_2001.exe` | 20, 21, 22, 23, 24, 25 |
| `en_platformsdk_nov2002.exe` | 20, 21, 22, 23, 24, 25 |
| `en_platformsdk_win2003.exe` | 20, 21, 22, 23, 24, 25 |
| `en_platformsdk_windowsr2_march2006.iso` | 20, 21, 22, 23, 24, 25 |
| `en_pointofsale_1.0.iso` | 52, 53 |
| `en_project_2003_sp1.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_project__standard_2010_x86_x64_dvd_515850.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_project_pro_2002a.iso` | 20, 21, 22, 23, 24, 25 |
| `en_project_professional_2010_x64_515566.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_project_professional_2010_x86_515560.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_project_server_2002_vl.exe` | 20, 21, 22, 23 |
| `en_project_server_2003_sp1.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_project_server_2003_sp2a.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_project_std_2002a.iso` | 20, 21, 22, 23, 24, 25 |
| `en_publisher_2002a.iso` | 20, 21, 22, 23, 24, 25 |
| `en_publisher_2010_x64_516290.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_publisher_2010_x86_x64_dvd_515857.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_rail_qfe_for_windows_xp_sp3_x86_439642.exe` | 28, 29, 2C, 2D |
| `en_repair_disc_windows_small_business_server_2011_standard_x64_dvd_612300.iso` | 08, 09 |
| `en_sba_2006.iso` | 52, 53, 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_sba_2006_beta_2.iso` | 08, 09, 52, 53, 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_sbs_2003_outlook.iso` | 6E, 6F |
| `en_sbs_2003_r2_cd1.iso` | 20, 21, 54, 55, 58, 59 |
| `en_sbs_2003_r2_cd2.iso` | 0A, 13, 54, 55, 58, 59 |
| `en_sbs_2003_r2_cd3.iso` | 0C, 0D, 28, 29, 2A, 2B, 2C, 2D, 2E, 2F |
| `en_sbs_2003_r2_cd4.iso` | 08, 09, 0A, 0B |
| `en_sbs_2003_r2_cd5.iso` | 6E, 6F |
| `en_sbs_2003_r2_prem_tech_cd1.iso` | 0A, 13, 54, 55, 58, 59, 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_sbs_2003_r2_prem_tech_cd2.iso` | 0A, 13, 52, 53 |
| `en_sbs_2003_r2_tech_a.iso` | 08, 09, 0A, 13 |
| `en_sce_2007_dvd_x13-65235.iso` | 00, 01, 08, 09, 0A, 13, 78, 79 |
| `en_scom_2007_cd_x13-72525.iso` | 78, 79 |
| `en_scrm_2006_cd_x12-23604.iso` | 52, 53 |
| `en_search_server_2008_x86_x64_cd_x14-59633.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_sharepoint_designer_2010_x64_515562.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_sharepoint_designer_2010_x86_515563.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_sharepoint_portal_server_sp1.exe` | 0A, 13 |
| `en_sharepoint_services_3.0_with_service_pack_1_x64.exe` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_sharepoint_workspace_2010_x86_x64_dvd_515913.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_sms_2003_r2.iso` | 08, 09 |
| `en_sms_2003_sp2.exe` | 0A, 13 |
| `en_sms_2003_sp3_upgrade.exe` | 0A, 13 |
| `en_sms_2003_with_sp1.iso` | 0A, 13 |
| `en_solomon_5.5_cd1.img` | 0A, 13 |
| `en_speech_application_sdk_1.0.iso` | 00, 08, 0A, 13, 20, 21, 22, 23, 24, 25 |
| `en_speech_application_sdk_1_1.iso` | 00, 08, 0A, 13, 20, 21, 22, 23, 24, 25 |
| `en_speech_server_2004_ent.iso` | 00, 08, 0A, 13 |
| `en_speech_server_2004_r2_ent.iso` | 00, 08, 0A, 13 |
| `en_speech_server_2004_r2_std.iso` | 00, 08, 0A, 13 |
| `en_speech_server_2004_std.iso` | 00, 08, 0A, 13 |
| `en_sps2001.exe` | 0A, 13 |
| `en_spsfull2.exe` | 0A, 13 |
| `en_sql2000_dev_64bit.iso` | 0A, 13 |
| `en_sql2000_ent_64bit_vl.iso` | 0A, 13 |
| `en_sql2000_sp1.exe` | 0A, 13 |
| `en_sql2000_sp2.exe` | 0A, 13 |
| `en_sql2000_sp3a.iso` | 0A, 13 |
| `en_sql2000_sybase_migration.exe` | 00, 01, 0A, 13 |
| `en_sql_2000_dev.iso` | 0A, 13 |
| `en_sql_2000_reporting_dev.iso` | 0A, 13, 20, 21, 22, 23, 24, 25 |
| `en_sql_2000_reporting_ent.iso` | 0A, 13, 20, 21, 22, 23, 24, 25 |
| `en_sql_2000_reporting_std.iso` | 0A, 13, 20, 21, 22, 23, 24, 25 |
| `en_sql_2000_wrkgrp.iso` | 0A, 13 |
| `en_sql_2000a_ent.iso` | 0A, 13 |
| `en_sql_2000a_personal.iso` | 0A, 13 |
| `en_sql_2000a_std.iso` | 0A, 13 |
| `en_sql_2005_dev_all_dvd.iso` | 0A, 13, 52, 53, 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_sql_2005_dev_ia64_cd1.iso` | 0A, 13 |
| `en_sql_2005_dev_ia64_cd2.iso` | 0A, 13 |
| `en_sql_2005_dev_x64_cd1.iso` | 0A, 13 |
| `en_sql_2005_dev_x64_cd2.iso` | 0A, 13, 52, 53 |
| `en_sql_2005_dev_x86_cd1.iso` | 0A, 13 |
| `en_sql_2005_dev_x86_cd2.iso` | 0A, 13, 52, 53 |
| `en_sql_2005_ent_ia64_cd1.iso` | 0A, 13 |
| `en_sql_2005_ent_ia64_cd2.iso` | 0A, 13 |
| `en_sql_2005_ent_ia64_dvd.iso` | 0A, 13 |
| `en_sql_2005_ent_x64_cd1.iso` | 0A, 13 |
| `en_sql_2005_ent_x64_cd2.iso` | 0A, 13, 52, 53 |
| `en_sql_2005_ent_x64_dvd.iso` | 0A, 13, 52, 53 |
| `en_sql_2005_ent_x86_cd1.iso` | 0A, 13 |
| `en_sql_2005_ent_x86_cd2.iso` | 0A, 13, 52, 53 |
| `en_sql_2005_ent_x86_dvd.iso` | 0A, 13, 52, 53 |
| `en_sql_2005_express_adv.exe` | 0A, 13 |
| `en_sql_2005_std_ia64_cd1.iso` | 0A, 13 |
| `en_sql_2005_std_ia64_cd2.iso` | 0A, 13 |
| `en_sql_2005_std_ia64_dvd.iso` | 0A, 13 |
| `en_sql_2005_std_x64_cd1.iso` | 0A, 13 |
| `en_sql_2005_std_x64_cd2.iso` | 0A, 13, 52, 53 |
| `en_sql_2005_std_x64_dvd.iso` | 0A, 13, 52, 53 |
| `en_sql_2005_std_x86_cd1.iso` | 0A, 13 |
| `en_sql_2005_std_x86_cd2.iso` | 0A, 13, 52, 53 |
| `en_sql_2005_std_x86_dvd.iso` | 0A, 13, 52, 53 |
| `en_sql_2005_wgp_x86_cd1.iso` | 0A, 13 |
| `en_sql_2005_wgp_x86_cd2.iso` | 0A, 13, 52, 53 |
| `en_sql_2005_wgp_x86_dvd.iso` | 0A, 13, 52, 53 |
| `en_sql_server_2000_sp4.iso` | 0A, 13 |
| `en_sql_server_2005_express_edition_service_pack_4_x64.exe` | 0A, 13 |
| `en_sql_server_2005_express_edition_with_advanced_services_service_pack_4_x86.exe` | 0A, 13 |
| `en_sql_server_2008_developer_x86_x64_ia64_dvd_x14-88839.iso` | 0A, 13, 78, 79 |
| `en_sql_server_2008_enterprise_x86_x64_ia64_dvd_x14-89207.iso` | 0A, 13, 78, 79 |
| `en_sql_server_2008_express_with_advanced_services_x64.exe` | 0A, 13, 78, 79 |
| `en_sql_server_2008_express_with_advanced_services_x86.exe` | 0A, 13, 78, 79 |
| `en_sql_server_2008_r2_datacenter_x86_x64_ia64_dvd_521548.iso` | 0A, 13, 78, 79 |
| `en_sql_server_2008_r2_developer_x86_x64_ia64_dvd_522665.iso` | 0A, 13, 78, 79 |
| `en_sql_server_2008_r2_enterprise_x86_x64_ia64_dvd_520517.iso` | 0A, 13, 78, 79 |
| `en_sql_server_2008_r2_express_edition_with_advanced_services_with_service_pack_1_x64_713477.exe` | 0A, 13, 78, 79 |
| `en_sql_server_2008_r2_express_edition_with_advanced_services_with_service_pack_1_x86_713477.exe` | 0A, 13, 78, 79 |
| `en_sql_server_2008_r2_express_edition_with_advanced_services_with_service_pack_2_x64_914054.exe` | 0A, 13, 78, 79 |
| `en_sql_server_2008_r2_express_edition_with_advanced_services_with_service_pack_2_x86_914054.exe` | 0A, 13, 78, 79 |
| `en_sql_server_2008_r2_express_edition_with_tools_with_service_pack_1_x64_713477.exe` | 0A, 13 |
| `en_sql_server_2008_r2_express_edition_with_tools_with_service_pack_1_x86_713477.exe` | 0A, 13 |
| `en_sql_server_2008_r2_express_edition_with_tools_with_service_pack_2_x64_914054.exe` | 0A, 13 |
| `en_sql_server_2008_r2_express_edition_with_tools_with_service_pack_2_x86_914054.exe` | 0A, 13 |
| `en_sql_server_2008_r2_express_with_advanced_services_x64.exe` | 0A, 13, 78, 79 |
| `en_sql_server_2008_r2_express_with_advanced_services_x86.exe` | 0A, 13, 78, 79 |
| `en_sql_server_2008_r2_express_with_management_tools_x64.exe` | 0A, 13 |
| `en_sql_server_2008_r2_express_with_management_tools_x86.exe` | 0A, 13 |
| `en_sql_server_2008_r2_management_studio_express_x64.exe` | 0A, 13 |
| `en_sql_server_2008_r2_management_studio_express_x86.exe` | 0A, 13 |
| `en_sql_server_2008_r2_service_pack_1_ia64_713476.exe` | 0A, 13 |
| `en_sql_server_2008_r2_service_pack_1_x64_713476.exe` | 0A, 13 |
| `en_sql_server_2008_r2_service_pack_1_x86_713476.exe` | 0A, 13 |
| `en_sql_server_2008_r2_service_pack_2_ia64_914065.exe` | 0A, 13 |
| `en_sql_server_2008_r2_service_pack_2_x64_914065.exe` | 0A, 13 |
| `en_sql_server_2008_r2_service_pack_2_x86_914065.exe` | 0A, 13 |
| `en_sql_server_2008_r2_service_pack_3_x86_x64_dvd_5599878.iso` | 0A, 13 |
| `en_sql_server_2008_r2_standard_x86_x64_ia64_dvd_521546.iso` | 0A, 13, 78, 79 |
| `en_sql_server_2008_r2_web_x86_x64_ia64_dvd_522515.iso` | 0A, 13, 78, 79 |
| `en_sql_server_2008_r2_workgroup_x86_x64_ia64_dvd_522525.iso` | 0A, 13, 78, 79 |
| `en_sql_server_2008_service_pack_2_ia64_589881.exe` | 0A, 13 |
| `en_sql_server_2008_service_pack_2_x64_589881.exe` | 0A, 13 |
| `en_sql_server_2008_service_pack_2_x86_589881.exe` | 0A, 13 |
| `en_sql_server_2008_service_pack_3_ia64_747438.exe` | 0A, 13 |
| `en_sql_server_2008_service_pack_3_x64_747438.exe` | 0A, 13 |
| `en_sql_server_2008_service_pack_3_x86_747438.exe` | 0A, 13 |
| `en_sql_server_2008_service_pack_4_x86_x64_dvd_5600852.iso` | 0A, 13 |
| `en_sql_server_2008_sp1_ia64.exe` | 0A, 13 |
| `en_sql_server_2008_sp1_x64.exe` | 0A, 13 |
| `en_sql_server_2008_sp1_x86.exe` | 0A, 13 |
| `en_sql_server_2008_standard_x86_x64_dvd_x14-89155.iso` | 0A, 13, 78, 79 |
| `en_sql_server_2008_web_x86_x64_dvd_x14-86077.iso` | 0A, 13, 78, 79 |
| `en_sql_server_2008_workgroup_x86_x64_dvd_x14-89057.iso` | 0A, 13, 78, 79 |
| `en_sql_server_2012_business_intelligence_with_service_pack_2_x64_dvd_4709448.iso` | 0A, 13 |
| `en_sql_server_2012_business_intelligence_with_service_pack_2_x86_dvd_4700547.iso` | 0A, 13 |
| `en_sql_server_2012_business_intelligence_with_service_pack_3_x64_dvd_7290622.iso` | 0A, 13 |
| `en_sql_server_2012_business_intelligence_with_service_pack_3_x86_dvd_7286645.iso` | 0A, 13 |
| `en_sql_server_2012_business_intelligence_with_sp1_x64_dvd_1228505.iso` | 0A, 13 |
| `en_sql_server_2012_business_intelligence_with_sp1_x86_dvd_1228535.iso` | 0A, 13 |
| `en_sql_server_2012_business_intelligence_x86_x64_dvd_813382.iso` | 0A, 13 |
| `en_sql_server_2012_developer_edition_with_service_pack_2_x64_dvd_4668513.iso` | 0A, 13 |
| `en_sql_server_2012_developer_edition_with_service_pack_2_x86_dvd_4665107.iso` | 0A, 13 |
| `en_sql_server_2012_developer_edition_with_service_pack_3_x64_dvd_7286643.iso` | 0A, 13 |
| `en_sql_server_2012_developer_edition_with_service_pack_3_x86_dvd_7286785.iso` | 0A, 13 |
| `en_sql_server_2012_developer_edition_with_sp1_x64_dvd_1228540.iso` | 0A, 13 |
| `en_sql_server_2012_developer_edition_with_sp1_x86_dvd_1228543.iso` | 0A, 13 |
| `en_sql_server_2012_developer_edition_x86_x64_dvd_813280.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_core_edition_with_service_pack_2_x64_dvd_4678491.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_core_edition_with_service_pack_2_x86_dvd_4674746.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_core_edition_with_service_pack_3_x64_dvd_7286843.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_core_edition_with_service_pack_3_x86_dvd_7286874.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_core_edition_with_sp1_x64_dvd_1228138.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_core_edition_with_sp1_x86_dvd_1227987.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_core_edition_x86_x64_dvd_813190.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_edition_with_service_pack_2_x64_dvd_4685849.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_edition_with_service_pack_2_x86_dvd_4682467.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_edition_with_service_pack_3_x64_dvd_7286819.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_edition_with_service_pack_3_x86_dvd_7286838.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_edition_with_sp1_x64_dvd_1227976.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_edition_with_sp1_x86_dvd_1227979.iso` | 0A, 13 |
| `en_sql_server_2012_enterprise_edition_x86_x64_dvd_813294.iso` | 0A, 13 |
| `en_sql_server_2012_express_edition_with_advanced_services_with_service_pack_2_x64_4384750.exe` | 0A, 13 |
| `en_sql_server_2012_express_edition_with_advanced_services_with_service_pack_3_x86_7283745.exe` | 0A, 13 |
| `en_sql_server_2012_express_edition_with_advanced_services_x64.exe` | 0A, 13 |
| `en_sql_server_2012_express_edition_with_advanced_services_x86.exe` | 0A, 13 |
| `en_sql_server_2012_express_edition_with_tools_with_sp1_x64.exe` | 0A, 13 |
| `en_sql_server_2012_express_edition_with_tools_x64.exe` | 0A, 13 |
| `en_sql_server_2012_express_edition_with_tools_x86.exe` | 0A, 13 |
| `en_sql_server_2012_express_management_studio_x64.exe` | 0A, 13 |
| `en_sql_server_2012_express_management_studio_x86.exe` | 0A, 13 |
| `en_sql_server_2012_express_sqlexpr32_x86.exe` | 0A, 13 |
| `en_sql_server_2012_express_sqlexpr_x86_x64_wow.exe` | 0A, 13 |
| `en_sql_server_2012_standard_edition_with_service_pack_2_x64_dvd_4692562.iso` | 0A, 13 |
| `en_sql_server_2012_standard_edition_with_service_pack_2_x86_dvd_4689483.iso` | 0A, 13 |
| `en_sql_server_2012_standard_edition_with_service_pack_3_x64_dvd_7286878.iso` | 0A, 13 |
| `en_sql_server_2012_standard_edition_with_service_pack_3_x86_dvd_7286883.iso` | 0A, 13 |
| `en_sql_server_2012_standard_edition_with_sp1_x64_dvd_1228198.iso` | 0A, 13 |
| `en_sql_server_2012_standard_edition_with_sp1_x86_dvd_1228144.iso` | 0A, 13 |
| `en_sql_server_2012_standard_edition_x86_x64_dvd_813403.iso` | 0A, 13 |
| `en_sql_server_2012_web_edition_with_service_pack_2_x64_dvd_4700180.iso` | 0A, 13 |
| `en_sql_server_2012_web_edition_with_service_pack_2_x86_dvd_4696687.iso` | 0A, 13 |
| `en_sql_server_2012_web_edition_with_service_pack_3_x64_dvd_7286913.iso` | 0A, 13 |
| `en_sql_server_2012_web_edition_with_service_pack_3_x86_dvd_7286954.iso` | 0A, 13 |
| `en_sql_server_2012_web_edition_with_sp1_x64_dvd_1228371.iso` | 0A, 13 |
| `en_sql_server_2012_web_edition_with_sp1_x86_dvd_1228335.iso` | 0A, 13 |
| `en_sql_server_2012_web_edition_x86_x64_dvd_813514.iso` | 0A, 13 |
| `en_sql_server_2014_business_intelligence_with_service_pack_1_x64_dvd_6668451.iso` | 0A, 13 |
| `en_sql_server_2014_business_intelligence_with_service_pack_1_x86_dvd_6668450.iso` | 0A, 13 |
| `en_sql_server_2014_business_intelligence_with_service_pack_2_x64_dvd_8960515.iso` | 0A, 13 |
| `en_sql_server_2014_business_intelligence_with_service_pack_2_x86_dvd_8960062.iso` | 0A, 13 |
| `en_sql_server_2014_business_intelligence_x64_dvd_3930603.iso` | 0A, 13 |
| `en_sql_server_2014_business_intelligence_x86_dvd_3930366.iso` | 0A, 13 |
| `en_sql_server_2014_developer_edition_with_service_pack_1_x64_dvd_6668542.iso` | 0A, 13 |
| `en_sql_server_2014_developer_edition_with_service_pack_1_x86_dvd_6668541.iso` | 0A, 13 |
| `en_sql_server_2014_developer_edition_with_service_pack_2_x64_dvd_8967821.iso` | 0A, 13 |
| `en_sql_server_2014_developer_edition_with_service_pack_2_x86_dvd_8966063.iso` | 0A, 13 |
| `en_sql_server_2014_developer_edition_x64_dvd_3940406.iso` | 0A, 13 |
| `en_sql_server_2014_developer_edition_x86_dvd_3938200.iso` | 0A, 13 |
| `en_sql_server_2014_enterprise_core_edition_with_service_pack_1_x64_dvd_6672706.iso` | 0A, 13 |
| `en_sql_server_2014_enterprise_core_edition_with_service_pack_1_x86_dvd_6669858.iso` | 0A, 13 |
| `en_sql_server_2014_enterprise_core_edition_with_service_pack_2_x64_dvd_8965201.iso` | 0A, 13 |
| `en_sql_server_2014_enterprise_core_edition_with_service_pack_2_x86_dvd_8964437.iso` | 0A, 13 |
| `en_sql_server_2014_enterprise_core_edition_x64_dvd_3935310.iso` | 0A, 13 |
| `en_sql_server_2014_enterprise_core_edition_x86_dvd_3933191.iso` | 0A, 13 |
| `en_sql_server_2014_enterprise_edition_with_service_pack_1_x64_dvd_6669618.iso` | 0A, 13 |
| `en_sql_server_2014_enterprise_edition_with_service_pack_1_x86_dvd_6669617.iso` | 0A, 13 |
| `en_sql_server_2014_enterprise_edition_with_service_pack_2_x64_dvd_8962401.iso` | 0A, 13 |
| `en_sql_server_2014_enterprise_edition_with_service_pack_2_x86_dvd_8968170.iso` | 0A, 13 |
| `en_sql_server_2014_enterprise_edition_x64_dvd_3932700.iso` | 0A, 13 |
| `en_sql_server_2014_enterprise_edition_x86_dvd_3932296.iso` | 0A, 13 |
| `en_sql_server_2014_express_with_advanced_services_x86_exe_3941421.exe` | 0A, 13 |
| `en_sql_server_2014_express_with_service_pack_1_x86_x64_6673935.exe` | 0A, 13 |
| `en_sql_server_2014_express_with_service_pack_2_x64_9009295.exe` | 0A, 13 |
| `en_sql_server_2014_standard_edition_with_service_pack_1_x64_dvd_6669998.iso` | 0A, 13 |
| `en_sql_server_2014_standard_edition_with_service_pack_1_x86_dvd_6669994.iso` | 0A, 13 |
| `en_sql_server_2014_standard_edition_with_service_pack_2_x64_dvd_8961564.iso` | 0A, 13 |
| `en_sql_server_2014_standard_edition_with_service_pack_2_x86_dvd_8961302.iso` | 0A, 13 |
| `en_sql_server_2014_standard_edition_x64_dvd_3932034.iso` | 0A, 13 |
| `en_sql_server_2014_standard_edition_x86_dvd_3931611.iso` | 0A, 13 |
| `en_sql_server_2014_web_edition_with_service_pack_1_x64_dvd_6670146.iso` | 0A, 13 |
| `en_sql_server_2014_web_edition_with_service_pack_1_x86_dvd_6670145.iso` | 0A, 13 |
| `en_sql_server_2014_web_edition_with_service_pack_2_x64_dvd_8970262.iso` | 0A, 13 |
| `en_sql_server_2014_web_edition_with_service_pack_2_x86_dvd_8960611.iso` | 0A, 13 |
| `en_sql_server_2014_web_edition_x64_dvd_3931269.iso` | 0A, 13 |
| `en_sql_server_2014_web_edition_x86_dvd_3930958.iso` | 0A, 13 |
| `en_sql_server_2016_developer_with_service_pack_1_x64_dvd_9548071.iso` | 0A, 13 |
| `en_sql_server_2016_developer_x64_dvd_8777069.iso` | 0A, 13 |
| `en_sql_server_2016_enterprise_core_with_service_pack_1_x64_dvd_9542231.iso` | 0A, 13 |
| `en_sql_server_2016_enterprise_core_x64_dvd_8701833.iso` | 0A, 13 |
| `en_sql_server_2016_enterprise_with_service_pack_1_x64_dvd_9542382.iso` | 0A, 13 |
| `en_sql_server_2016_enterprise_x64_dvd_8701793.iso` | 0A, 13 |
| `en_sql_server_2016_standard_with_service_pack_1_x64_dvd_9540929.iso` | 0A, 13 |
| `en_sql_server_2016_standard_x64_dvd_8701871.iso` | 0A, 13 |
| `en_sql_server_2016_web_with_service_pack_1_x64_dvd_9539467.iso` | 0A, 13 |
| `en_sql_server_2016_web_x64_dvd_8701909.iso` | 0A, 13 |
| `en_sql_server_vnext_ctp1.3_x64_dvd_9973931.iso` | 0A, 13 |
| `en_streets_and_trips_2013_x86_x64_dvd_887661.iso` | 08, 09 |
| `en_streets_trips_2009_x86_dvd_x14-62301.iso` | 08, 09 |
| `en_system_center_configuration_manager_2007_50571.iso` | 78, 79 |
| `en_system_center_configuration_manager_2007_with_service_pack_1_x86_dvd_x14-66461.iso` | 78, 79 |
| `en_system_center_configuration_manager_2007_with_sp2_x86_dvd_447809.iso` | 78, 79 |
| `en_system_center_configuration_manager_endpoint_protection_technical_preview_5_x86_x64_8581315.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_system_center_data_protection_manger_2007_system_recovery_tool_x86_x64_cd_x13-86588.iso` | 0A, 13 |
| `en_system_center_essentials_2007_service_pack_1_x86_cd_x14-98422.iso` | 78, 79 |
| `en_system_center_essentials_2007_with_sp1_x86_dvd_x14-62014.iso` | 00, 01, 08, 09, 0A, 13, 6E, 6F, 70, 71, 72, 73, 74, 75, 78, 79 |
| `en_system_center_essentials_2010_x86_x64_dvd_516332.iso` | 00, 01, 08, 09, 0A, 13, 78, 79 |
| `en_system_center_operations_manager_2007_with_service_pack_1_x86_dvd_x14-05942.iso` | 78, 79 |
| `en_system_center_virtual_machine_manager_2007_48731.iso` | 00, 01, 0A, 13 |
| `en_tabletpc_ink_sdk.exe` | 00, 01 |
| `en_unixsrvcs.exe` | 06, 07 |
| `en_vb_net_2003_std.iso` | 20, 21, 22, 23, 24, 25 |
| `en_vbasdk_63.exe` | 20, 21, 22, 23, 24, 25 |
| `en_vbasdk_64.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_vfoxpro7.exe` | 04, 05, 06, 07, 08, 09, 0A, 0B |
| `en_virtual_pc_2004.iso` | 52, 53 |
| `en_virtual_pc_2004_sp1.iso` | 52, 53 |
| `en_virtual_pc_2004_with_sp1.iso` | 52, 53 |
| `en_virtual_pc_2007_x32.exe` | 52, 53 |
| `en_virtual_pc_2007_x64.exe` | 52, 53 |
| `en_virtual_pc_702.iso` | 18, 19 |
| `en_virtual_server_2005_r2_enterprise_x64.iso` | 52, 53 |
| `en_virtual_server_2005_r2_enterprise_x86.iso` | 52, 53 |
| `en_virtual_server_2005_r2_sp1_x64.exe` | 00, 01 |
| `en_virtual_server_2005_r2_sp1_x86.exe` | 00, 01 |
| `en_virtual_server_2005_r2_standard_x64.iso` | 52, 53 |
| `en_virtual_server_2005_r2_standard_x86.iso` | 52, 53 |
| `en_virtual_server_2005_std.iso` | 52, 53 |
| `en_visio2002_pro_sr1.iso` | 20, 21, 22, 23, 24, 25 |
| `en_visio_2002_sp2.exe` | 20, 21, 22, 23, 24, 25 |
| `en_visio_2003_sp1.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_visio_2003_sp2.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_visio_2010_with_sp1_x86_x64_dvd_730325.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_visio_ent_arch_2003.iso` | 20, 21, 22, 23, 24, 25 |
| `en_visio_ent_arch_iso.img` | 20, 21, 22, 23, 24, 25 |
| `en_visio_enterprise_architects_2005.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_visual_basic_2008_express_service_pack_1_x86_vbsetup.exe` | 78, 79 |
| `en_visual_basic_for_applications_6.0_sdk_version_6.5_x86_cd_x14-97169.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_visual_c_pp_2008_express_service_pack_1_x86_vcsetup.exe` | 78, 79 |
| `en_visual_c_sharp_2008_express_service_pack_1_x86_vcssetup.exe` | 78, 79 |
| `en_visual_foxpro_9.0.iso` | 24, 25 |
| `en_visual_studio_2008_express_with_service_pack_1_x86_dvd_x15-04728.iso` | 0A, 13, 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_visual_studio_2008_express_x86_dvd_x13-97868.iso` | 78, 79 |
| `en_visual_studio_2008_professional_x86_dvd_x14-26326.iso` | 78, 79 |
| `en_visual_studio_2008_standard_x86_dvd_x14-31724.iso` | 78, 79 |
| `en_visual_studio_agents_2010_x86_x64_dvd_509679.iso` | 78, 79 |
| `en_visual_studio_team_foundation_server_2010_x86_x64_dvd_559671.iso` | 00, 01, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_visual_studio_team_system_2008_architecture_x86_dvd_x14-26421.iso` | 78, 79 |
| `en_visual_studio_team_system_2008_database_x86_dvd_x14-26465.iso` | 78, 79 |
| `en_visual_studio_team_system_2008_development_x86_dvd_x14-26382.iso` | 78, 79 |
| `en_visual_studio_team_system_2008_team_foundation_server_service_pack_1_x86_x64wow.exe` | 00, 01, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_visual_studio_team_system_2008_team_foundation_server_standard_x86_dvd_x14-26513.iso` | 00, 01, 74, 75, 76, 77, 78, 79, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_visual_studio_team_system_2008_team_foundation_server_trial_x86_dvd_x14-29244.iso` | 78, 79 |
| `en_visual_studio_team_system_2008_team_foundation_server_workgroup_x86_dvd_x14-29253.iso` | 78, 79 |
| `en_visual_studio_team_system_2008_team_suite_trial_x86_dvd_x14-29235.iso` | 78, 79 |
| `en_visual_studio_team_system_2008_team_suite_x86_dvd_x14-26461.iso` | 78, 79 |
| `en_visual_studio_team_system_2008_test_load_agent_trial_x86_dvd_x14-31713.iso` | 78, 79 |
| `en_visual_studio_team_system_2008_test_x86_dvd_x14-26493.iso` | 78, 79 |
| `en_visualfoxpro8.exe` | 06, 07 |
| `en_vs.net_2003_enarch_cd1.iso` | 24, 25 |
| `en_vs.net_2003_enarch_full.exe` | 20, 21, 22, 23, 24, 25 |
| `en_vs.net_2003_ent_cd1.iso` | 24, 25 |
| `en_vs.net_2003_ent_full.exe` | 24, 25 |
| `en_vs.net_2003_pro_cd1.iso` | 24, 25 |
| `en_vs.net_2003_pro_full.exe` | 24, 25 |
| `en_vs.net_ent_arch_cd1_iso.img` | 24, 25 |
| `en_vs.net_ent_arch_full.exe` | 20, 21, 22, 23, 24, 25 |
| `en_vs.net_ent_dev_cd1_iso.img` | 20, 21, 22, 23, 24, 25 |
| `en_vs.net_ent_dev_full.exe` | 04, 05, 08, 09, 0A, 0B, 0D, 24, 25 |
| `en_vs.net_pro_cd1_iso.img` | 24, 25 |
| `en_vs.net_pro_cd1_vl_iso.iso` | 24, 25 |
| `en_vs.net_pro_full.exe` | 24, 25 |
| `en_vs2005_extensions_for_win_workflow_foundation_beta_12.exe` | 20, 21, 22, 23, 24, 25 |
| `en_vs2005te_for_db_pro_dvd_x13-15163.iso` | 00, 01, 52, 53, 6E, 6F |
| `en_vs2005te_for_db_pro_trial_x13-15384.iso` | 52, 53 |
| `en_vs_2005_pro_cd1.iso` | 52, 53 |
| `en_vs_2005_pro_dvd.iso` | 00, 01, 0A, 13, 52, 53 |
| `en_vs_2005_std_cd1.iso` | 52, 53 |
| `en_vs_2005_std_dvd.iso` | 00, 01, 52, 53 |
| `en_vs_2005_tfs_trial.iso` | 52, 53 |
| `en_vs_2005_tfs_wgp.iso` | 52, 53 |
| `en_vs_2005_vsta_cd1.iso` | 52, 53 |
| `en_vs_2005_vsta_dvd.iso` | 00, 01, 52, 53, 6E, 6F |
| `en_vs_2005_vstd_cd1.iso` | 52, 53 |
| `en_vs_2005_vstd_dvd.iso` | 00, 01, 52, 53, 6E, 6F |
| `en_vs_2005_vsts_cd1.iso` | 52, 53 |
| `en_vs_2005_vsts_dvd.iso` | 00, 01, 52, 53, 6E, 6F |
| `en_vs_2005_vstt_cd1.iso` | 52, 53 |
| `en_vs_2005_vstt_dvd.iso` | 00, 01, 52, 53, 6E, 6F |
| `en_vss_2005.iso` | 52, 53 |
| `en_vsto_2005.iso` | 52, 53 |
| `en_win_adv_svr_1.2.iso` | 0C, 40, 41 |
| `en_win_nt_services_unix_1.0.exe` | 03, 06 |
| `en_win_srv_2003_r2_datacenter_vl_cd1_x12-96003.iso` | 5A, 5B |
| `en_win_srv_2003_r2_datacenter_with_sp2_vl_cd1_x13-46616.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_srv_2003_r2_datacenter_x64_vl_cd1_x12-96000.iso` | 64, 65 |
| `en_win_srv_2003_r2_datacenter_x64_with_sp2_vl_cd1_x13-47474.iso` | 0C, 0E, 64, 65, 6A, 6B |
| `en_win_srv_2003_r2_enterprise_cd1.iso` | 54, 55, 58, 59 |
| `en_win_srv_2003_r2_enterprise_kn_cd1_x12-69131.iso` | 54, 55, 56, 57, 58, 59 |
| `en_win_srv_2003_r2_enterprise_kn_vl_cd1_x13-01618.iso` | 56, 57, 5A, 5B |
| `en_win_srv_2003_r2_enterprise_kn_with_sp2_cd1_x13-13664.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_srv_2003_r2_enterprise_vl_cd1.iso` | 5A, 5B |
| `en_win_srv_2003_r2_enterprise_with_sp2_cd1_x13-05460.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_srv_2003_r2_enterprise_with_sp2_vl_cd1_x13-48610.iso` | 0C, 0E, 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_srv_2003_r2_enterprise_x64_cd1.iso` | 68, 69, 6C, 6D |
| `en_win_srv_2003_r2_enterprise_x64_vl_cd1.iso` | 0C, 0E, 64, 65 |
| `en_win_srv_2003_r2_enterprise_x64_with_sp2_cd1_x13-06188.iso` | 64, 65, 68, 69, 6A, 6B, 6C, 6D |
| `en_win_srv_2003_r2_enterprise_x64_with_sp2_vl_cd1_x13-48614.iso` | 64, 65, 6A, 6B |
| `en_win_srv_2003_r2_standard_cd1.iso` | 54, 55, 58, 59 |
| `en_win_srv_2003_r2_standard_kn_cd1_x12-69156.iso` | 54, 55, 56, 57, 58, 59 |
| `en_win_srv_2003_r2_standard_kn_vl_cd1_x13-01616.iso` | 56, 57, 5A, 5B |
| `en_win_srv_2003_r2_standard_kn_with_sp2_cd1_x13-13924.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_srv_2003_r2_standard_vl_cd1.iso` | 5A, 5B |
| `en_win_srv_2003_r2_standard_with_sp2_cd1_x13-04790.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_srv_2003_r2_standard_with_sp2_vl_cd1x13-46600.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_srv_2003_r2_standard_x64_cd1.iso` | 0C, 0E, 68, 69, 6C, 6D |
| `en_win_srv_2003_r2_standard_x64_vl_cd1.iso` | 64, 65 |
| `en_win_srv_2003_r2_standard_x64_with_sp2_cd1_x13-05757.iso` | 64, 65, 68, 69, 6A, 6B, 6C, 6D |
| `en_win_srv_2003_r2_standard_x64_with_sp2_vl_cd1_x13-47808.iso` | 64, 65, 6A, 6B |
| `en_win_srv_2003_web_with_sp2_vl_x13-42999.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_xp_home_ed_n.iso` | 2A, 2B |
| `en_win_xp_pro_n.iso` | 2C, 2D |
| `en_win_xp_pro_n_vl.iso` | 2E, 2F |
| `en_win_xp_pro_with_sp2_vl.iso` | 2E, 2F |
| `en_win_xp_pro_x64_vl.iso` | 64, 65 |
| `en_win_xp_pro_x64_with_sp2_vl_x13-41611.iso` | 64, 65, 6A, 6B |
| `en_win_xp_tabletpc_2005_disc1_vl.iso` | 2E, 2F |
| `en_wince.net_4.2_cd1.iso` | 0D |
| `en_windows_2003_enterprise_64bit_chk.iso` | 0C, 0E, 54, 55 |
| `en_windows_embedded_compact_7_disc_1_x86_x64_dvd_661071.iso` | 08, 09 |
| `en_windows_embedded_posready_2009_x86_dvd_283454.iso` | 0C, 0D, 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_windows_embedded_standard_2009_x86_dvd_283454.iso` | 0C, 0D, 28, 29, 2C, 2D, 2E, 2F, 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_windows_home_server_installation_disc_x86_dvd_x14-24276.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_windows_multipoint_server_2012_premium_x64_dvd_1191600.iso` | 0C, 0E |
| `en_windows_server_2003_datacenter_wsp1_ia64_dvd_vl_x13-33839.iso` | 0C, 0E, 5A, 5B |
| `en_windows_server_2003_ddk.exe` | 08, 09 |
| `en_windows_server_2003_enterprise.iso` | 54, 55 |
| `en_windows_server_2003_enterprise_64bit.iso` | 0C, 0E, 54, 55 |
| `en_windows_server_2003_enterprise_chk.iso` | 0C, 0E, 54, 55 |
| `en_windows_server_2003_enterprise_vl.iso` | 5A, 5B |
| `en_windows_server_2003_enterprise_x64.iso` | 68, 69, 6C, 6D |
| `en_windows_server_2003_enterprise_x64_chk.iso` | 0C, 0E, 68, 69, 6C, 6D |
| `en_windows_server_2003_sp1.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_windows_server_2003_sp1_ia64.iso` | 54, 55, 56, 57, 5A, 5B |
| `en_windows_server_2003_sp2_debug_checked_build_ia64.exe` | 0C, 0E, 54, 55, 56, 57, 5A, 5B |
| `en_windows_server_2003_sp2_debug_checked_build_x64.exe` | 0C, 0E, 64, 65, 66, 67, 68, 69, 6A, 6B, 6C, 6D |
| `en_windows_server_2003_sp2_debug_checked_build_x86.exe` | 0C, 0E, 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_windows_server_2003_sp2_ia64_cd.iso` | 0C, 0E, 54, 55, 56, 57, 5A, 5B |
| `en_windows_server_2003_sp2_x64_cd.iso` | 64, 65, 66, 67, 68, 69, 6A, 6B, 6C, 6D |
| `en_windows_server_2003_sp2_x86_cd.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_windows_server_2003_standard.iso` | 54, 55 |
| `en_windows_server_2003_standard_vl.iso` | 5A, 5B |
| `en_windows_server_2003_standard_x64.iso` | 68, 69, 6C, 6D |
| `en_windows_server_2003_web.iso` | 0C, 0E, 54, 55 |
| `en_windows_server_2003_web_vl.iso` | 5A, 5B |
| `en_windows_server_2003_with_sp1_enterprise.iso` | 54, 55, 58, 59 |
| `en_windows_server_2003_with_sp1_enterprise_chk.iso` | 0C, 0E, 54, 55, 58, 59 |
| `en_windows_server_2003_with_sp1_enterprise_ia64_chk_dvd.iso` | 0C, 0E, 54, 55 |
| `en_windows_server_2003_with_sp1_enterprise_ia64_dvd.iso` | 54, 55 |
| `en_windows_server_2003_with_sp1_standard.iso` | 0C, 0E, 54, 55, 58, 59 |
| `en_windows_server_2003_with_sp1_web.iso` | 54, 55, 58, 59 |
| `en_windows_server_2008_r2_with_sp1_x64_dvd_617601.iso` | 0C, 0E |
| `en_windows_server_2008_with_sp2_x64_dvd_342336.iso` | 0C, 0E |
| `en_windows_server_2012_r2_vl_with_update_x64_dvd_6052766.iso` | 0C, 0E |
| `en_windows_server_2016_technical_preview_3_x64_dvd_6942082.iso` | 0C, 0E |
| `en_windows_server_2016_technical_preview_5_x64_dvd_8512312.iso` | 0C, 0E |
| `en_windows_server_2016_updated_feb_2018_x64_dvd_11636692.iso` | 0C, 0E |
| `en_windows_server_2016_vl_x64_dvd_11636701.iso` | 0C, 0E |
| `en_windows_services_unix_3.5.iso` | 00, 01 |
| `en_windows_sharepoint_services_3.0_service_pack_1_x64.exe` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_windows_sharepoint_services_3.0_service_pack_1_x86.exe` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_windows_sharepoint_services_3.0_x64.exe` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_windows_storage_server_2008_embedded_basic_dvd_x86_x15-28320.iso` | 00, 01, 0C, 0E |
| `en_windows_xp_home_k_with_service_pack_3_x86_cd_x14-92386.iso` | 2A, 2B |
| `en_windows_xp_home_kn_with_service_pack_3_x86_cd_x14-92388.iso` | 2A, 2B |
| `en_windows_xp_home_n_with_service_pack_3_x86_cd_x14-92393.iso` | 2A, 2B |
| `en_windows_xp_home_with_service_pack_3_x86_cd_x14-92413.iso` | 28, 29, 2A, 2B |
| `en_windows_xp_mode_vhd_for_n_sku_x86_x64_444435.exe` | 28, 29, 2C, 2D |
| `en_windows_xp_mode_x86_x64_439180.exe` | 28, 29, 2C, 2D |
| `en_windows_xp_pro_64bit.iso` | 54, 55 |
| `en_windows_xp_professional_k_with_service_pack_3_x86_cd_x14-92430.iso` | 2C, 2D, 2E |
| `en_windows_xp_professional_kn_with_service_pack_3_x86_cd_x14-92432.iso` | 2C, 2D, 2E |
| `en_windows_xp_professional_n_with_service_pack_3_x86_cd_vl_x14-78118.iso` | 2E, 2F |
| `en_windows_xp_professional_n_with_service_pack_3_x86_cd_x14-92445.iso` | 2C, 2D |
| `en_windows_xp_professional_with_service_pack_3_x86_cd_vl_x14-73974.iso` | 08, 09, 2E, 2F |
| `en_windows_xp_professional_with_service_pack_3_x86_cd_x14-80428.iso` | 28, 29, 2C, 2D |
| `en_windows_xp_professional_x64.iso` | 66, 67 |
| `en_windows_xp_professional_x64_chk.iso` | 66, 67 |
| `en_windows_xp_service_pack_3_checked_build_x86.exe` | 20, 21, 22, 23, 24, 25, 28, 29, 2A, 2B, 2C, 2D, 2E, 2F, 30, 31, 32, 33 |
| `en_windows_xp_service_pack_3_x86_cd_x14-60489.iso` | 20, 21, 22, 23, 24, 25, 28, 29, 2A, 2B, 2C, 2D, 2E, 2F, 30, 31, 32, 33 |
| `en_windowsservicesforunix3.0.exe` | 00, 01 |
| `en_winxp_embedded_sp2_cd1.iso` | 0D |
| `en_winxp_embedded_sp2_cd2.iso` | 0D, 28, 29, 2C, 2D, 2E, 2F |
| `en_winxp_embedded_sp2_cd3.iso` | 0C, 0D, 28, 29, 2C, 2D, 2E, 2F |
| `en_winxp_home_with_sp2.iso` | 2A, 2B |
| `en_winxp_home_x86_build2600.iso` | 2A, 2B |
| `en_winxp_mce_2004.iso` | 2C, 2D |
| `en_winxp_mce_2005_cd1.iso` | 2C, 2D |
| `en_winxp_mce_cd1.iso` | 2C, 2D |
| `en_winxp_pro_vl_iso.img` | 2E, 2F |
| `en_winxp_pro_with_sp2.iso` | 2C, 2D |
| `en_winxp_pro_x86_build2600_iso.img` | 2C, 2D |
| `en_winxp_sp1.iso` | 0D, 28, 29, 2A, 2B, 2C, 2D, 2E, 2F |
| `en_winxp_sp1_ddk.exe` | 08, 09 |
| `en_winxp_sp1a_tablet_pc_cd1.iso` | 2C, 2D |
| `en_winxp_sp2.iso` | 28, 29, 2A, 2B, 2C, 2D, 2E, 2F |
| `en_winxp_sp2_platform_sdk.iso` | 20, 21, 22, 23, 24, 25 |
| `en_winxp_tablet_2005_cd1.iso` | 2C, 2D |
| `en_winxp_tablet_vl_cd1.iso` | 2E, 2F |
| `en_ws_2003_ent_sp1_vl.iso` | 5A, 5B |
| `en_ws_2003_ent_x64_vl.iso` | 64, 65 |
| `en_ws_2003_sp1_sdk_april_2005.iso` | 20, 21, 22, 23, 24, 25 |
| `en_ws_2003_std_sp1_vl.iso` | 5A, 5B |
| `en_ws_2003_std_x64_vl.iso` | 64, 65 |
| `en_ws_2003_web_sp1_vl.iso` | 5A, 5B |
| `en_ws_2003_with_sp1_itanium_vl.iso` | 5A, 5B |
| `evc4.exe` | 06, 07 |
| `july_2002_platform_sdk.exe` | 20, 21, 22, 23, 24, 25 |
| `mu_exchange_server_2010_service_pack_2_x64.exe` | 08, 09 |
| `mu_exchange_server_2010_service_pack_3_x64_1668349.exe` | 08, 09 |
| `mu_exchange_server_2010_sp1_x64.exe` | 08, 09 |
| `mu_exchange_server_2010_x64_dvd_x15-82068.iso` | 08, 09 |
| `mu_forefront_identity_manager_2010_r2_with_sp1_x86_x64_dvd_1738648.iso` | 78, 79 |
| `mu_office_professional_plus_2007_sp3_x86_dvd_803776.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `mu_office_sharepoint_server_2007_sp3_x64_dvd_803785.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `mu_office_sharepoint_server_2007_sp3_x86_dvd_803784.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `mu_sharepoint_server_2007_sp2_x64_dvd_x15-30478.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `mu_sharepoint_server_2007_sp2_x86_dvd_x15-30474.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `mu_system_center_2012_configuration_manager_and_endpoint_protection_with_service_pack_2_x86_x64_dvd_6677749.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `mu_system_center_2012_configuration_manager_and_endpoint_protection_with_sp1_x86_x64_dvd_1565907.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `mu_system_center_2012_configuration_manager_x86_x64_dvd_816412.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `mu_system_center_2012_data_protection_manager_with_sp1_x64_dvd_1359086.iso` | 0A, 13, 78, 79 |
| `mu_system_center_2012_data_protection_manager_x64_dvd_804296.iso` | 0A, 13, 78, 79 |
| `mu_system_center_2012_r2_configuration_manager_x86_and_x64_dvd_2926949.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `mu_system_center_data_protection_manager_2007_x64_dvd_x13-88598.iso` | 0A, 13, 52, 53 |
| `mu_system_center_data_protection_manager_2007_x86_dvd_x13-88594.iso` | 0A, 13, 52, 53 |
| `mu_system_center_data_protection_manager_2010_x64_dvd_522988.iso` | 0A, 13, 78, 79 |
| `mu_system_center_virtual_machine_manager_2008_r2_workgroup_with_service_pack_1_x64_dvd_666174.iso` | 00, 01, 0A, 13 |
| `mu_visual_studio_2005_service_pack_1_dvd_x13-40126.iso` | 52, 53 |
| `mu_vsnet2003sp1.exe` | 20, 21, 22, 23, 24, 25 |
| `mu_windows_vista_sp2_x86_cd_x15-39755.iso` | 0C, 0E |
| `mui_isa_2004_sp2.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `mui_project_2003_sp1.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `onenote2003sp2-kb887619-fullfile-enu.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `ork_cd.exe` | 00, 01 |
| `passport_manager.exe` | 10 |
| `project2003sp2-kb887620-fullfile-enu.exe` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `project_2002_mui_cd1.exe` | 08, 09, 0A, 0B, 20, 21, 22, 23 |
| `project_2002_mui_cd2.exe` | 08, 09, 0A, 0B, 20, 21, 22, 23 |
| `project_2002_mui_cd3.exe` | 08, 09, 0A, 0B, 20, 21, 22, 23 |
| `sctp5_scdpm_vhd.exe` | 0A, 13 |
| `sctp5_sco_vhd.exe` | 0A, 0C, 0E, 13 |
| `sctp5_scom_vhd.exe` | 0A, 13 |
| `sctp5_scsm_vhd.exe` | 0A, 13 |
| `sctp5_scvmm_vhd.exe` | 0A, 13 |
| `visual_foxpro_7_sp1.exe` | 06, 07 |
| `vpc61_envl_standalon_cd.dmg` | 00, 01 |
| `vpc701_enu.dmg` | 18, 19 |
| `win_ce.net_platform_4.1_cd1.exe` | 0D |
| `win_xp_embedded.exe` | 0D |
| `windows_xp_tablet_edition_sdk_17.exe` | 00, 01 |
| `windowsxp-kb835935-sp2-debug-enu.exe` | 0C, 0D, 28, 29, 2A, 2B, 2C, 2D, 2E, 2F |
| `winxp_ddk.exe` | 08, 09 |
| `wmp7.exe` | 08, 09 |

### By BINK id (97)

| Id | Family | Media |
|----|--------|-------|
| 00 | BINK1998 | 58 media (full list in `txt/00.txt`) |
| 01 | BINK1998 | 52 media (full list in `txt/01.txt`) |
| 02 | BINK1998 | — |
| 03 | BINK1998 | `en_win_nt_services_unix_1.0.exe` |
| 04 | BINK1998 | `en_vfoxpro7.exe`, `en_vs.net_ent_dev_full.exe` |
| 05 | BINK1998 | `en_vfoxpro7.exe`, `en_vs.net_ent_dev_full.exe` |
| 06 | BINK1998 | `en_isa_2004_ent.iso`, `en_unixsrvcs.exe`, `en_vfoxpro7.exe`, `en_visualfoxpro8.exe`, `en_win_nt_services_unix_1.0.exe`, `evc4.exe`, `visual_foxpro_7_sp1.exe` |
| 07 | BINK1998 | `en_isa_2004_ent.iso`, `en_unixsrvcs.exe`, `en_vfoxpro7.exe`, `en_visualfoxpro8.exe`, `evc4.exe`, `visual_foxpro_7_sp1.exe` |
| 08 | BINK1998 | 177 media (full list in `txt/08.txt`) |
| 09 | BINK1998 | 172 media (full list in `txt/09.txt`) |
| 0A | BINK1998 | 300 media (full list in `txt/0A.txt`) |
| 0B | BINK1998 | 13 media (full list in `txt/0B.txt`) |
| 0C | BINK1998 | 41 media (full list in `txt/0C.txt`) |
| 0D | BINK1998 | 15 media (full list in `txt/0D.txt`) |
| 0E | BINK1998 | 40 media (full list in `txt/0E.txt`) |
| 0F | BINK1998 | `en_cms2002.exe`, `en_commerce_server_2002_enterprise.iso`, `en_commerce_server_2002_std.iso`, `en_commerce_svr_dev_2002.exe`, `en_content_mgmt_svr_2002_dev.iso`, `en_content_mgmt_svr_2002_sp1a.iso`, `en_mscont_mgmnt_svr_2001.exe` |
| 10 | BINK1998 | `en_passprtsdk.exe`, `passport_manager.exe` |
| 12 | BINK1998 | — |
| 13 | BINK1998 | 287 media (full list in `txt/13.txt`) |
| 18 | BINK1998 | `en_expression_studio_1_cd_x13-61288.iso`, `en_expression_studio_2_x86_dvd_x14-84157.iso`, `en_virtual_pc_702.iso`, `vpc701_enu.dmg` |
| 19 | BINK1998 | `en_expression_studio_1_cd_x13-61288.iso`, `en_expression_studio_2_x86_dvd_x14-84157.iso`, `en_virtual_pc_702.iso`, `vpc701_enu.dmg` |
| 1C | BINK1998 | — |
| 1D | BINK1998 | — |
| 20 | BINK1998 | 48 media (full list in `txt/20.txt`) |
| 21 | BINK1998 | 48 media (full list in `txt/21.txt`) |
| 22 | BINK1998 | 47 media (full list in `txt/22.txt`) |
| 23 | BINK1998 | 47 media (full list in `txt/23.txt`) |
| 24 | BINK1998 | 52 media (full list in `txt/24.txt`) |
| 25 | BINK1998 | 52 media (full list in `txt/25.txt`) |
| 28 | BINK1998 | 15 media (full list in `txt/28.txt`) |
| 29 | BINK1998 | 15 media (full list in `txt/29.txt`) |
| 2A | BINK1998 | 13 media (full list in `txt/2A.txt`) |
| 2B | BINK1998 | 13 media (full list in `txt/2B.txt`) |
| 2C | BINK1998 | 24 media (full list in `txt/2C.txt`) |
| 2D | BINK1998 | 24 media (full list in `txt/2D.txt`) |
| 2E | BINK1998 | 18 media (full list in `txt/2E.txt`) |
| 2F | BINK1998 | 16 media (full list in `txt/2F.txt`) |
| 30 | BINK1998 | `en_windows_xp_service_pack_3_checked_build_x86.exe`, `en_windows_xp_service_pack_3_x86_cd_x14-60489.iso` |
| 31 | BINK1998 | `en_windows_xp_service_pack_3_checked_build_x86.exe`, `en_windows_xp_service_pack_3_x86_cd_x14-60489.iso` |
| 32 | BINK1998 | `en_windows_xp_service_pack_3_checked_build_x86.exe`, `en_windows_xp_service_pack_3_x86_cd_x14-60489.iso` |
| 33 | BINK1998 | `en_windows_xp_service_pack_3_checked_build_x86.exe`, `en_windows_xp_service_pack_3_x86_cd_x14-60489.iso` |
| 40 | BINK2002 | `en_win_adv_svr_1.2.iso` |
| 41 | BINK2002 | `en_win_adv_svr_1.2.iso` |
| 42 | BINK2002 | — |
| 43 | BINK2002 | — |
| 44 | BINK2002 | — |
| 45 | BINK2002 | — |
| 46 | BINK2002 | — |
| 47 | BINK2002 | — |
| 50 | BINK2002 | — |
| 51 | BINK2002 | — |
| 52 | BINK2002 | 79 media (full list in `txt/52.txt`) |
| 53 | BINK2002 | 79 media (full list in `txt/53.txt`) |
| 54 | BINK2002 | 36 media (full list in `txt/54.txt`) |
| 55 | BINK2002 | 36 media (full list in `txt/55.txt`) |
| 56 | BINK2002 | 19 media (full list in `txt/56.txt`) |
| 57 | BINK2002 | 19 media (full list in `txt/57.txt`) |
| 58 | BINK2002 | 23 media (full list in `txt/58.txt`) |
| 59 | BINK2002 | 23 media (full list in `txt/59.txt`) |
| 5A | BINK2002 | 28 media (full list in `txt/5A.txt`) |
| 5B | BINK2002 | 28 media (full list in `txt/5B.txt`) |
| 64 | BINK2002 | 14 media (full list in `txt/64.txt`) |
| 65 | BINK2002 | 14 media (full list in `txt/65.txt`) |
| 66 | BINK2002 | `en_windows_server_2003_sp2_debug_checked_build_x64.exe`, `en_windows_server_2003_sp2_x64_cd.iso`, `en_windows_xp_professional_x64.iso`, `en_windows_xp_professional_x64_chk.iso` |
| 67 | BINK2002 | `en_windows_server_2003_sp2_debug_checked_build_x64.exe`, `en_windows_server_2003_sp2_x64_cd.iso`, `en_windows_xp_professional_x64.iso`, `en_windows_xp_professional_x64_chk.iso` |
| 68 | BINK2002 | 9 media (full list in `txt/68.txt`) |
| 69 | BINK2002 | 9 media (full list in `txt/69.txt`) |
| 6A | BINK2002 | `en_win_srv_2003_r2_datacenter_x64_with_sp2_vl_cd1_x13-47474.iso`, `en_win_srv_2003_r2_enterprise_x64_with_sp2_cd1_x13-06188.iso`, `en_win_srv_2003_r2_enterprise_x64_with_sp2_vl_cd1_x13-48614.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_cd1_x13-05757.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_vl_cd1_x13-47808.iso`, `en_win_xp_pro_x64_with_sp2_vl_x13-41611.iso`, `en_windows_server_2003_sp2_debug_checked_build_x64.exe`, `en_windows_server_2003_sp2_x64_cd.iso` |
| 6B | BINK2002 | `en_win_srv_2003_r2_datacenter_x64_with_sp2_vl_cd1_x13-47474.iso`, `en_win_srv_2003_r2_enterprise_x64_with_sp2_cd1_x13-06188.iso`, `en_win_srv_2003_r2_enterprise_x64_with_sp2_vl_cd1_x13-48614.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_cd1_x13-05757.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_vl_cd1_x13-47808.iso`, `en_win_xp_pro_x64_with_sp2_vl_x13-41611.iso`, `en_windows_server_2003_sp2_debug_checked_build_x64.exe`, `en_windows_server_2003_sp2_x64_cd.iso` |
| 6C | BINK2002 | 9 media (full list in `txt/6C.txt`) |
| 6D | BINK2002 | 9 media (full list in `txt/6D.txt`) |
| 6E | BINK2002 | 112 media (full list in `txt/6E.txt`) |
| 6F | BINK2002 | 112 media (full list in `txt/6F.txt`) |
| 70 | BINK2002 | 98 media (full list in `txt/70.txt`) |
| 71 | BINK2002 | 98 media (full list in `txt/71.txt`) |
| 72 | BINK2002 | 101 media (full list in `txt/72.txt`) |
| 73 | BINK2002 | 101 media (full list in `txt/73.txt`) |
| 74 | BINK2002 | 142 media (full list in `txt/74.txt`) |
| 75 | BINK2002 | 142 media (full list in `txt/75.txt`) |
| 76 | BINK2002 | 95 media (full list in `txt/76.txt`) |
| 77 | BINK2002 | 95 media (full list in `txt/77.txt`) |
| 78 | BINK2002 | 75 media (full list in `txt/78.txt`) |
| 79 | BINK2002 | 75 media (full list in `txt/79.txt`) |
| 7C | BINK2002 | 95 media (full list in `txt/7C.txt`) |
| 7D | BINK2002 | 95 media (full list in `txt/7D.txt`) |
| 7E | BINK2002 | 95 media (full list in `txt/7E.txt`) |
| 7F | BINK2002 | 95 media (full list in `txt/7F.txt`) |
| 80 | BINK2002 | 95 media (full list in `txt/80.txt`) |
| 81 | BINK2002 | 95 media (full list in `txt/81.txt`) |
| 82 | BINK2002 | 95 media (full list in `txt/82.txt`) |
| 83 | BINK2002 | 95 media (full list in `txt/83.txt`) |
| 84 | BINK2002 | 95 media (full list in `txt/84.txt`) |
| 85 | BINK2002 | 95 media (full list in `txt/85.txt`) |
| 86 | BINK2002 | 95 media (full list in `txt/86.txt`) |
| 87 | BINK2002 | 95 media (full list in `txt/87.txt`) |
| 88 | BINK2002 | 95 media (full list in `txt/88.txt`) |
| 89 | BINK2002 | 95 media (full list in `txt/89.txt`) |

## Questionable

`questionable/` holds 7 BINK1998-layout images that are not part of the main set. They pass every hard validation gate, but carry 35 hash bits and 69 signature bits where every BINK1998 image has 28 and 55 (the `bit_lengths_are_family_values` report fails). They were found in Terminal Services licensing components (`lserver.dll`, `lserver.exe`, `lrwizdll.dll`) on Windows Server 2003 to 2022 media.

Only two distinct keys are involved: each appears under several identifiers with identical curve and key parameters. Files are named `<identifier>-<key>`, where `<key>` is the first 8 hex digits of the SHA-1 of the seven curve and key parameters. The folder uses the same layout as the root (`bins/`, `json/`, `txt/`, `binks.csv`); see `questionable/README.md`.

## License

[The Unlicense](LICENSE): public domain, do whatever you want. This covers the compilation, the formatting and the documentation in this repo. It cannot grant rights to the underlying key material, which was extracted from Microsoft software.
