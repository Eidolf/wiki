---
title: gp-cmd-befehle
description: 
published: true
date: 2023-12-31T14:30:28.829Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:30:25.390Z
---

# GP CMD Commands

## <span class="mw-headline" id="bkmrk-gpupdate-1">gpupdate</span>

<div class="vector-body" id="bkmrk-%2Ftarget%3A%7Bcomputer-%7C-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- /Target:{Computer | User}  
    Runs the update only for the COMPUTER or the current USER. By default, policy settings are updated for both.
- /Force  
    Reapplies all policy settings. By default, only changed policies are applied.
- /Wait:{Value}  
    Sets the wait time for policy processing in seconds. The default is 600 seconds. The value "0" means no wait time and "-1" means an unlimited wait time. If the timeout is exceeded, the command prompt is displayed while policy processing continues in the background.
- /Logoff  
    Causes a logoff after updating Group Policy settings. This is required for Group Policy client-side extensions that do not process Group Policy during a background refresh cycle, but rather at user logon, such as Software Installation or Folder Redirection for users. This option has no effect if no extensions requiring a logoff are called.
- /Boot  
    Causes a restart after applying Group Policy settings. This is required for Group Policy client-side extensions that do not process Group Policy during a background refresh cycle, but rather at computer startup, such as computer Software Installation. This option has no effect if no extensions requiring a restart are called.
- /Sync  
    Causes the next policy application to run synchronously in the foreground. Foreground policy applications occur at system startup and at user logon. You can specify this only for users or computers or for both using the /Target parameter. The /Force and /Wait parameters are ignored if specified.

</div></div></div>## <span class="mw-headline" id="bkmrk-secedit-1">secedit</span>

<div class="vector-body" id="bkmrk-%2Frefreshpolicy-machi"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- /refreshpolicy machine\_policy /enforce  
    On **Windows 2000**, this command must be entered instead of " gpupdate /force "

</div></div></div>## <span class="mw-headline" id="bkmrk-gpresult-1">gpresult</span>

<div class="vector-body" id="bkmrk-%2Fs-systemremotesyste"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- /S System  
    Remote system to connect to.
- /U \[Domain\\\]User  
    Specifies the user context under which the command executes. Cannot be used with /X, /H.
- /P \[Password\]  
    Specifies the password for the user context. Omitting it prompts for the password. Cannot be used with /X, /H.
- /SCOPE  
    Specifies whether to display user or computer settings. Valid values: "USER", "COMPUTER".
- /USER \[Domain\\\]User  
    Specifies the user name for which RSOP data is to be displayed.
- /X &lt;Filename&gt;  
    Saves the report in XML format to the location and with the filename specified by the &lt;Filename&gt; parameter (valid in Windows Vista SP1 and later and Windows Server 2008 and later)
- /H &lt;Filename&gt;  
    Saves the report in HTML format to the location and with the filename specified by the &lt;Filename&gt; parameter (valid in Windows Vista SP1 and later and Windows Server 2008 and later)
- /F  
    Forces gpresult to overwrite the filename specified in the "/X" or "/H" command.
- /R  
    Displays RSoP summary data.
- /V  
    Specifies that verbose information should be displayed. This displays additional detailed settings applied with 1.
- /Z  
    Specifies that super-verbose information should be displayed. This displays additional detailed settings specified with 1 or higher. This allows you to see whether a setting was set in multiple places. For more information, see the Group Policy online help topics.
- /?  
    Displays this help.

</div></div></div>  
Examples:

```
GPRESULT /R
GPRESULT /H GPReport.html
GPRESULT /USER Zielbenutzername /V
GPRESULT /S System /USER Zielbenutzername /SCOPE COMPUTER /Z
GPRESULT /S System /U Benutzername /P Kennwort /SCOPE USER /V
```

  
For page-by-page scrolling: append " |more "

```
GPRESULT /S System /USER Zielbenutzername /Z |more
```