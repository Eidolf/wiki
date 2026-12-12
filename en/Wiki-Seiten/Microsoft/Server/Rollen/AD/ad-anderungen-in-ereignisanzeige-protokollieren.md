---
title: Log AD Changes in Event Viewer
description: 
published: true
date: 2023-12-31T13:31:02.485Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:30:59.176Z
---

# Log AD Changes in Event Viewer

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-schritt-1%3A-aktiviere-1">Step 1: Enable the Audit Policy.</span>

This step contains procedures for enabling change auditing using the Windows interface or a command line: If you use Group Policy Management, you can enable the global Audit directory service access policy, which enables all subcategories of AD DS auditing. If you need to install Group Policy Management, click Add Features in Server Manager. Select Group Policy Management, and then click Install.

  
Using the Auditpol command-line tool, you can enable individual subcategories.

To enable the global audit policy using the Windows interface

1\. Click Start, point to Administrative Tools, and then click Group Policy Management.

2\. In the console tree, double-click the forest name, double-click Domains, double-click the domain name, double-click Domain Controllers, right-click Default Domain Controllers Policy, and then click Edit.

3\. Under Computer Configuration, double-click Policies, double-click Windows Settings, double-click Security Settings, double-click Local Policies, and double-click Audit Policy.

4\. In Audit Policy, right-click Audit directory service access, and then click Properties.

5\. Select the Define these policy settings check box.

6\. Under Audit these attempts, select the Success check box, and then click OK.

  
To enable the change audit policy using a command line

1\. Click Start, right-click Command Prompt, and then click Run as administrator.

2\. Type the following command, and then press ENTER:

auditpol /set /subcategory:"directory service changes" /success:enable

# <span id="bkmrk--2"></span><span class="mw-headline" id="bkmrk-schritt-2%3A-einrichte-1">Step 2: Configure Auditing in Object SACLs.</span>

The following procedure is just one example of the many different types of SACLs that you can set for operations you want to audit.

To configure auditing in object SACLs

1\. Click Start, point to Administrative Tools, and then click Active Directory Users and Computers.

2\. Right-click the organizational unit for which auditing should be enabled, and then click Properties.

3\. On the Security tab, click Advanced, and then click the Auditing tab.

4\. Click Add, and type Authenticated Users (or another security principal) under Enter the object names to select. Then click OK.

5\. In Apply onto, click Descendant User objects (or any other objects).

6\. Under Access, select the Successful check box for Write all properties.

7\. Click OK until you close the properties page for the organizational unit or other object.

## <span class="mw-headline" id="bkmrk-quelle%3A">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=AD_%C3%84nderungen_in_Ereignisanzeige_Protokollieren&action=edit&section=3 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://technet.microsoft.com/de-de/library/cc731607(v=ws.10).aspx" rel="nofollow">http://technet.microsoft.com/de-de/library/cc731607(v=ws.10).aspx</a>
```
