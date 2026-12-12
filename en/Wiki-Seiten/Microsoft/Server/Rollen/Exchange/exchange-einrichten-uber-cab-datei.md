---
title: exchange-setup-via-cab-file
description: 
published: true
date: 2023-12-31T14:33:32.319Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:33:29.102Z
---

# Set Up Exchange via cab File

Open Notepad  
Insert code

```
<wap-provisioningdoc>
   <characteristic type="Sync">
        <characteristic type="Settings">
        <parm name="SyncWhenRoaming" value="1"/>
        </characteristic>
        <characteristic type="Connection">
            <parm name="Domain" value="company"/>
            <parm name="Password" value="password"/>
            <parm name="SavePassword" value="1"/>
            <parm name="Server" value="mail.company.com"/>
            <parm name="User" value="Joe Bloggs"/>
            <parm name="URI" value="Microsoft-Server-ActiveSync"/>
        <parm name="UseSSL" value="1"/>
        </characteristic>
        <characteristic type="Mail">
            <parm name="Enabled" value="1"/>
        <parm name="EmailAgeFilter" value="3"/>
        </characteristic>
        <characteristic type="Calendar">
            <parm name="Enabled" value="1"/>
        <parm name="CalendarAgeFilter" value="5"/>
        </characteristic>
        <characteristic type="Contacts">
            <parm name="Enabled" value="1"/>
        </characteristic>
        <characteristic type="Tasks"
            <parm name="Enabled value="1"/>
        </characteristic>
   </characteristic>
</wap-provisioningdoc>
```

Adjust values:  
Values that can be omitted:

```
 <characteristic type="Settings">
       <parm name="SyncWhenRoaming" value="1"/>
```

Means that synchronization only occurs when switching between networks.

```
 <parm name="Password" value="password"/>
```

Remove this line because it is in plain text; from a security standpoint this is up to each person.  
  
Values to adjust:

```
<parm name="CalendarAgeFilter" value="5"/>
```

This value means 1 month; the value 3 means 1 week. However, these values vary from device to device, so you have to experiment with them a bit.  
  
Save the text file where you can find it with the exact name \_setup.xml  
Open CMD and switch to the path of the file  
Enter " MakeCAB.exe /D COMPRESS=OFF \_setup.xml ActiveSync.cab "  
Transfer the finished file to the smartphone and install it.

Works on WM 5, 6, definitely up to 6.5.

Link:

```
<a class="external free" href="http://www.windowsphoneexpert.com/connection/forums/t/342.aspx" rel="nofollow">http://www.windowsphoneexpert.com/connection/forums/t/342.aspx</a>
```
