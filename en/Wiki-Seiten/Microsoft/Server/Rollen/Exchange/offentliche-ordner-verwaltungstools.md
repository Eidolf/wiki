---
title: Public Folder Management Tools
description: 
published: true
date: 2023-12-31T14:34:15.504Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:34:12.270Z
---

# Public Folder Management Tools

# <span class="mw-headline" id="bkmrk-pfdavadmin%3A">PFDAVADMIN:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=%C3%96ffentliche_Ordner_Verwaltungstools&action=edit&section=1 "Edit section: PFDAVADMIN:")<span class="mw-editsection-bracket">\]</span></span>

## <span class="mw-headline" id="bkmrk-info%3A">Info:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=%C3%96ffentliche_Ordner_Verwaltungstools&action=edit&section=2 "Edit section: Info:")<span class="mw-editsection-bracket">\]</span></span>

PFDAVADMIN was used for Exchange 2003 and Exchange 2007 and was replaced by FolderEX in Exchange 2010

## <span class="mw-headline" id="bkmrk-installation%3A">Installation:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=%C3%96ffentliche_Ordner_Verwaltungstools&action=edit&section=3 "Edit section: Installation:")<span class="mw-editsection-bracket">\]</span></span>

The installation should be performed on a client and not on the Exchange server itself

### <span class="mw-headline" id="bkmrk-downloadquelle%3A">Download source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=%C3%96ffentliche_Ordner_Verwaltungstools&action=edit&section=4 "Edit section: Download source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://www.microsoft.com/downloads/details.aspx?FamilyID=635BE792-D8AD-49E3-ADA4-E2422C0AB424&displaylang=en" rel="nofollow">http://www.microsoft.com/downloads/details.aspx?FamilyID=635BE792-D8AD-49E3-ADA4-E2422C0AB424&displaylang=en</a>
```

## <span class="mw-headline" id="bkmrk-installationsproblem-1">Installation Problems</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=%C3%96ffentliche_Ordner_Verwaltungstools&action=edit&section=5 "Edit section: Installation Problems")<span class="mw-editsection-bracket">\]</span></span>

The following message may appear after installation when opening a public folder

```
'Could not expand https://localhost/exadmin/admin/mydomain.com/public%20folders/ :
name cannot begin with the '0' character, hexadecimal value 0x30. Line 1, position 386'
```

### <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A">Solution:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=%C3%96ffentliche_Ordner_Verwaltungstools&action=edit&section=6 "Edit section: Solution:")<span class="mw-editsection-bracket">\]</span></span>

.NET Framework 1.1 is missing on the client running the tool, however you should not install it on an Exchange Server 2007, as its libraries may overwrite existing ones.

### <span class="mw-headline" id="bkmrk-quelle%3A">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=%C3%96ffentliche_Ordner_Verwaltungstools&action=edit&section=7 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://mostlyexchange.blogspot.de/2008/01/pfdavadmin-exchange-2007-and-v11-net.html" rel="nofollow">http://mostlyexchange.blogspot.de/2008/01/pfdavadmin-exchange-2007-and-v11-net.html</a>
```