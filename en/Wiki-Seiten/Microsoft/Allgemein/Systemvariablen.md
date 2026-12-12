---
title: System Variables
description: Information about Windows system variables
published: true
date: 2026-01-16T15:46:37.741Z
tags: windows client, windows server, systemvariablen, system variables
editor: markdown
dateCreated: 2026-01-16T15:45:09.811Z
---


# Guide: Reading and Setting System Variables via PowerShell

The following shows how to read and set system variables in PowerShell. This is particularly useful for changing the **PATH** or other environment variables for the user or the entire system.

## Reading the current value of an environment variable

To read the current value of an environment variable (e.g. `Path`), the following command can be used:

```powershell
[System.Environment]::GetEnvironmentVariable("Path", [System.EnvironmentVariableTarget]::Machine)
```

- **Machine**: Reads the variable for the entire system.
- **User**: Reads the variable for the current user.
- **Process**: Reads the variable for the current session.

Example for the user:

```powershell
[System.Environment]::GetEnvironmentVariable("Path", [System.EnvironmentVariableTarget]::User)
```

## Setting new values

To set the value of an environment variable, the following command is used:

```powershell
$newPath = "C:\WINDOWS\system32;C:\WINDOWS;C:\WINDOWS\System32\Wbem;C:\WINDOWS\System32\WindowsPowerShell\v1.0\"

[System.Environment]::SetEnvironmentVariable("Path", $newPath, [System.EnvironmentVariableTarget]::Machine)
```

### For the user:

```powershell
[System.Environment]::SetEnvironmentVariable("Path", $newPath, [System.EnvironmentVariableTarget]::User)
```

### For the current process:

```powershell
[System.Environment]::SetEnvironmentVariable("Path", $newPath, [System.EnvironmentVariableTarget]::Process)
```

## Note

- Changes for **Machine** require administrator privileges.
- After setting a system variable, the session may need to be restarted for the changes to take effect.

---
> **Tip:** If you want to extend the existing value, you can read the current value and append to the new value:
{.is-info}


```powershell
$currentPath = [System.Environment]::GetEnvironmentVariable("Path", [System.EnvironmentVariableTarget]::Machine)
$newPath = $currentPath + ";C:\Neuer\Pfad"
[System.Environment]::SetEnvironmentVariable("Path", $newPath, [System.EnvironmentVariableTarget]::Machine)
```
