---
title: exchange-2016-hybrid-configuration
description: 
published: true
date: 2023-12-31T14:33:08.406Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:33:05.104Z
---

# Exchange 2016 Hybrid Configuration

The Microsoft Hybrid Wizard actually works quite well, but if problems arise during subsequent changes, troubleshooting can become really annoying.

# <span class="mw-headline" id="bkmrk-hybrid-wizard-instal-1">Hybrid Wizard Installation</span>

The very first problem can already happen during the download, so keep the following in mind.

<div class="vector-body" id="bkmrk-den-downloadlink-nur"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Only open the download link in Internet Explorer
- The download should ideally be performed under the user who has Exchange administrative permissions.
- Later, do not run the Hybrid Wizard as Administrator—only as a normal user.

</div></div></div>Here is the link to download [https://aka.ms/HybridWizard](https://aka.ms/HybridWizard)  
I got the link from the Microsoft page listed in the source description.

## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="https://docs.microsoft.com/en-us/exchange/hybrid-configuration-wizard-faqs" rel="nofollow">https://docs.microsoft.com/en-us/exchange/hybrid-configuration-wizard-faqs</a>
```

# <span class="mw-headline" id="bkmrk-fehleranalyse-1">Error Analysis</span>

Rewriting all the individual points that others have already documented well would take far too long. I am only linking the sources here that helped me troubleshoot.

<div class="vector-body" id="bkmrk-das-hier-ist-ein-gut"><div class="mw-body-content mw-content-ltr" dir="ltr" id="bkmrk-das-hier-ist-ein-gut-1" lang="en"><div class="mw-parser-output">- This is a good starting point since it walks through the entry for each direction &gt; [https://support.microsoft.com/en-us/help/2555008/how-to-troubleshoot-free-busy-issues-in-a-hybrid-deployment-of-on-prem](https://support.microsoft.com/en-us/help/2555008/how-to-troubleshoot-free-busy-issues-in-a-hybrid-deployment-of-on-prem)
- This link ultimately helped with my error &gt; [https://techcommunity.microsoft.com/t5/exchange-team-blog/demystifying-hybrid-free-busy-what-are-the-moving-parts/ba-p/607704](https://techcommunity.microsoft.com/t5/exchange-team-blog/demystifying-hybrid-free-busy-what-are-the-moving-parts/ba-p/607704)
- This link also goes deep into troubleshooting and includes the PDF below &gt; [https://techcommunity.microsoft.com/t5/exchange-team-blog/demystifying-hybrid-free-busy-finding-errors-and-troubleshooting/ba-p/607727](https://techcommunity.microsoft.com/t5/exchange-team-blog/demystifying-hybrid-free-busy-finding-errors-and-troubleshooting/ba-p/607727)
- This PDF is very comprehensive &gt; [https://techcommunity.microsoft.com/legacyfs/online/media/2019/01/FB\_Errors.FixesV6.pdf](https://techcommunity.microsoft.com/legacyfs/online/media/2019/01/FB\_Errors.FixesV6.pdf)

</div></div></div>
