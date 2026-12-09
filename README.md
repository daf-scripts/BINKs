# BINKs

Extracted BINK (product-key public key) records, one per BINK id, in two layouts: BINK1998 and BINK2002.

## Layout

```
binks.csv      one row per BINK, every field in one table
bins/XX.bin    raw BINK image as read from the source
json/XX.json   structured record: fields, interpretation, validation, sources
txt/XX.txt     human-readable report of the same record
```

`XX` is the BINK id as two uppercase hex digits (`00`–`89`). The same id names the file in all three folders and the `id` column in `binks.csv`. Ids are not contiguous; 97 are present.

## Families

| Family   | Ids       | Count | Image bytes | `sizeof(BINKEY)` | Header DWORDs | Parameter bits | Hash / sig bits | Auth / PID bits | Version stamp |
|----------|-----------|-------|-------------|------------------|---------------|----------------|-----------------|-----------------|---------------|
| BINK1998 | `00`–`33` | 41    | 368         | 364              | 7             | 384            | 28 / 55         | —               | 1998-02-06    |
| BINK2002 | `40`–`89` | 56    | 488         | 484              | 9             | 512            | 31 / 62         | 10 / 20         | 2002-04-20    |

BINK1998 is the 98/ME/NT/2000/XP x86 key format; BINK2002 is the Server 2003 / XP x64 format. Every curve has the form y² = x³ + x (mod p), with j-invariant 1728.

## Summary

One row per BINK. Products are summarized from the ISO names in `sources`; see [Sources](#sources) for the full ISO lists.

| ID_HEX | ID_DECIMAL | Layout | Checksum Passed | ISOs | Products |
|--------|-----------:|--------|-----------------|-----:|----------|
| 00 | 0 | BINK1998 | Yes | 2 | Speech Server 2004 R2 |
| 01 | 1 | BINK1998 | Yes | 0 | — |
| 02 | 2 | BINK1998 | Yes | 0 | — |
| 03 | 3 | BINK1998 | Yes | 0 | — |
| 04 | 4 | BINK1998 | Yes | 0 | — |
| 05 | 5 | BINK1998 | Yes | 0 | — |
| 06 | 6 | BINK1998 | Yes | 0 | — |
| 07 | 7 | BINK1998 | Yes | 0 | — |
| 08 | 8 | BINK1998 | Yes | 17 | BizTalk Server 2006/2009/2010/2013, Speech Server 2004 R2 |
| 09 | 9 | BINK1998 | Yes | 15 | BizTalk Server 2006/2009/2010/2013 |
| 0A | 10 | BINK1998 | Yes | 3 | Dynamics CRM 4.0, Speech Server 2004 R2 |
| 0B | 11 | BINK1998 | Yes | 0 | — |
| 0C | 12 | BINK1998 | Yes | 0 | — |
| 0D | 13 | BINK1998 | Yes | 1 | POSReady |
| 0E | 14 | BINK1998 | Yes | 0 | — |
| 0F | 15 | BINK1998 | Yes | 0 | — |
| 10 | 16 | BINK1998 | Yes | 0 | — |
| 12 | 18 | BINK1998 | Yes | 0 | — |
| 13 | 19 | BINK1998 | Yes | 3 | Dynamics CRM 4.0, Speech Server 2004 R2 |
| 18 | 24 | BINK1998 | Yes | 0 | — |
| 19 | 25 | BINK1998 | Yes | 0 | — |
| 1C | 28 | BINK1998 | Yes | 0 | — |
| 1D | 29 | BINK1998 | Yes | 0 | — |
| 20 | 32 | BINK1998 | Yes | 2 | CRM 3.0 |
| 21 | 33 | BINK1998 | Yes | 2 | CRM 3.0 |
| 22 | 34 | BINK1998 | Yes | 2 | CRM 3.0 |
| 23 | 35 | BINK1998 | Yes | 2 | CRM 3.0 |
| 24 | 36 | BINK1998 | Yes | 2 | CRM 3.0 |
| 25 | 37 | BINK1998 | Yes | 2 | CRM 3.0 |
| 28 | 40 | BINK1998 | Yes | 1 | SBS 2003 R2 |
| 29 | 41 | BINK1998 | Yes | 1 | SBS 2003 R2 |
| 2A | 42 | BINK1998 | Yes | 8 | SBS 2003 R2, Windows XP Home |
| 2B | 43 | BINK1998 | Yes | 8 | SBS 2003 R2, Windows XP Home |
| 2C | 44 | BINK1998 | Yes | 11 | SBS 2003 R2, Windows XP Media Center, Windows XP Professional, Windows XP Tablet PC |
| 2D | 45 | BINK1998 | Yes | 11 | SBS 2003 R2, Windows XP Media Center, Windows XP Professional, Windows XP Tablet PC |
| 2E | 46 | BINK1998 | Yes | 9 | SBS 2003 R2, Windows XP Professional, Windows XP Tablet PC |
| 2F | 47 | BINK1998 | Yes | 7 | SBS 2003 R2, Windows XP Professional, Windows XP Tablet PC |
| 30 | 48 | BINK1998 | Yes | 0 | — |
| 31 | 49 | BINK1998 | Yes | 0 | — |
| 32 | 50 | BINK1998 | Yes | 0 | — |
| 33 | 51 | BINK1998 | Yes | 0 | — |
| 40 | 64 | BINK2002 | Yes | 1 | `en_win_adv_svr_1.2` (unidentified) |
| 41 | 65 | BINK2002 | Yes | 1 | `en_win_adv_svr_1.2` (unidentified) |
| 42 | 66 | BINK2002 | Yes | 0 | — |
| 43 | 67 | BINK2002 | Yes | 0 | — |
| 44 | 68 | BINK2002 | Yes | 0 | — |
| 45 | 69 | BINK2002 | Yes | 0 | — |
| 46 | 70 | BINK2002 | Yes | 0 | — |
| 47 | 71 | BINK2002 | Yes | 0 | — |
| 50 | 80 | BINK2002 | Yes | 0 | — |
| 51 | 81 | BINK2002 | Yes | 0 | — |
| 52 | 82 | BINK2002 | Yes | 3 | MDOP 2010, Virtual Server 2005 R2 |
| 53 | 83 | BINK2002 | Yes | 2 | MDOP 2010 |
| 54 | 84 | BINK2002 | Yes | 24 | SBS 2003 R2, Windows Home Server, Windows Server 2003, Windows Server 2003 IA64, Windows Server 2003 R2, Windows XP 64-Bit (IA64) |
| 55 | 85 | BINK2002 | Yes | 24 | SBS 2003 R2, Windows Home Server, Windows Server 2003, Windows Server 2003 IA64, Windows Server 2003 R2, Windows XP 64-Bit (IA64) |
| 56 | 86 | BINK2002 | Yes | 11 | Windows Home Server, Windows Server 2003, Windows Server 2003 R2 |
| 57 | 87 | BINK2002 | Yes | 11 | Windows Home Server, Windows Server 2003, Windows Server 2003 R2 |
| 58 | 88 | BINK2002 | Yes | 15 | SBS 2003 R2, Windows Home Server, Windows Server 2003, Windows Server 2003 R2 |
| 59 | 89 | BINK2002 | Yes | 15 | SBS 2003 R2, Windows Home Server, Windows Server 2003, Windows Server 2003 R2 |
| 5A | 90 | BINK2002 | Yes | 21 | Windows Home Server, Windows Server 2003, Windows Server 2003 IA64, Windows Server 2003 R2 |
| 5B | 91 | BINK2002 | Yes | 21 | Windows Home Server, Windows Server 2003, Windows Server 2003 IA64, Windows Server 2003 R2 |
| 64 | 100 | BINK2002 | Yes | 9 | Windows Server 2003 R2 x64, Windows Server 2003 x64, Windows XP Professional x64 |
| 65 | 101 | BINK2002 | Yes | 9 | Windows Server 2003 R2 x64, Windows Server 2003 x64, Windows XP Professional x64 |
| 66 | 102 | BINK2002 | Yes | 2 | Windows XP Professional x64 |
| 67 | 103 | BINK2002 | Yes | 2 | Windows XP Professional x64 |
| 68 | 104 | BINK2002 | Yes | 5 | Windows Server 2003 R2 x64, Windows Server 2003 x64 |
| 69 | 105 | BINK2002 | Yes | 5 | Windows Server 2003 R2 x64, Windows Server 2003 x64 |
| 6A | 106 | BINK2002 | Yes | 4 | Windows Server 2003 R2 x64, Windows XP Professional x64 |
| 6B | 107 | BINK2002 | Yes | 4 | Windows Server 2003 R2 x64, Windows XP Professional x64 |
| 6C | 108 | BINK2002 | Yes | 5 | Windows Server 2003 R2 x64, Windows Server 2003 x64 |
| 6D | 109 | BINK2002 | Yes | 5 | Windows Server 2003 R2 x64, Windows Server 2003 x64 |
| 6E | 110 | BINK2002 | Yes | 3 | ISA Server 2004, ISA Server 2006 |
| 6F | 111 | BINK2002 | Yes | 3 | ISA Server 2004, ISA Server 2006 |
| 70 | 112 | BINK2002 | Yes | 3 | ISA Server 2004, ISA Server 2006 |
| 71 | 113 | BINK2002 | Yes | 3 | ISA Server 2004, ISA Server 2006 |
| 72 | 114 | BINK2002 | Yes | 3 | ISA Server 2004, ISA Server 2006 |
| 73 | 115 | BINK2002 | Yes | 3 | ISA Server 2004, ISA Server 2006 |
| 74 | 116 | BINK2002 | Yes | 10 | ISA Server 2004, ISA Server 2006, Office 2007 |
| 75 | 117 | BINK2002 | Yes | 10 | ISA Server 2004, ISA Server 2006, Office 2007 |
| 76 | 118 | BINK2002 | Yes | 7 | Office 2007 |
| 77 | 119 | BINK2002 | Yes | 7 | Office 2007 |
| 78 | 120 | BINK2002 | Yes | 4 | SCCM 2007, System Center Essentials 2007 |
| 79 | 121 | BINK2002 | Yes | 4 | SCCM 2007, System Center Essentials 2007 |
| 7C | 124 | BINK2002 | Yes | 7 | Office 2007 |
| 7D | 125 | BINK2002 | Yes | 7 | Office 2007 |
| 7E | 126 | BINK2002 | Yes | 7 | Office 2007 |
| 7F | 127 | BINK2002 | Yes | 7 | Office 2007 |
| 80 | 128 | BINK2002 | Yes | 7 | Office 2007 |
| 81 | 129 | BINK2002 | Yes | 7 | Office 2007 |
| 82 | 130 | BINK2002 | Yes | 7 | Office 2007 |
| 83 | 131 | BINK2002 | Yes | 7 | Office 2007 |
| 84 | 132 | BINK2002 | Yes | 7 | Office 2007 |
| 85 | 133 | BINK2002 | Yes | 7 | Office 2007 |
| 86 | 134 | BINK2002 | Yes | 7 | Office 2007 |
| 87 | 135 | BINK2002 | Yes | 7 | Office 2007 |
| 88 | 136 | BINK2002 | Yes | 7 | Office 2007 |
| 89 | 137 | BINK2002 | Yes | 7 | Office 2007 |

## Record contents

`bins/XX.bin` is the BINK image exactly as extracted: little-endian DWORDs. The header holds the identifier, `sizeof(BINKEY)`, header DWORD count, checksum, version, key DWORD count, hash bits, signature bits and, on BINK2002 only, auth bits and PID bits. Seven curve parameters follow: p, a, b, Gx, Gy, Kx, Ky.

`json/XX.json` has three top-level sections:

- `extraction`: `id`, `sources`, `image_bytes`, and `fields`, which gives each header value and curve parameter with its offset, category, `dec` and `hex`.
- `interpretation`: layout, family, parameter bits, version date, field size and p mod 4, curve equation, j-invariant and class, and key payload bit budget. These are derived from the image alone.
- `validation`: `gates` (hard checks; a single failure rejects the image), `reports` (soft checks, which never reject), and the overall `verdict`.

`txt/XX.txt` renders the same data as a report: the header table, the curve parameters in hex and decimal, the interpretation, the gate and report results, and the sources.

`binks.csv` flattens the header fields, curve parameters (decimal and `_hex`), family, version date (`created`), sources, and validation summary (`gates_passed`, `reports_failed`) into one row per BINK, sorted by `id`. Fields that do not apply to a family are written as `null`.

## Sources

A BINK's sources are the installation ISOs it was found on: 115 distinct ISOs across 68 BINKs. Only the ISO name is recorded, never the path inside it. Names always end in `.iso`, and each BINK lists them sorted with no repeats.

The same list appears in three places:

| Where | Field | Format |
|-------|-------|--------|
| `json/XX.json` | `extraction.sources` | JSON array |
| `txt/XX.txt` | `sources (N) :` block at the end | numbered list |
| `binks.csv` | `sources` column | names joined with ` \| ` |

29 BINKs have no sources (`—` in the [Summary](#summary)). They were only extracted from standalone files, such as PIDGEN DLLs, not from a known disc image: `01`–`07`, `0B`, `0C`, `0E`, `0F`, `10`, `12`, `18`, `19`, `1C`, `1D`, `30`–`33`, `42`–`47`, `50`, `51`.

The two tables below give the same data in both directions. The Products column in the [Summary](#summary) is a hand-written grouping of these ISO names.

### By ISO (115)

| ISO | BINK ids |
|-----|----------|
| `POSREADY.iso` | 0D |
| `en_biztalk_2006_adapters_for_host_systems_x12-95070.iso` | 08, 09 |
| `en_biztalk_server_2006_accel_hipaa_ent_33.iso` | 08, 09 |
| `en_biztalk_server_2006_accel_hipaa_sta_33.iso` | 08, 09 |
| `en_biztalk_server_2006_accel_rosettanet_ent_33.iso` | 08, 09 |
| `en_biztalk_server_2006_accel_rosettanet_sta_33.iso` | 08, 09 |
| `en_biztalk_server_2006_accel_swift_ent_23.iso` | 08, 09 |
| `en_biztalk_server_2006_accel_swift_sta_23.iso` | 08, 09 |
| `en_biztalk_server_2006_dev.iso` | 08, 09 |
| `en_biztalk_server_2006_ent.iso` | 08, 09 |
| `en_biztalk_server_2009_branch_edition_x86_and_x64_dvd_x15-46791.iso` | 08, 09 |
| `en_biztalk_server_2009_developer_edition_x86_and_x64_dvd_x15-46936.iso` | 08, 09 |
| `en_biztalk_server_2009_enterprise_edition_x86_and_x64_dvd_x15-46665.iso` | 08, 09 |
| `en_biztalk_server_2009_standard_edition_x86_and_x64_dvd_x15-48720.iso` | 08, 09 |
| `en_biztalk_server_2010_branch_edition_x86_x64_dvd_567456.iso` | 08, 09 |
| `en_biztalk_server_2013_branch_edition_x86_x64_dvd_3195515.iso` | 08, 09 |
| `en_crm_3_professional_cd1_x13-18486.iso` | 20, 21, 22, 23, 24, 25 |
| `en_crm_3_smallbusiness_cd1_x13-18486.iso` | 20, 21, 22, 23, 24, 25 |
| `en_dynamics_crm_4.0_enterprise_professional_workgroup_x86_dvd_x14-23908.iso` | 0A, 13 |
| `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_isa_2004_ent.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_isa_2004_std.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_isa_server_2006_ent_x12-76210.iso` | 6E, 6F, 70, 71, 72, 73, 74, 75 |
| `en_microsoft_desktop_optimization_pack_2010_refresh_x86_x64_dvd_503264.iso` | 52, 53 |
| `en_microsoft_desktop_optimization_pack_2010_x86_x64_dvd_x16-58156.iso` | 52, 53 |
| `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_access_2007_cd_x12-19202.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_enterprise_2007_dvd_vl_x12-19574.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_enterprise_2007_united_states_x86_cd_481472.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_ultimate_2007_dvd_x12-22244.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` | 74, 75, 76, 77, 7C, 7D, 7E, 7F, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89 |
| `en_sbs_2003_r2_cd2.iso` | 54, 55, 58, 59 |
| `en_sbs_2003_r2_cd3.iso` | 28, 29, 2A, 2B, 2C, 2D, 2E, 2F |
| `en_sce_2007_dvd_x13-65235.iso` | 78, 79 |
| `en_speech_server_2004_r2_ent.iso` | 00, 08, 0A, 13 |
| `en_speech_server_2004_r2_std.iso` | 00, 08, 0A, 13 |
| `en_system_center_configuration_manager_2007_50571.iso` | 78, 79 |
| `en_system_center_configuration_manager_2007_with_service_pack_1_x86_dvd_x14-66461.iso` | 78, 79 |
| `en_system_center_configuration_manager_2007_with_sp2_x86_dvd_447809.iso` | 78, 79 |
| `en_virtual_server_2005_r2_enterprise_x64.iso` | 52 |
| `en_win_adv_svr_1.2.iso` | 40, 41 |
| `en_win_srv_2003_r2_datacenter_vl_cd1_x12-96003.iso` | 5A, 5B |
| `en_win_srv_2003_r2_datacenter_with_sp2_vl_cd1_x13-46616.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_srv_2003_r2_datacenter_x64_vl_cd1_x12-96000.iso` | 64, 65 |
| `en_win_srv_2003_r2_datacenter_x64_with_sp2_vl_cd1_x13-47474.iso` | 64, 65, 6A, 6B |
| `en_win_srv_2003_r2_enterprise_cd1.iso` | 54, 55, 58, 59 |
| `en_win_srv_2003_r2_enterprise_kn_cd1_x12-69131.iso` | 54, 55, 56, 57, 58, 59 |
| `en_win_srv_2003_r2_enterprise_kn_vl_cd1_x13-01618.iso` | 56, 57, 5A, 5B |
| `en_win_srv_2003_r2_enterprise_kn_with_sp2_cd1_x13-13664.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_srv_2003_r2_enterprise_vl_cd1.iso` | 5A, 5B |
| `en_win_srv_2003_r2_enterprise_with_sp2_cd1_x13-05460.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_srv_2003_r2_standard_kn_vl_cd1_x13-01616.iso` | 56, 57, 5A, 5B |
| `en_win_srv_2003_r2_standard_kn_with_sp2_cd1_x13-13924.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_srv_2003_r2_standard_vl_cd1.iso` | 5A, 5B |
| `en_win_srv_2003_r2_standard_with_sp2_cd1_x13-04790.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_srv_2003_r2_standard_with_sp2_vl_cd1x13-46600.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_win_srv_2003_r2_standard_x64_cd1.iso` | 68, 69, 6C, 6D |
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
| `en_windows_2003_enterprise_64bit_chk.iso` | 54, 55 |
| `en_windows_home_server_installation_disc_x86_dvd_x14-24276.iso` | 54, 55, 56, 57, 58, 59, 5A, 5B |
| `en_windows_server_2003_datacenter_wsp1_ia64_dvd_vl_x13-33839.iso` | 5A, 5B |
| `en_windows_server_2003_enterprise.iso` | 54, 55 |
| `en_windows_server_2003_enterprise_64bit.iso` | 54, 55 |
| `en_windows_server_2003_enterprise_chk.iso` | 54, 55 |
| `en_windows_server_2003_enterprise_vl.iso` | 5A, 5B |
| `en_windows_server_2003_enterprise_x64.iso` | 68, 69, 6C, 6D |
| `en_windows_server_2003_enterprise_x64_chk.iso` | 68, 69, 6C, 6D |
| `en_windows_server_2003_standard.iso` | 54, 55 |
| `en_windows_server_2003_standard_vl.iso` | 5A, 5B |
| `en_windows_server_2003_standard_x64.iso` | 68, 69, 6C, 6D |
| `en_windows_server_2003_web.iso` | 54, 55 |
| `en_windows_server_2003_web_vl.iso` | 5A, 5B |
| `en_windows_server_2003_with_sp1_enterprise.iso` | 54, 55, 58, 59 |
| `en_windows_server_2003_with_sp1_enterprise_chk.iso` | 54, 55, 58, 59 |
| `en_windows_server_2003_with_sp1_enterprise_ia64_chk_dvd.iso` | 54, 55 |
| `en_windows_server_2003_with_sp1_enterprise_ia64_dvd.iso` | 54, 55 |
| `en_windows_server_2003_with_sp1_standard.iso` | 54, 55, 58, 59 |
| `en_windows_server_2003_with_sp1_web.iso` | 54, 55, 58, 59 |
| `en_windows_xp_home_k_with_service_pack_3_x86_cd_x14-92386.iso` | 2A, 2B |
| `en_windows_xp_home_kn_with_service_pack_3_x86_cd_x14-92388.iso` | 2A, 2B |
| `en_windows_xp_home_n_with_service_pack_3_x86_cd_x14-92393.iso` | 2A, 2B |
| `en_windows_xp_home_with_service_pack_3_x86_cd_x14-92413.iso` | 2A, 2B |
| `en_windows_xp_pro_64bit.iso` | 54, 55 |
| `en_windows_xp_professional_k_with_service_pack_3_x86_cd_x14-92430.iso` | 2C, 2D, 2E |
| `en_windows_xp_professional_kn_with_service_pack_3_x86_cd_x14-92432.iso` | 2C, 2D, 2E |
| `en_windows_xp_professional_n_with_service_pack_3_x86_cd_vl_x14-78118.iso` | 2E, 2F |
| `en_windows_xp_professional_n_with_service_pack_3_x86_cd_x14-92445.iso` | 2C, 2D |
| `en_windows_xp_professional_with_service_pack_3_x86_cd_vl_x14-73974.iso` | 2E, 2F |
| `en_windows_xp_professional_with_service_pack_3_x86_cd_x14-80428.iso` | 2C, 2D |
| `en_windows_xp_professional_x64.iso` | 66, 67 |
| `en_windows_xp_professional_x64_chk.iso` | 66, 67 |
| `en_winxp_home_with_sp2.iso` | 2A, 2B |
| `en_winxp_home_x86_build2600.iso` | 2A, 2B |
| `en_winxp_mce_2005_cd1.iso` | 2C, 2D |
| `en_winxp_mce_cd1.iso` | 2C, 2D |
| `en_winxp_pro_with_sp2.iso` | 2C, 2D |
| `en_winxp_sp1a_tablet_pc_cd1.iso` | 2C, 2D |
| `en_winxp_tablet_2005_cd1.iso` | 2C, 2D |
| `en_winxp_tablet_vl_cd1.iso` | 2E, 2F |
| `en_ws_2003_ent_sp1_vl.iso` | 5A, 5B |
| `en_ws_2003_ent_x64_vl.iso` | 64, 65 |
| `en_ws_2003_std_sp1_vl.iso` | 5A, 5B |
| `en_ws_2003_std_x64_vl.iso` | 64, 65 |
| `en_ws_2003_web_sp1_vl.iso` | 5A, 5B |
| `en_ws_2003_with_sp1_itanium_vl.iso` | 5A, 5B |

### By BINK id (97)

| Id | Family | ISOs |
|----|--------|------|
| 00 | BINK1998 | `en_speech_server_2004_r2_ent.iso`, `en_speech_server_2004_r2_std.iso` |
| 01 | BINK1998 | — |
| 02 | BINK1998 | — |
| 03 | BINK1998 | — |
| 04 | BINK1998 | — |
| 05 | BINK1998 | — |
| 06 | BINK1998 | — |
| 07 | BINK1998 | — |
| 08 | BINK1998 | `en_biztalk_2006_adapters_for_host_systems_x12-95070.iso`, `en_biztalk_server_2006_accel_hipaa_ent_33.iso`, `en_biztalk_server_2006_accel_hipaa_sta_33.iso`, `en_biztalk_server_2006_accel_rosettanet_ent_33.iso`, `en_biztalk_server_2006_accel_rosettanet_sta_33.iso`, `en_biztalk_server_2006_accel_swift_ent_23.iso`, `en_biztalk_server_2006_accel_swift_sta_23.iso`, `en_biztalk_server_2006_dev.iso`, `en_biztalk_server_2006_ent.iso`, `en_biztalk_server_2009_branch_edition_x86_and_x64_dvd_x15-46791.iso`, `en_biztalk_server_2009_developer_edition_x86_and_x64_dvd_x15-46936.iso`, `en_biztalk_server_2009_enterprise_edition_x86_and_x64_dvd_x15-46665.iso`, `en_biztalk_server_2009_standard_edition_x86_and_x64_dvd_x15-48720.iso`, `en_biztalk_server_2010_branch_edition_x86_x64_dvd_567456.iso`, `en_biztalk_server_2013_branch_edition_x86_x64_dvd_3195515.iso`, `en_speech_server_2004_r2_ent.iso`, `en_speech_server_2004_r2_std.iso` |
| 09 | BINK1998 | `en_biztalk_2006_adapters_for_host_systems_x12-95070.iso`, `en_biztalk_server_2006_accel_hipaa_ent_33.iso`, `en_biztalk_server_2006_accel_hipaa_sta_33.iso`, `en_biztalk_server_2006_accel_rosettanet_ent_33.iso`, `en_biztalk_server_2006_accel_rosettanet_sta_33.iso`, `en_biztalk_server_2006_accel_swift_ent_23.iso`, `en_biztalk_server_2006_accel_swift_sta_23.iso`, `en_biztalk_server_2006_dev.iso`, `en_biztalk_server_2006_ent.iso`, `en_biztalk_server_2009_branch_edition_x86_and_x64_dvd_x15-46791.iso`, `en_biztalk_server_2009_developer_edition_x86_and_x64_dvd_x15-46936.iso`, `en_biztalk_server_2009_enterprise_edition_x86_and_x64_dvd_x15-46665.iso`, `en_biztalk_server_2009_standard_edition_x86_and_x64_dvd_x15-48720.iso`, `en_biztalk_server_2010_branch_edition_x86_x64_dvd_567456.iso`, `en_biztalk_server_2013_branch_edition_x86_x64_dvd_3195515.iso` |
| 0A | BINK1998 | `en_dynamics_crm_4.0_enterprise_professional_workgroup_x86_dvd_x14-23908.iso`, `en_speech_server_2004_r2_ent.iso`, `en_speech_server_2004_r2_std.iso` |
| 0B | BINK1998 | — |
| 0C | BINK1998 | — |
| 0D | BINK1998 | `POSREADY.iso` |
| 0E | BINK1998 | — |
| 0F | BINK1998 | — |
| 10 | BINK1998 | — |
| 12 | BINK1998 | — |
| 13 | BINK1998 | `en_dynamics_crm_4.0_enterprise_professional_workgroup_x86_dvd_x14-23908.iso`, `en_speech_server_2004_r2_ent.iso`, `en_speech_server_2004_r2_std.iso` |
| 18 | BINK1998 | — |
| 19 | BINK1998 | — |
| 1C | BINK1998 | — |
| 1D | BINK1998 | — |
| 20 | BINK1998 | `en_crm_3_professional_cd1_x13-18486.iso`, `en_crm_3_smallbusiness_cd1_x13-18486.iso` |
| 21 | BINK1998 | `en_crm_3_professional_cd1_x13-18486.iso`, `en_crm_3_smallbusiness_cd1_x13-18486.iso` |
| 22 | BINK1998 | `en_crm_3_professional_cd1_x13-18486.iso`, `en_crm_3_smallbusiness_cd1_x13-18486.iso` |
| 23 | BINK1998 | `en_crm_3_professional_cd1_x13-18486.iso`, `en_crm_3_smallbusiness_cd1_x13-18486.iso` |
| 24 | BINK1998 | `en_crm_3_professional_cd1_x13-18486.iso`, `en_crm_3_smallbusiness_cd1_x13-18486.iso` |
| 25 | BINK1998 | `en_crm_3_professional_cd1_x13-18486.iso`, `en_crm_3_smallbusiness_cd1_x13-18486.iso` |
| 28 | BINK1998 | `en_sbs_2003_r2_cd3.iso` |
| 29 | BINK1998 | `en_sbs_2003_r2_cd3.iso` |
| 2A | BINK1998 | `en_sbs_2003_r2_cd3.iso`, `en_win_xp_home_ed_n.iso`, `en_windows_xp_home_k_with_service_pack_3_x86_cd_x14-92386.iso`, `en_windows_xp_home_kn_with_service_pack_3_x86_cd_x14-92388.iso`, `en_windows_xp_home_n_with_service_pack_3_x86_cd_x14-92393.iso`, `en_windows_xp_home_with_service_pack_3_x86_cd_x14-92413.iso`, `en_winxp_home_with_sp2.iso`, `en_winxp_home_x86_build2600.iso` |
| 2B | BINK1998 | `en_sbs_2003_r2_cd3.iso`, `en_win_xp_home_ed_n.iso`, `en_windows_xp_home_k_with_service_pack_3_x86_cd_x14-92386.iso`, `en_windows_xp_home_kn_with_service_pack_3_x86_cd_x14-92388.iso`, `en_windows_xp_home_n_with_service_pack_3_x86_cd_x14-92393.iso`, `en_windows_xp_home_with_service_pack_3_x86_cd_x14-92413.iso`, `en_winxp_home_with_sp2.iso`, `en_winxp_home_x86_build2600.iso` |
| 2C | BINK1998 | `en_sbs_2003_r2_cd3.iso`, `en_win_xp_pro_n.iso`, `en_windows_xp_professional_k_with_service_pack_3_x86_cd_x14-92430.iso`, `en_windows_xp_professional_kn_with_service_pack_3_x86_cd_x14-92432.iso`, `en_windows_xp_professional_n_with_service_pack_3_x86_cd_x14-92445.iso`, `en_windows_xp_professional_with_service_pack_3_x86_cd_x14-80428.iso`, `en_winxp_mce_2005_cd1.iso`, `en_winxp_mce_cd1.iso`, `en_winxp_pro_with_sp2.iso`, `en_winxp_sp1a_tablet_pc_cd1.iso`, `en_winxp_tablet_2005_cd1.iso` |
| 2D | BINK1998 | `en_sbs_2003_r2_cd3.iso`, `en_win_xp_pro_n.iso`, `en_windows_xp_professional_k_with_service_pack_3_x86_cd_x14-92430.iso`, `en_windows_xp_professional_kn_with_service_pack_3_x86_cd_x14-92432.iso`, `en_windows_xp_professional_n_with_service_pack_3_x86_cd_x14-92445.iso`, `en_windows_xp_professional_with_service_pack_3_x86_cd_x14-80428.iso`, `en_winxp_mce_2005_cd1.iso`, `en_winxp_mce_cd1.iso`, `en_winxp_pro_with_sp2.iso`, `en_winxp_sp1a_tablet_pc_cd1.iso`, `en_winxp_tablet_2005_cd1.iso` |
| 2E | BINK1998 | `en_sbs_2003_r2_cd3.iso`, `en_win_xp_pro_n_vl.iso`, `en_win_xp_pro_with_sp2_vl.iso`, `en_win_xp_tabletpc_2005_disc1_vl.iso`, `en_windows_xp_professional_k_with_service_pack_3_x86_cd_x14-92430.iso`, `en_windows_xp_professional_kn_with_service_pack_3_x86_cd_x14-92432.iso`, `en_windows_xp_professional_n_with_service_pack_3_x86_cd_vl_x14-78118.iso`, `en_windows_xp_professional_with_service_pack_3_x86_cd_vl_x14-73974.iso`, `en_winxp_tablet_vl_cd1.iso` |
| 2F | BINK1998 | `en_sbs_2003_r2_cd3.iso`, `en_win_xp_pro_n_vl.iso`, `en_win_xp_pro_with_sp2_vl.iso`, `en_win_xp_tabletpc_2005_disc1_vl.iso`, `en_windows_xp_professional_n_with_service_pack_3_x86_cd_vl_x14-78118.iso`, `en_windows_xp_professional_with_service_pack_3_x86_cd_vl_x14-73974.iso`, `en_winxp_tablet_vl_cd1.iso` |
| 30 | BINK1998 | — |
| 31 | BINK1998 | — |
| 32 | BINK1998 | — |
| 33 | BINK1998 | — |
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
| 52 | BINK2002 | `en_microsoft_desktop_optimization_pack_2010_refresh_x86_x64_dvd_503264.iso`, `en_microsoft_desktop_optimization_pack_2010_x86_x64_dvd_x16-58156.iso`, `en_virtual_server_2005_r2_enterprise_x64.iso` |
| 53 | BINK2002 | `en_microsoft_desktop_optimization_pack_2010_refresh_x86_x64_dvd_503264.iso`, `en_microsoft_desktop_optimization_pack_2010_x86_x64_dvd_x16-58156.iso` |
| 54 | BINK2002 | `en_sbs_2003_r2_cd2.iso`, `en_win_srv_2003_r2_datacenter_with_sp2_vl_cd1_x13-46616.iso`, `en_win_srv_2003_r2_enterprise_cd1.iso`, `en_win_srv_2003_r2_enterprise_kn_cd1_x12-69131.iso`, `en_win_srv_2003_r2_enterprise_kn_with_sp2_cd1_x13-13664.iso`, `en_win_srv_2003_r2_enterprise_with_sp2_cd1_x13-05460.iso`, `en_win_srv_2003_r2_standard_kn_with_sp2_cd1_x13-13924.iso`, `en_win_srv_2003_r2_standard_with_sp2_cd1_x13-04790.iso`, `en_win_srv_2003_r2_standard_with_sp2_vl_cd1x13-46600.iso`, `en_win_srv_2003_web_with_sp2_vl_x13-42999.iso`, `en_windows_2003_enterprise_64bit_chk.iso`, `en_windows_home_server_installation_disc_x86_dvd_x14-24276.iso`, `en_windows_server_2003_enterprise.iso`, `en_windows_server_2003_enterprise_64bit.iso`, `en_windows_server_2003_enterprise_chk.iso`, `en_windows_server_2003_standard.iso`, `en_windows_server_2003_web.iso`, `en_windows_server_2003_with_sp1_enterprise.iso`, `en_windows_server_2003_with_sp1_enterprise_chk.iso`, `en_windows_server_2003_with_sp1_enterprise_ia64_chk_dvd.iso`, `en_windows_server_2003_with_sp1_enterprise_ia64_dvd.iso`, `en_windows_server_2003_with_sp1_standard.iso`, `en_windows_server_2003_with_sp1_web.iso`, `en_windows_xp_pro_64bit.iso` |
| 55 | BINK2002 | `en_sbs_2003_r2_cd2.iso`, `en_win_srv_2003_r2_datacenter_with_sp2_vl_cd1_x13-46616.iso`, `en_win_srv_2003_r2_enterprise_cd1.iso`, `en_win_srv_2003_r2_enterprise_kn_cd1_x12-69131.iso`, `en_win_srv_2003_r2_enterprise_kn_with_sp2_cd1_x13-13664.iso`, `en_win_srv_2003_r2_enterprise_with_sp2_cd1_x13-05460.iso`, `en_win_srv_2003_r2_standard_kn_with_sp2_cd1_x13-13924.iso`, `en_win_srv_2003_r2_standard_with_sp2_cd1_x13-04790.iso`, `en_win_srv_2003_r2_standard_with_sp2_vl_cd1x13-46600.iso`, `en_win_srv_2003_web_with_sp2_vl_x13-42999.iso`, `en_windows_2003_enterprise_64bit_chk.iso`, `en_windows_home_server_installation_disc_x86_dvd_x14-24276.iso`, `en_windows_server_2003_enterprise.iso`, `en_windows_server_2003_enterprise_64bit.iso`, `en_windows_server_2003_enterprise_chk.iso`, `en_windows_server_2003_standard.iso`, `en_windows_server_2003_web.iso`, `en_windows_server_2003_with_sp1_enterprise.iso`, `en_windows_server_2003_with_sp1_enterprise_chk.iso`, `en_windows_server_2003_with_sp1_enterprise_ia64_chk_dvd.iso`, `en_windows_server_2003_with_sp1_enterprise_ia64_dvd.iso`, `en_windows_server_2003_with_sp1_standard.iso`, `en_windows_server_2003_with_sp1_web.iso`, `en_windows_xp_pro_64bit.iso` |
| 56 | BINK2002 | `en_win_srv_2003_r2_datacenter_with_sp2_vl_cd1_x13-46616.iso`, `en_win_srv_2003_r2_enterprise_kn_cd1_x12-69131.iso`, `en_win_srv_2003_r2_enterprise_kn_vl_cd1_x13-01618.iso`, `en_win_srv_2003_r2_enterprise_kn_with_sp2_cd1_x13-13664.iso`, `en_win_srv_2003_r2_enterprise_with_sp2_cd1_x13-05460.iso`, `en_win_srv_2003_r2_standard_kn_vl_cd1_x13-01616.iso`, `en_win_srv_2003_r2_standard_kn_with_sp2_cd1_x13-13924.iso`, `en_win_srv_2003_r2_standard_with_sp2_cd1_x13-04790.iso`, `en_win_srv_2003_r2_standard_with_sp2_vl_cd1x13-46600.iso`, `en_win_srv_2003_web_with_sp2_vl_x13-42999.iso`, `en_windows_home_server_installation_disc_x86_dvd_x14-24276.iso` |
| 57 | BINK2002 | `en_win_srv_2003_r2_datacenter_with_sp2_vl_cd1_x13-46616.iso`, `en_win_srv_2003_r2_enterprise_kn_cd1_x12-69131.iso`, `en_win_srv_2003_r2_enterprise_kn_vl_cd1_x13-01618.iso`, `en_win_srv_2003_r2_enterprise_kn_with_sp2_cd1_x13-13664.iso`, `en_win_srv_2003_r2_enterprise_with_sp2_cd1_x13-05460.iso`, `en_win_srv_2003_r2_standard_kn_vl_cd1_x13-01616.iso`, `en_win_srv_2003_r2_standard_kn_with_sp2_cd1_x13-13924.iso`, `en_win_srv_2003_r2_standard_with_sp2_cd1_x13-04790.iso`, `en_win_srv_2003_r2_standard_with_sp2_vl_cd1x13-46600.iso`, `en_win_srv_2003_web_with_sp2_vl_x13-42999.iso`, `en_windows_home_server_installation_disc_x86_dvd_x14-24276.iso` |
| 58 | BINK2002 | `en_sbs_2003_r2_cd2.iso`, `en_win_srv_2003_r2_datacenter_with_sp2_vl_cd1_x13-46616.iso`, `en_win_srv_2003_r2_enterprise_cd1.iso`, `en_win_srv_2003_r2_enterprise_kn_cd1_x12-69131.iso`, `en_win_srv_2003_r2_enterprise_kn_with_sp2_cd1_x13-13664.iso`, `en_win_srv_2003_r2_enterprise_with_sp2_cd1_x13-05460.iso`, `en_win_srv_2003_r2_standard_kn_with_sp2_cd1_x13-13924.iso`, `en_win_srv_2003_r2_standard_with_sp2_cd1_x13-04790.iso`, `en_win_srv_2003_r2_standard_with_sp2_vl_cd1x13-46600.iso`, `en_win_srv_2003_web_with_sp2_vl_x13-42999.iso`, `en_windows_home_server_installation_disc_x86_dvd_x14-24276.iso`, `en_windows_server_2003_with_sp1_enterprise.iso`, `en_windows_server_2003_with_sp1_enterprise_chk.iso`, `en_windows_server_2003_with_sp1_standard.iso`, `en_windows_server_2003_with_sp1_web.iso` |
| 59 | BINK2002 | `en_sbs_2003_r2_cd2.iso`, `en_win_srv_2003_r2_datacenter_with_sp2_vl_cd1_x13-46616.iso`, `en_win_srv_2003_r2_enterprise_cd1.iso`, `en_win_srv_2003_r2_enterprise_kn_cd1_x12-69131.iso`, `en_win_srv_2003_r2_enterprise_kn_with_sp2_cd1_x13-13664.iso`, `en_win_srv_2003_r2_enterprise_with_sp2_cd1_x13-05460.iso`, `en_win_srv_2003_r2_standard_kn_with_sp2_cd1_x13-13924.iso`, `en_win_srv_2003_r2_standard_with_sp2_cd1_x13-04790.iso`, `en_win_srv_2003_r2_standard_with_sp2_vl_cd1x13-46600.iso`, `en_win_srv_2003_web_with_sp2_vl_x13-42999.iso`, `en_windows_home_server_installation_disc_x86_dvd_x14-24276.iso`, `en_windows_server_2003_with_sp1_enterprise.iso`, `en_windows_server_2003_with_sp1_enterprise_chk.iso`, `en_windows_server_2003_with_sp1_standard.iso`, `en_windows_server_2003_with_sp1_web.iso` |
| 5A | BINK2002 | `en_win_srv_2003_r2_datacenter_vl_cd1_x12-96003.iso`, `en_win_srv_2003_r2_datacenter_with_sp2_vl_cd1_x13-46616.iso`, `en_win_srv_2003_r2_enterprise_kn_vl_cd1_x13-01618.iso`, `en_win_srv_2003_r2_enterprise_kn_with_sp2_cd1_x13-13664.iso`, `en_win_srv_2003_r2_enterprise_vl_cd1.iso`, `en_win_srv_2003_r2_enterprise_with_sp2_cd1_x13-05460.iso`, `en_win_srv_2003_r2_standard_kn_vl_cd1_x13-01616.iso`, `en_win_srv_2003_r2_standard_kn_with_sp2_cd1_x13-13924.iso`, `en_win_srv_2003_r2_standard_vl_cd1.iso`, `en_win_srv_2003_r2_standard_with_sp2_cd1_x13-04790.iso`, `en_win_srv_2003_r2_standard_with_sp2_vl_cd1x13-46600.iso`, `en_win_srv_2003_web_with_sp2_vl_x13-42999.iso`, `en_windows_home_server_installation_disc_x86_dvd_x14-24276.iso`, `en_windows_server_2003_datacenter_wsp1_ia64_dvd_vl_x13-33839.iso`, `en_windows_server_2003_enterprise_vl.iso`, `en_windows_server_2003_standard_vl.iso`, `en_windows_server_2003_web_vl.iso`, `en_ws_2003_ent_sp1_vl.iso`, `en_ws_2003_std_sp1_vl.iso`, `en_ws_2003_web_sp1_vl.iso`, `en_ws_2003_with_sp1_itanium_vl.iso` |
| 5B | BINK2002 | `en_win_srv_2003_r2_datacenter_vl_cd1_x12-96003.iso`, `en_win_srv_2003_r2_datacenter_with_sp2_vl_cd1_x13-46616.iso`, `en_win_srv_2003_r2_enterprise_kn_vl_cd1_x13-01618.iso`, `en_win_srv_2003_r2_enterprise_kn_with_sp2_cd1_x13-13664.iso`, `en_win_srv_2003_r2_enterprise_vl_cd1.iso`, `en_win_srv_2003_r2_enterprise_with_sp2_cd1_x13-05460.iso`, `en_win_srv_2003_r2_standard_kn_vl_cd1_x13-01616.iso`, `en_win_srv_2003_r2_standard_kn_with_sp2_cd1_x13-13924.iso`, `en_win_srv_2003_r2_standard_vl_cd1.iso`, `en_win_srv_2003_r2_standard_with_sp2_cd1_x13-04790.iso`, `en_win_srv_2003_r2_standard_with_sp2_vl_cd1x13-46600.iso`, `en_win_srv_2003_web_with_sp2_vl_x13-42999.iso`, `en_windows_home_server_installation_disc_x86_dvd_x14-24276.iso`, `en_windows_server_2003_datacenter_wsp1_ia64_dvd_vl_x13-33839.iso`, `en_windows_server_2003_enterprise_vl.iso`, `en_windows_server_2003_standard_vl.iso`, `en_windows_server_2003_web_vl.iso`, `en_ws_2003_ent_sp1_vl.iso`, `en_ws_2003_std_sp1_vl.iso`, `en_ws_2003_web_sp1_vl.iso`, `en_ws_2003_with_sp1_itanium_vl.iso` |
| 64 | BINK2002 | `en_win_srv_2003_r2_datacenter_x64_vl_cd1_x12-96000.iso`, `en_win_srv_2003_r2_datacenter_x64_with_sp2_vl_cd1_x13-47474.iso`, `en_win_srv_2003_r2_standard_x64_vl_cd1.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_cd1_x13-05757.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_vl_cd1_x13-47808.iso`, `en_win_xp_pro_x64_vl.iso`, `en_win_xp_pro_x64_with_sp2_vl_x13-41611.iso`, `en_ws_2003_ent_x64_vl.iso`, `en_ws_2003_std_x64_vl.iso` |
| 65 | BINK2002 | `en_win_srv_2003_r2_datacenter_x64_vl_cd1_x12-96000.iso`, `en_win_srv_2003_r2_datacenter_x64_with_sp2_vl_cd1_x13-47474.iso`, `en_win_srv_2003_r2_standard_x64_vl_cd1.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_cd1_x13-05757.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_vl_cd1_x13-47808.iso`, `en_win_xp_pro_x64_vl.iso`, `en_win_xp_pro_x64_with_sp2_vl_x13-41611.iso`, `en_ws_2003_ent_x64_vl.iso`, `en_ws_2003_std_x64_vl.iso` |
| 66 | BINK2002 | `en_windows_xp_professional_x64.iso`, `en_windows_xp_professional_x64_chk.iso` |
| 67 | BINK2002 | `en_windows_xp_professional_x64.iso`, `en_windows_xp_professional_x64_chk.iso` |
| 68 | BINK2002 | `en_win_srv_2003_r2_standard_x64_cd1.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_cd1_x13-05757.iso`, `en_windows_server_2003_enterprise_x64.iso`, `en_windows_server_2003_enterprise_x64_chk.iso`, `en_windows_server_2003_standard_x64.iso` |
| 69 | BINK2002 | `en_win_srv_2003_r2_standard_x64_cd1.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_cd1_x13-05757.iso`, `en_windows_server_2003_enterprise_x64.iso`, `en_windows_server_2003_enterprise_x64_chk.iso`, `en_windows_server_2003_standard_x64.iso` |
| 6A | BINK2002 | `en_win_srv_2003_r2_datacenter_x64_with_sp2_vl_cd1_x13-47474.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_cd1_x13-05757.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_vl_cd1_x13-47808.iso`, `en_win_xp_pro_x64_with_sp2_vl_x13-41611.iso` |
| 6B | BINK2002 | `en_win_srv_2003_r2_datacenter_x64_with_sp2_vl_cd1_x13-47474.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_cd1_x13-05757.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_vl_cd1_x13-47808.iso`, `en_win_xp_pro_x64_with_sp2_vl_x13-41611.iso` |
| 6C | BINK2002 | `en_win_srv_2003_r2_standard_x64_cd1.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_cd1_x13-05757.iso`, `en_windows_server_2003_enterprise_x64.iso`, `en_windows_server_2003_enterprise_x64_chk.iso`, `en_windows_server_2003_standard_x64.iso` |
| 6D | BINK2002 | `en_win_srv_2003_r2_standard_x64_cd1.iso`, `en_win_srv_2003_r2_standard_x64_with_sp2_cd1_x13-05757.iso`, `en_windows_server_2003_enterprise_x64.iso`, `en_windows_server_2003_enterprise_x64_chk.iso`, `en_windows_server_2003_standard_x64.iso` |
| 6E | BINK2002 | `en_isa_2004_ent.iso`, `en_isa_2004_std.iso`, `en_isa_server_2006_ent_x12-76210.iso` |
| 6F | BINK2002 | `en_isa_2004_ent.iso`, `en_isa_2004_std.iso`, `en_isa_server_2006_ent_x12-76210.iso` |
| 70 | BINK2002 | `en_isa_2004_ent.iso`, `en_isa_2004_std.iso`, `en_isa_server_2006_ent_x12-76210.iso` |
| 71 | BINK2002 | `en_isa_2004_ent.iso`, `en_isa_2004_std.iso`, `en_isa_server_2006_ent_x12-76210.iso` |
| 72 | BINK2002 | `en_isa_2004_ent.iso`, `en_isa_2004_std.iso`, `en_isa_server_2006_ent_x12-76210.iso` |
| 73 | BINK2002 | `en_isa_2004_ent.iso`, `en_isa_2004_std.iso`, `en_isa_server_2006_ent_x12-76210.iso` |
| 74 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_isa_2004_ent.iso`, `en_isa_2004_std.iso`, `en_isa_server_2006_ent_x12-76210.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 75 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_isa_2004_ent.iso`, `en_isa_2004_std.iso`, `en_isa_server_2006_ent_x12-76210.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 76 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 77 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 78 | BINK2002 | `en_sce_2007_dvd_x13-65235.iso`, `en_system_center_configuration_manager_2007_50571.iso`, `en_system_center_configuration_manager_2007_with_service_pack_1_x86_dvd_x14-66461.iso`, `en_system_center_configuration_manager_2007_with_sp2_x86_dvd_447809.iso` |
| 79 | BINK2002 | `en_sce_2007_dvd_x13-65235.iso`, `en_system_center_configuration_manager_2007_50571.iso`, `en_system_center_configuration_manager_2007_with_service_pack_1_x86_dvd_x14-66461.iso`, `en_system_center_configuration_manager_2007_with_sp2_x86_dvd_447809.iso` |
| 7C | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 7D | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 7E | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 7F | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 80 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 81 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 82 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 83 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 84 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 85 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 86 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 87 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 88 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |
| 89 | BINK2002 | `en_fr_de_it_ja_office_multi-language_pack_2007_x64_x86_dvd_x12-34254.iso`, `en_office_2007_proofing_tools_x86_dvd_x12-70398.iso`, `en_office_access_2007_cd_x12-19202.iso`, `en_office_enterprise_2007_dvd_vl_x12-19574.iso`, `en_office_enterprise_2007_united_states_x86_cd_481472.iso`, `en_office_ultimate_2007_dvd_x12-22244.iso`, `en_office_ultimate_2007_united_states_x86_dvd_480625.iso` |

## License

[The Unlicense](LICENSE): public domain, do whatever you want. This covers the compilation, the formatting and the documentation in this repo. It cannot grant rights to the underlying key material, which was extracted from Microsoft software.
