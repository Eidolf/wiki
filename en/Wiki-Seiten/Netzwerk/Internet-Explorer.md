\<!DOCTYPE html\>

<html class="client-nojs" lang="en" dir="ltr">
<head>
<meta charset="UTF-8"/>
<title>

Internet Explorer – Eidolf Wiki

</title>
<script>

document.documentElement.className="client-js";RLCONF={"wgBreakFrames":!1,"wgSeparatorTransformTable":\[",\t.",".\t,"\],"wgDigitTransformTable":\["",""\],"wgDefaultDateFormat":"dmy","wgMonthNames":\["","Januar","Februar","März","April","Mai","Juni","Juli","August","September","Oktober","November","Dezember"\],"wgRequestId":"bdf92b1af194e075925ab143","wgCSPNonce":!1,"wgCanonicalNamespace":"","wgCanonicalSpecialPageName":!1,"wgNamespaceNumber":0,"wgPageName":"Internet_Explorer","wgTitle":"Internet
Explorer","wgCurRevisionId":57,"wgRevisionId":57,"wgArticleId":28,"wgIsArticle":!0,"wgIsRedirect":!1,"wgAction":"view","wgUserName":null,"wgUserGroups":\["\*"\],"wgCategories":\[\],"wgPageContentLanguage":"de","wgPageContentModel":"wikitext","wgRelevantPageName":"Internet_Explorer","wgRelevantArticleId":28,"wgIsProbablyEditable":!1,"wgRelevantPageIsProbablyEditable":!1,"wgRestrictionEdit":\[\],"wgRestrictionMove":\[\]};RLSTATE={"site.styles":"ready","noscript":"ready","user.styles":
"ready","user":"ready","user.options":"loading","skins.vector.styles.legacy":"ready"};RLPAGEMODULES=\["site","mediawiki.page.ready","mediawiki.toc","skins.vector.legacy.js"\];

</script>
<script>

(RLQ=window.RLQ\|\|\[\]).push(function(){mw.loader.implement("user.options@1hzgi",function(\$,jQuery,require,module){/\*@nomin\*/mw.user.tokens.set({"patrolToken":"+\\","watchToken":"+\\","csrfToken":"+\\"});mw.user.options.set({"variant":"de"});
});});

</script>

<link rel="stylesheet" href="/load.php?lang=de&amp;modules=skins.vector.styles.legacy&amp;only=styles&amp;skin=vector"/>

<script async="" src="/load.php?lang=de&amp;modules=startup&amp;only=scripts&amp;raw=1&amp;skin=vector">
</script>
<meta name="generator" content="MediaWiki 1.37.1"/>
<meta name="format-detection" content="telephone=no"/>

<link rel="shortcut icon" href="/favicon.ico"/>
<link rel="search" type="application/opensearchdescription+xml" href="/opensearch_desc.php" title="Eidolf Wiki (de)"/>
<link rel="EditURI" type="application/rsd+xml" href="http://wiki.eidolf.de/api.php?action=rsd"/>
<link rel="license" href="https://creativecommons.org/licenses/by-sa/4.0/"/>
<link rel="alternate" type="application/atom+xml" title="Atom feed for Eidolf Wiki" href="/index.php?title=Spezial:Letzte_%C3%84nderungen&amp;feed=atom"/>

</head>
<body class="mediawiki ltr sitedir-ltr mw-hide-empty-elt ns-0 ns-subject page-Internet_Explorer rootpage-Internet_Explorer skin-vector action-view skin-vector-legacy">
<div id="mw-page-base" class="noprint">
</div>
<div id="mw-head-base" class="noprint">
</div>
<div id="content" class="mw-body" role="main">

`   `<a id="top"></a>  
`   `

<div id="siteNotice">
</div>
<div class="mw-indicators">
</div>
<h1 id="firstHeading" class="firstHeading" >

Internet Explorer

</h1>
<div id="bodyContent" class="vector-body">
<div id="siteSub" class="noprint">

From Eidolf Wiki

</div>
<div id="contentSub">
</div>
<div id="contentSub2">
</div>
<div id="jump-to-nav">
</div>

`       `<a class="mw-jump-link" href="#mw-head">`Jump to navigation`</a>  
`       `<a class="mw-jump-link" href="#searchInput">`Jump to search`</a>  
`       `

<div id="mw-content-text" class="mw-body-content mw-content-ltr" lang="en" dir="ltr">
<div class="mw-parser-output">
<div id="toc" class="toc" role="navigation" aria-labelledby="mw-toc-heading">

<input type="checkbox" role="button" id="toctogglecheckbox" class="toctogglecheckbox" style="display:none" />

<div class="toctitle" lang="en" dir="ltr">
<h2 id="mw-toc-heading">

Contents

</h2>

<span class="toctogglespan"><label class="toctogglelabel" for="toctogglecheckbox"></label></span>

</div>

- <a href="#Internet_Explorer_(_Browser_/_Internet_)_Beschreibung"><span class="tocnumber">1</span>
  <span class="toctext">Internet Explorer ( Browser / Internet )
  Description</span></a>
- <a href="#Tipps_und_Tricks"><span class="tocnumber">2</span>
  <span class="toctext">Tips and Tricks</span></a>
  - <a href="#Passive_FTP_Verbindung_abschalten"><span class="tocnumber">2.1</span>
    <span class="toctext">Disable Passive FTP Connection</span></a>
- <a href="#Quellen:"><span class="tocnumber">3</span>
  <span class="toctext">Sources:</span></a>

</div>
<h2>

<span id="Internet_Explorer_.28_Browser_.2F_Internet_.29_Beschreibung"></span><span class="mw-headline" id="Internet_Explorer_(_Browser_/_Internet_)_Beschreibung">Internet
Explorer ( Browser / Internet ) Description</span>

</h2>

Windows Internet Explorer (formerly Microsoft Internet Explorer;
abbreviation: IE or MSIE) is a web browser from software manufacturer
Microsoft for the Microsoft Windows operating system. Since Windows 95 A,
Internet Explorer has been an integral component of Windows operating
systems. On older Windows versions it can be installed separately. The
current version is Windows Internet Explorer 8.  
Since the release of the seventh generation of the web browser, released
in 2006, the product name has been Windows Internet Explorer.  
For some time, Microsoft Internet Explorer was also available in versions
for Mac OS and Unix derivatives such as Solaris and HP-UX.

<h2>

<span class="mw-headline" id="Tipps_und_Tricks">Tips and Tricks</span>

</h2>
<h3>

<span class="mw-headline" id="Passive_FTP_Verbindung_abschalten">Disable
Passive FTP Connection</span>

</h3>

- Either uncheck the option under "Tools → Internet Options → Advanced →
  Section: Browsing → Use Passive FTP"
- Or save it as a VBScript for automated deployment, e.g. in Group Policy.

<!-- -->

    Const HKEY_CURRENT_USER = &amp;H80000001

    strComputer = "."

    Set objRegistry=GetObject("winmgmts:\\" &amp; _ 
    strComputer &amp; "\root\default:StdRegProv")

    strKeyPath = "Software\Microsoft\Ftp"
    strValueName = "Use PASV"
    strValue = "no"
    objRegistry.SetStringValue HKEY_CURRENT_USER,strKeyPath, _
    strValueName,strValue

  

<h2>

<span class="mw-headline" id="Quellen:">Sources:</span>

</h2>

    <a rel="nofollow" class="external free" href="http://de.wikipedia.org/wiki/Internet_Explorer">http://de.wikipedia.org/wiki/Internet_Explorer</a>
    <a rel="nofollow" class="external free" href="http://gallery.technet.microsoft.com/ScriptCenter/de-DE/628be64c-ec61-4d0e-9d62-dccd5fe0a096?persist=True">http://gallery.technet.microsoft.com/ScriptCenter/de-DE/628be64c-ec61-4d0e-9d62-dccd5fe0a096?persist=True</a>

  
--<a href="/index.php?title=Benutzer:Eidolf&amp;action=edit&amp;redlink=1" class="new" title="Benutzer:Eidolf (Seite nicht vorhanden)">Eidolf</a>
21:40, 16. Nov. 2009 (UTC)

</div>
<div class="printfooter">

Retrieved from
“<a dir="ltr" href="http://wiki.eidolf.de/index.php?title=Internet_Explorer&amp;oldid=57"><http://wiki.eidolf.de/index.php?title=Internet_Explorer&oldid=57></a>”

</div>
</div>
<div id="catlinks" class="catlinks catlinks-allhidden" data-mw="interface">
</div>
</div>
</div>
<div id="mw-navigation">
<h2>

Navigation menu

</h2>
<div id="mw-head">
<nav id="p-personal" class="mw-portlet mw-portlet-personal vector-user-menu-legacy vector-menu" aria-labelledby="p-personal-label" role="navigation" 
     >
<h3 id="p-personal-label" class="vector-menu-heading">

<span>Personal tools</span>

</h3>
<div class="vector-menu-content">

- <a href="/index.php?title=Spezial:Anmelden&amp;returnto=Internet+Explorer" title="You are encouraged to log in; however, it is not mandatory. [o]" accesskey="o">Log in</a>

</div>
</nav>
<div id="left-navigation">
<nav id="p-namespaces" class="mw-portlet mw-portlet-namespaces vector-menu vector-menu-tabs" aria-labelledby="p-namespaces-label" role="navigation" 
     >
<h3 id="p-namespaces-label" class="vector-menu-heading">

<span>Namespaces</span>

</h3>
<div class="vector-menu-content">

- <a href="/index.php/Internet_Explorer" title="View the content page [c]" accesskey="c">Page</a>
- <a href="/index.php?title=Diskussion:Internet_Explorer&amp;action=edit&amp;redlink=1" rel="discussion" title="Discussion about the content page (page does not exist) [t]" accesskey="t">Discussion</a>

</div>
</nav>
<nav id="p-variants" class="mw-portlet mw-portlet-variants emptyPortlet vector-menu-dropdown-noicon vector-menu vector-menu-dropdown" aria-labelledby="p-variants-label" role="navigation" 
     >

`   `<input type="checkbox"
        id="p-variants-checkbox"
        role="button"
        aria-haspopup="true"
        data-event-name="ui.dropdown-p-variants"
        class=" vector-menu-checkbox" aria-labelledby="p-variants-label" />  
`   `

<h3 id="p-variants-label" class="vector-menu-heading">

<span>Variants</span>

`           `<span class="vector-menu-checkbox-expanded">`expanded`</span>  
`           `<span class="vector-menu-checkbox-collapsed">`collapsed`</span>  
`   `

</h3>
<div class="vector-menu-content">

</div>
</nav>
</div>
<div id="right-navigation">
<nav id="p-views" class="mw-portlet mw-portlet-views vector-menu vector-menu-tabs" aria-labelledby="p-views-label" role="navigation" 
     >
<h3 id="p-views-label" class="vector-menu-heading">

<span>Views</span>

</h3>
<div class="vector-menu-content">

- <a href="/index.php/Internet_Explorer">Read</a>
- <a href="/index.php?title=Internet_Explorer&amp;action=edit" title="This page is protected. You can view and copy its source. [e]" accesskey="e">View
  source</a>
- <a href="/index.php?title=Internet_Explorer&amp;action=history" title="Past revisions of this page [h]" accesskey="h">View history</a>

</div>
</nav>
<nav id="p-cactions" class="mw-portlet mw-portlet-cactions emptyPortlet vector-menu-dropdown-noicon vector-menu vector-menu-dropdown" aria-labelledby="p-cactions-label" role="navigation"  title="More options"
     >

`   `<input type="checkbox"
        id="p-cactions-checkbox"
        role="button"
        aria-haspopup="true"
        data-event-name="ui.dropdown-p-cactions"
        class=" vector-menu-checkbox" aria-labelledby="p-cactions-label" />  
`   `

<h3 id="p-cactions-label" class="vector-menu-heading">

<span>More</span>

`           `<span class="vector-menu-checkbox-expanded">`expanded`</span>  
`           `<span class="vector-menu-checkbox-collapsed">`collapsed`</span>  
`   `

</h3>
<div class="vector-menu-content">

</div>
</nav>
<div id="p-search" role="search" class="vector-search-box">
<div>
<h3 >

`           `<label for="searchInput">`Search`</label>  
`       `

</h3>
<form action="/index.php" id="searchform">
<div id="simpleSearch" data-search-loc="header-navigation">

`               `<input type="search" name="search" placeholder="Search Eidolf Wiki" autocapitalize="sentences" title="Search Eidolf Wiki [f]" accesskey="f" id="searchInput"/>  
`               `<input type="hidden" name="title" value="Spezial:Suche"/>  
`               `<input type="submit" name="fulltext" value="Search" title="Search for pages containing this text" id="mw-searchButton" class="searchButton mw-fallbackSearchButton"/>  
`               `<input type="submit" name="go" value="Go" title="Go to a page with this exact name if it exists." id="searchButton" class="searchButton"/>  
`           `

</div>
</form>
</div>
</div>
</div>
</div>
<div id="mw-panel">
<div id="p-logo" role="banner">

`       `<a class="mw-wiki-logo" href="/index.php/Hauptseite"
            title="Main Page"></a>  
`   `

</div>
<nav id="p-navigation" class="mw-portlet mw-portlet-navigation vector-menu vector-menu-portal portal" aria-labelledby="p-navigation-label" role="navigation" 
     >
<h3 id="p-navigation-label" class="vector-menu-heading">

<span>Navigation</span>

</h3>
<div class="vector-menu-content">

- <a href="/index.php/Hauptseite" title="Visit the main page [z]" accesskey="z">Main Page</a>
- <a href="/index.php/Spezial:Letzte_%C3%84nderungen" title="A list of recent changes in this wiki [r]" accesskey="r">Recent
  changes</a>
- <a href="/index.php/Spezial:Zuf%C3%A4llige_Seite" title="Load a random page [x]" accesskey="x">Random
  page</a>
- <a href="https://www.mediawiki.org/wiki/Special:MyLanguage/Help:Contents">Help
  about MediaWiki</a>

</div>
</nav>
<nav id="p-tb" class="mw-portlet mw-portlet-tb vector-menu vector-menu-portal portal" aria-labelledby="p-tb-label" role="navigation" 
     >
<h3 id="p-tb-label" class="vector-menu-heading">

<span>Tools</span>

</h3>
<div class="vector-menu-content">

- <a href="/index.php/Spezial:Linkliste/Internet_Explorer" title="A list of all wiki pages that link here [j]" accesskey="j">What
  links here</a>
- <a href="/index.php/Spezial:%C3%84nderungen_an_verlinkten_Seiten/Internet_Explorer" rel="nofollow" title="Recent changes in pages linked from this page [k]" accesskey="k">Related
  changes</a>
- <a href="/index.php/Spezial:Spezialseiten" title="A list of all special pages [q]" accesskey="q">Special pages</a>
- <a href="javascript:print();" rel="alternate" title="Printable version of this page [p]" accesskey="p">Printable version</a>
- <a href="/index.php?title=Internet_Explorer&amp;oldid=57" title="Permanent link to this revision of the page">Permanent
  link</a>
- <a href="/index.php?title=Internet_Explorer&amp;action=info" title="More information about this page">Page
  information</a>
- <a href="/index.php?title=Spezial:Zitierhilfe&amp;page=Internet_Explorer&amp;id=57&amp;wpFormIdentifier=titleform" title="Information on how to cite this page">Cite
  this page</a>

</div>
</nav>
</div>
</div>
<footer id="footer" class="mw-footer" role="contentinfo" >

- This page was last edited on March 31, 2018 at 00:28.
- Content is available under
  <a class="external" rel="nofollow" href="https://creativecommons.org/licenses/by-sa/4.0/">*Creative
  Commons* Attribution-ShareAlike</a>
  unless otherwise noted.

<!-- -->

- <a href="/index.php/Eidolf_Wiki:Datenschutz" title="Eidolf Wiki:Datenschutz">Privacy policy</a>
- <a href="/index.php/Eidolf_Wiki:%C3%9Cber_Eidolf_Wiki" title="Eidolf Wiki:Über Eidolf Wiki">About
  Eidolf Wiki</a>
- <a href="/index.php/Eidolf_Wiki:Impressum" title="Eidolf Wiki:Impressum">Disclaimers</a>

<!-- -->

- <a href="https://creativecommons.org/licenses/by-sa/4.0/"><img src="/resources/assets/licenses/cc-by-sa.png" alt="&#039;&#039;Creative Commons&#039;&#039; Attribution-ShareAlike" width="88" height="31" loading="lazy"/></a>
- <a href="https://www.mediawiki.org/"><img src="/resources/assets/poweredby_mediawiki_88x31.png" alt="Powered by MediaWiki" srcset="/resources/assets/poweredby_mediawiki_132x47.png 1.5x, /resources/assets/poweredby_mediawiki_176x62.png 2x" width="88" height="31" loading="lazy"/></a>

</footer>
<script>

(RLQ=window.RLQ\|\|\[\]).push(function(){mw.config.set({"wgPageParseReport":{"limitreport":{"cputime":"0.012","walltime":"0.015","ppvisitednodes":{"value":16,"limit":1000000},"postexpandincludesize":{"value":0,"limit":2097152},"templateargumentsize":{"value":0,"limit":2097152},"expansiondepth":{"value":2,"limit":40},"expensivefunctioncount":{"value":0,"limit":100},"unstrip-depth":{"value":0,"limit":20},"unstrip-size":{"value":318,"limit":5000000},"timingprofile":\["100.00%
0.000 1
-total"\]},"cachereport":{"timestamp":"20231210094712","ttl":86400,"transientcontent":false}}});mw.config.set({"wgBackendResponseTime":110});});

</script>
</body>
</html>
