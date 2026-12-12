---
title: fcs-fehler
description: 
published: true
date: 2023-12-31T14:34:20.240Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:34:17.036Z
---

# FCS Errors

# <span class="mw-headline" id="bkmrk-fcs-agent-deinstalli-1">FCS Agent uninstalls itself</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=FCS_Fehler&action=edit&section=1 "Edit section: FCS Agent uninstalls itself")<span class="mw-editsection-bracket">\]</span></span>

This may occur after an agent update. First, it tries to uninstall FCS; if this fails halfway through, it can no longer install the update, making it appear as if FCS deleted itself.

## <span id="bkmrk--1"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A">Solution:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=FCS_Fehler&action=edit&section=2 "Edit section: Solution:")<span class="mw-editsection-bracket">\]</span></span>

There is no direct and quick solution; you simply have to properly uninstall everything and then install the update.

# <span class="mw-headline" id="bkmrk-fcs-mmc-absturz">FCS MMC crash</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=FCS_Fehler&action=edit&section=3 "Edit section: FCS MMC crash")<span class="mw-editsection-bracket">\]</span></span>

The management console crashes and the error displayed is **"Stack trace: System.Reflection.TargetInvocationException"** (`"Stapelüberwachung: System.Reflection.TargetInvocationExcepiton"`)

## <span id="bkmrk--2"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-1">Solution:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=FCS_Fehler&action=edit&section=4 "Edit section: Solution:")<span class="mw-editsection-bracket">\]</span></span>

Install hotfix --&gt; see Source

## <span class="mw-headline" id="bkmrk-quelle%3A">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=FCS_Fehler&action=edit&section=5 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://support.microsoft.com/kb/942581/en-us" rel="nofollow">http://support.microsoft.com/kb/942581/en-us</a>
```

# <span id="bkmrk--4"></span><span class="mw-headline" id="bkmrk-fcs-verwaltungskonso-1">FCS Management Console for reports can no longer connect</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=FCS_Fehler&action=edit&section=6 "Edit section: FCS Management Console for reports can no longer connect")<span class="mw-editsection-bracket">\]</span></span>

After attempting to connect, the following message is displayed. **"Could not connect to the entered server, or the server is not a host for the MOM Data Access Services. Enter a different server name."** (`"Es konnte keine Verbindung zum eingegebenen Server hergestellt werden, oder der Server ist kein Host für die MOM-Dateizugriffsdienste. Geben Sie einen anderen Servernamen ein."`)  
In Event Viewer, the following messages are displayed:

```
Event ID 9000

MOM Engine of management Group ForefronClient Security failed to initialize
```

```
Event ID 9029

The Microsoft Operation Manager Service (MOMService.exe) was unable to run under the supplied credentials,or the Password has expired.
```

## <span id="bkmrk--5"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-2">Solution:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=FCS_Fehler&action=edit&section=7 "Edit section: Solution:")<span class="mw-editsection-bracket">\]</span></span>

<div class="vector-body" id="bkmrk-%C3%9Cber-cmd-in-den-mom-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Connect to the MOM folder via CMD &gt; `c:\Programme\Forefront Client Security\Server\MOM` (not quite sure about the path right now, otherwise adjust)
2. Enter `SetActionAccount.exe ForefrontClientSecurity -query`
3. If the Action Account is correct, continue with step 4 
    1. Specify a new Action Account
    2. `SetActionAccount.exe ForefrontClientSecurity -set <DomainName> <ActionAccountName>`
    3. Enter password
4. Start Component Services. To do this, click Start, click Run, type dcomcnfg in the Open box, and then click OK.
5. In Component Services, double-click Component Services, double-click Computers, double-click My Computer, and then double-click COM+ Applications.
6. Right-click Microsoft Operations Manager Data Access Server, and then click Properties.
7. Click the Identity tab.
8. Type the correct password for the DAS account in the Password box and in the Confirm password box, and then click OK.
9. Exit Component Services.

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=FCS_Fehler&action=edit&section=8 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://social.technet.microsoft.com/Forums/en-US/Forefrontclientgeneral/thread/ae636674-9041-4d77-b250-c32c7ee73bbe/" rel="nofollow">http://social.technet.microsoft.com/Forums/en-US/Forefrontclientgeneral/thread/ae636674-9041-4d77-b250-c32c7ee73bbe/</a>
```
