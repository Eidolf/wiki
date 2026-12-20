---
title: Juniper Switch
description: Initial access, DHCP/ZTP, password recovery, VLANs, LAGs, and CLI upgrades on Juniper switches running Junos OS
published: true
date: 2026-12-13T10:45:05.372Z
tags: juniper, switch, junos, ex3400
editor: markdown
dateCreated: 2026-12-11T19:23:48.942Z
---

# Juniper Switch

This page describes initial access, password recovery, VLANs and link aggregation, and a software upgrade via CLI on a Juniper EX switch running Junos OS. Details of the boot menu and interfaces may vary depending on the model and Junos version; specifics for the EX3400 are marked accordingly.

> Only perform on devices for which you have authorization. Rebooting interrupts network traffic. For a Virtual Chassis or a production switch, check the impact and maintenance window beforehand.
{.is-warning}

# Quick Reference: Important Junos CLI Commands

A compact summary of the main modes, commands, and saving the configuration – full details are covered in the dedicated sections below.

## CLI Modes and Switching

| Prompt | Mode | Purpose | Switch / Exit |
| --- | --- | --- | --- |
| `%` | FreeBSD shell (root shell) | OS level (e.g., after logging in as `root`) | Run `cli` to enter Operational Mode (`>`) |
| `>` | Operational Mode | Check status, diagnostics, reboot, upgrade | Run `configure` (or `edit`) for `#`; `start shell` for `%` |
| `#` | Configuration Mode | Modify config (`set` / `delete`) | Run `exit` to step back (repeat until `>`); `top` jumps to root level |

**Useful shortcuts in Configuration Mode (`#`):**
- `up` – move up one configuration hierarchy level
- `top` – jump directly to the top configuration level
- `run <command>` – execute an operational command without leaving `#` (e.g., `run show interfaces terse`)

## Applying and Permanently Saving the Configuration

Unlike Cisco IOS (`write memory` / `copy run start`), Junos OS separates the **candidate configuration** (draft) from the **active configuration**. Running **`commit`** both **activates the change immediately and saves it persistently** across reboots.

| Command (in `#` mode) | Effect |
| --- | --- |
| `show \| compare` | Shows uncommitted changes compared to the active configuration |
| `commit check` | Validates syntax and logic without activating changes |
| `commit` | **Activates and saves** the configuration persistently (survives reboots) |
| `commit and-quit` | Same as `commit`, then returns directly to `>` |
| `commit confirmed 5` | Applies changes temporarily for 5 minutes (auto-rollback without a second `commit`) |
| `rollback 0` | Discards all uncommitted changes |
| `rollback 1` | Loads the previous active configuration (requires a subsequent `commit`) |
| `delete <path>` | Removes a configuration branch from the candidate config |

> Without `commit`, changes are lost when exiting or rebooting. Wait for `commit complete` to confirm the configuration is active and persistently saved.
{.is-info}

## Common Operational Mode Commands (`>`)

| Command | Purpose |
| --- | --- |
| `show version` | Display model, serial number, and Junos OS version |
| `show configuration` | Show the active configuration (`\| display set` displays the corresponding `set` commands) |
| `show interfaces terse` | Quick overview of all ports, link states, and IP addresses |
| `show vlans` | Inspect VLANs and assigned interfaces |
| `show log messages` | View system messages and error logs |
| `request system reboot` | Perform a controlled reboot of the switch |

# Connect Console

On the **EX3400**, the RJ-45 console port and the separate Ethernet management port are located on the rear. Do not confuse them: the console port is serial and is not connected to a normal network card.

1. Connect the computer to the console port using a suitable RJ-45 console cable or rollover cable and, if necessary, a USB-to-serial adapter.
2. In the terminal program, for example PuTTY, select the appropriate COM port or serial device.
3. Open the connection with **9600 baud, 8 data bits, no parity, 1 stop bit, and no flow control**.
4. Press Enter. If no output appears, check the cable, adapter drivers, and settings.

The EX3400 also has a Mini-USB-B console on the front. According to the manufacturer, the RJ-45 console is active by default; the Mini-USB console may need to be enabled first. Therefore, preferably use RJ-45 for recovery.

# Reset Root Password via Console

This is a **password recovery**, not a factory reset. The existing configuration is meant to be preserved; however, it may still contain unknown users, services, and network settings.

> Do not use the factory reset button for this guide. If the console is configured as `insecure` or the bootloader is locked, recovery may be blocked. In that case, first check the manufacturer documentation and the impact of a possible reinstallation or factory reset.
{.is-warning}

Open the console connection before powering on. Reboot the switch or power it on if it is switched off. Which variant applies can be identified by the boot prompt and the displayed menu.

## Variant with Junos Main Menu

Juniper describes this variant for Junos with an updated FreeBSD. For the EX3400, this kernel variant is listed in Feature Explorer as early as Junos **15.1X53-D50**. This is not a general boundary between old and new boot menus: the model and the boot messages actually displayed are decisive.

1. When `Autoboot ... (press Ctrl-C to interrupt)` appears during startup, press **Ctrl+C**. The Junos Main Menu appears.
2. In the main menu, choose **5** or **M** for `[M]ore options`.
3. In the following menu, choose **2** or **C** for `Recovery mode - [C]LI`.

> Do not select `Recover [J]unos volume`: that is a different recovery function and not the password reset.
    {.is-warning}

4. If prompted to boot immediately, press **Enter**. Wait until the Junos CLI appears with a `>` prompt. Then continue under **Set Password**.

## Variant with loader Prompt

Juniper also describes another workflow for switches with a `loader>` prompt:

1. When the boot prompt asks to interrupt with the **Spacebar**, press it.
2. At the `loader>` prompt, start single-user mode:

    ```
    boot -s
    ```

3. When prompted for the path to the shell or `recovery`, enter the following:

    ```
    recovery
    ```

    Wait until the Junos CLI appears with a `>` prompt. Then continue under **Set Password**.

## Set Password

1. In the recovery CLI, switch to configuration mode and set a new root password:

    ```
    configure
    set system root-authentication plain-text-password
    ```

    Enter the password twice when prompted; it is not displayed while typing.
2. Commit the change:

    ```
    commit
    ```

    Wait for `commit complete`. If an error occurs, check the message and do not assume the password was saved.
3. With the **loader variant**, exit recovery mode by entering `exit` twice and confirm the reboot prompt with `y`. With the **Main Menu variant**, return to the `>` prompt with `exit` and perform a normal reboot with `request system reboot`; confirm if prompted.
4. After the reboot, log in on the console as `root` with the new password. At a shell prompt `%`, switch to the Junos CLI with `cli`.

# Set Up Management Access

Initially keep the console connected. For initial setup, an isolated management network or a direct connection to the PC is recommended. Do not connect an unknown existing configuration to a production network without checking it first.

## Check Existing Configuration

In the Junos CLI (`>` prompt):

```
show version
show interfaces terse | match "me0|vme"
show configuration interfaces me0 | display set
show configuration interfaces vme | display set
show configuration system services | display set
```

On the EX3400, the rear management port is used for out-of-band management. Check the management interface and any already configured address or DHCP configuration. In the documented EX3400 factory configuration, `vme` with DHCP is used among other things; configuration and behavior may vary depending on the version and Virtual Chassis status.

A DHCP client may also be active on the `irb.0` VLAN interface. A static management address does not automatically disable it. Investigate unexpected additional DHCP addresses or requests using the **Additional DHCP Addresses and ZTP** section.

## DHCP Reservation or Static Address

* **Static:** Address and subnet mask are entered on the switch. Access does not require a DHCP server for address assignment. When changing the management network, the settings must be updated on the switch; document the address in the IP plan and exclude it from the DHCP pool.
* **DHCP with reservation:** The DHCP server permanently assigns the same address to the switch based on its identifier. Address assignment and network parameters can be managed centrally; however, reachability depends among other things on the availability and correct configuration of the DHCP service and management network. Document the identifier and reservation.

For rarely changed management access, especially with a direct PC connection or for troubleshooting, a **static address** is a simple choice. DHCP with reservation makes sense if the management network and DHCP service are reliably operated and centrally managed. In both cases, keep the console as a fallback. The following example uses a static address.

## Example: Static Management Address and SSH

The following example is intended for a **single EX3400** where `vme` is used for the management port and there is no conflicting address or DHCP configuration yet. If an existing configuration is present, clarify its purpose first; do not blindly delete or overwrite it.

Example: Switch `192.168.10.2/24`, directly connected PC `192.168.10.10/24`. Both addresses must be free in the network used. No gateway is needed for this direct connection.

```
configure exclusive
set interfaces vme unit 0 family inet address 192.168.10.2/24
set system services ssh
set system login user switchadmin class super-user
set system login user switchadmin authentication plain-text-password
```

Enter a separate strong password twice for `switchadmin`. Then review the changes before committing:

```
show | compare
commit check
commit
exit
```

If errors occur, do not proceed; check the displayed cause instead. Keep the console open, connect the PC to the **management port**, and test from the PC:

```
ping 192.168.10.2
ssh switchadmin@192.168.10.2
```

On the first SSH access, verify the displayed host key via the console before accepting it. For access from other networks, appropriate routing configuration is additionally required; observe existing routes and management separation.

## Change Password of a Local User

Log in on the console or via SSH with an authorized administrator account. For the `switchadmin` user created above, open configuration mode in the Junos CLI (`>` prompt):

```
configure exclusive
```

If the session is already in configuration mode (`[edit]` and `#`), skip this step. Set the password:

```
set system login user switchadmin authentication plain-text-password
```

Enter the new password twice when prompted. Then review and commit the changes:

```
show | compare
commit check
commit
exit
```

The `commit` applies all pending changes, not just the password. Test the new password in a second session and keep the existing connection or console open until then. For a different local user, replace the name accordingly.

### Configuration Database Locked

If `configure exclusive` reports that another session has locked the configuration, the current session stays in operational mode (`>`). `set` does not work there.

If the locking session is your own administrator session, the password change can be performed directly there in the already open configuration mode. Before `commit`, review all pending changes: they will be applied together.

Alternatively, first review and clarify the pending changes in the locking session. Only once no changes will be accidentally lost, leave configuration mode there with `exit` and then run `configure exclusive` again in the other session. Do not terminate another administrator's session without coordination.

## Duplicate Address or DHCP Conflict

An IPv4 address entered without a prefix may appear as `/32`. If the same address is subsequently set with `/24`, that does not automatically replace the `/32` entry. Both entries can then exist in the uncommitted configuration.

In configuration mode (`[edit]`), first check only the affected interface:

```
show interfaces vme unit 0 family inet | display inheritance
```

If an unintended `/32` entry is displayed there in addition to the desired `/24` address, it can be removed specifically. Replace the address in the following example with the actually misconfigured address:

```
delete interfaces vme unit 0 family inet address 192.168.10.2/32
```

When switching from DHCP to a static address, check the existing `dhcp` configuration on the same interface. If it is directly under `interfaces vme unit 0 family inet` and DHCP is no longer needed there, remove only this entry:

```
delete interfaces vme unit 0 family inet dhcp
```

`show | compare` only shows changes relative to the active configuration; an unchanged DHCP entry does not appear there. If DHCP is inherited from a configuration group or located elsewhere, first check its origin and impact and do not blindly delete configuration groups.

Then check again with `show | compare` and `commit check`. Only after a successful check and once all displayed changes are understood, apply with `commit`. Keep the console connected until access succeeds.

## Additional DHCP Addresses and ZTP

### Why the Switch Uses DHCP Despite Its Management Connection

A DHCP lease list alone does not prove that every physical switchport has its own IP address. First distinguish:

* **Layer 2 ports:** A port with `family ethernet-switching` forwards VLAN traffic and does not need its own IP address for this. DHCP requests from connected PCs, VMs, or other devices may reach the DHCP server through this port; their leases do not belong to the switch.
* **Routed physical ports:** Conversely, if a DHCP client is configured under, for example, `ge-0/0/0 unit 0 family inet`, that interface can actually obtain its own address. Therefore, check the current interface configuration rather than relying on a blanket statement about all EX ports.
* **VLAN interface:** `irb.0` is a logical Layer 3 interface. In the documented EX3400 factory configuration, VLAN 1 (`default`) is connected to `irb.0`, which has `family inet dhcp` configured. This allows the switch to obtain an additional address through the normal LAN. The address belongs to `irb.0`, not separately to every socket in the VLAN. On older platforms, the corresponding interface may be named `vlan.0`.
* **Management interface:** In the same factory configuration, `vme.0` also has a DHCP client. Consider `me0` or `vme` separately from the VLAN interface. A static address on one interface does not remove a DHCP client on another.
* **Zero Touch Provisioning (ZTP):** `chassis auto-image-upgrade` enables automatic software retrieval using DHCP. This is an additional feature, not merely management address assignment. Check ZTP and ordinary interface DHCP clients separately; disabling ZTP does not automatically remove all DHCP clients.

Whether ZTP is active follows from the actual configuration, not just the model or an assumption about its initial state. Juniper documents different outcomes depending on the method used to return to factory configuration. Do not perform a factory reset for this diagnosis.

### 1. Check Current Addresses, DHCP Clients, and ZTP

In **operational mode (`>`)**:

```
show interfaces terse | no-more
show configuration interfaces | display inheritance | no-more
show configuration vlans | display inheritance | no-more
show configuration chassis | display inheritance | no-more
show configuration | display set | match "dhcp|dhcp-client|auto-image-upgrade|l3-interface"
show route 0.0.0.0/0
show log messages | match "DHCP|dhcp|ZTP|ztp|AUTO_IMAGE|auto-image" | last 30
```

Compare the complete interface configuration with the short filter: the filter shows only matching lines and is not a complete diagnosis. In particular, trace settings inherited through `apply-groups` or interface ranges using `display inheritance`. Also check whether a client is deactivated or belongs to another routing instance.

For each unexpected address, record:

* On which logical interface does `show interfaces terse` actually display the address?
* Is a DHCP client or a static address configured there?
* Which VLAN is connected to an `irb`/`vlan` interface through `l3-interface`?
* Do the DHCP lease's MAC address or client identifier and timestamps match the switch, or does the entry belong to a connected device or an old lease?

If needed, check a specific interface's MAC address; replace the example port with the port actually affected:

```
show interfaces ge-0/0/0 extensive | no-more
```

If the platform and Junos version provide the command, additionally check DHCP client bindings:

```
show dhcp client binding
```

This command family is not available on every EX version. An unknown command or empty output does not prove that no DHCP client is active. In that case, use the interface configuration, actual addresses, system messages, and DHCP server logs. Check outputs for sensitive configuration data and log contents before sharing.

### 2. Preserve Management Access and Remove Only Unneeded Features

First back up the configuration externally as described under [Upgrade Junos via SSH/CLI – Back Up the Configuration Externally](#2-back-up-the-configuration-externally). Check the management address and access path in use, and test a second SSH connection to that address. If access depends on DHCP, **retain** the corresponding client until alternative access has been configured and successfully tested.

> Do not indiscriminately delete DHCP on `irb`, `vme`, `me0`, or every interface found. DHCP may intentionally be required for management or other Layer 3 networks. DHCP servers, relay, and DHCP snooping are different functions too: do not remove them just because the search filter matches. Routes or other network parameters learned through DHCP may be important for existing access.
{.is-warning}

For a manually managed switch intended to be administered exclusively through the separate management connection, the following **conditional** changes are possible. First enter configuration mode:

```
configure exclusive
show | compare
```

Do not proceed with unexplained pending changes. Only if `auto-image-upgrade` is configured as active directly under `chassis` and ZTP is not required:

```
delete chassis auto-image-upgrade
```

Only if the following DHCP client is configured directly on `irb.0` and that interface is not used for intentional in-band management or required Layer 3 access:

```
delete interfaces irb unit 0 family inet dhcp
```

For another unit, a `vlan` interface, or different DHCP client syntax, use the exact existing entry rather than additionally deleting every possible variant. If the setting is inherited, selectively adjust its source. A `delete` for a nonexistent entry is not a successful fix.

Leave the existing working management configuration on `vme` or `me0` unchanged. If **that** interface is deliberately being changed from DHCP to static addressing, first plan the address, prefix, and required routes and selectively replace the existing client using the **Duplicate Address or DHCP Conflict** procedure. A DHCP reservation is still DHCP and does not need to be removed.

Do not indiscriminately delete VLAN 1, Layer 2 port assignments, or the entire `irb` interface. Removing an unnecessary DHCP client should neither disable normal VLAN traffic nor change the DMZ/LAG configuration.

### 3. Apply Safely and Demonstrate the Result

Review the entire diff. It must contain only the intended ZTP/client change, with no unexpected removal of management access or other services:

```
show | compare
commit check
commit confirmed 10
exit
```

Do not proceed if an error occurs. These configuration changes normally do not require a reboot. During the ten-minute testing period, do not run another `commit` or `commit check` before tests succeed; this could already confirm the pending confirmed commit.

Open a new SSH session through the **unchanged management address** and check in operational mode (`>`):

```
show interfaces terse | no-more
show configuration interfaces | display inheritance | no-more
show configuration chassis | display inheritance | no-more
show route 0.0.0.0/0
show log messages | match "DHCP|dhcp|ZTP|ztp|AUTO_IMAGE|auto-image" | last 30
```

Check that the intended clients or ZTP settings are no longer active, management access works, and desired LAN/DMZ traffic remains unchanged. Currently displayed IP addresses must match the planned configuration; intentional additional Layer 3 addresses are not an error.

On the DHCP server, check whether new requests or renewals arrive for the **removed client**. Old leases may remain visible until expiry. This alone does not prove DHCP is still active on the switch. Do not delete the entire lease database; if necessary, selectively clean up old entries server-side only after checking. Intended management DHCP and DHCP traffic from connected endpoints remain permitted.

Confirm only after successful tests; no new changes must be pending when entering configuration mode again:

```
configure exclusive
show | compare
commit
exit
```

If a test fails or access is lost, do not confirm and wait for automatic rollback. Then reconnect and clarify the cause. Finally, back up the working configuration [externally](#2-back-up-the-configuration-externally).

### If Multiple Leases Still Appear

Compare current DHCP server timestamps, client identifiers, and actual interface addresses again. An older lease, an endpoint's request, an intentionally retained management client, or inherited configuration each requires different handling. Perform further targeted diagnosis only once new requests are clearly attributed to the switch; do not infer a fault or "one IP per port" from the lease display alone.

## Web Interface J-Web

J-Web depends on the model, Junos version, and installed packages. If available, HTTPS can be enabled via the console:

```
configure exclusive
set system services web-management https system-generated-certificate
show | compare
commit check
commit
exit
```

Then open `https://192.168.10.2` in the browser and log in with the created user. An automatically generated certificate is not automatically trusted by the browser. Restrict access to a trusted management network and use a suitable certificate later. If the command or interface is not available, check the model, version, and J-Web package in the manufacturer documentation; SSH remains the alternative.

### HTTPS Connection Is Refused

In operational mode (`>`), check the active web configuration, including inherited settings, and listening connections:

```
show configuration system services web-management | display inheritance | no-more
show system connections | match "LISTEN" | no-more
show version | no-more
show system uptime
show log messages | match "web-management|httpd" | last 30
```

HTTPS uses port **443** by default unless another port is configured. If no appropriate listener exists on the configured port even though HTTPS is configured, that explains a refused connection. A browser certificate warning, by contrast, occurs only after a connection has been established. A visible process such as `httpd-gk` or a successful commit message alone does not confirm that HTTPS is reachable.

Check the model, Junos version, installed packages, system time, and relevant system messages. Correct time is important for certificates; however, an incorrect clock alone does not prove the cause of a missing listener. Configure appropriate time synchronization for ongoing operation.

If a targeted service restart or reactivation does not produce a listener, do not repeatedly make speculative changes. Save the diagnostic output for vendor support and check the supported Junos and J-Web software versions for the specific model. Do not manually create generated web configurations, modify package files, or disclose private keys. Keep SSH or the console connected.

# Check and Enable SFP Ports

An SFP module is not normally activated with a general "enable SFP" command. The actual Junos interface, its administrative configuration, and a compatible optical link are what matter. Interface names and their mapping to physical sockets vary by platform and model; do not infer them from front-panel position alone.

Before making changes, back up the active configuration and ensure access through the console or a separate management network. First identify the actual interfaces and their status:

```
show chassis hardware | no-more
show interfaces terse | no-more
show interfaces descriptions | no-more
```

`Xcvr 0` is an **inventory entry for the transceiver**, not an interface name or a command. Its location is described by the enclosing `FPC` and `PIC` entries and the `Xcvr` number. The interface name usually follows `<type>-<FPC>/<PIC>/<port>`; the type depends on the platform and operating mode. Check the hardware documentation for the exact mapping and possible exceptions. `show interfaces descriptions` only shows existing descriptions and therefore need not list every port.

**EX3400 example:** If a module appears under `FPC 0`, `PIC 2`, `Xcvr 0`, check location `0/2/0`; for `Xcvr 1`, check `0/2/1`. Depending on the detected Ethernet mode, look for `ge-0/2/0` or `xe-0/2/0`, respectively `ge-0/2/1` or `xe-0/2/1`. In a Virtual Chassis, the FPC/member number may differ. These are possible interface names, **not a guarantee** that Junos has already created them. On the EX3400, the front uplinks are network ports by default, but may have been configured as Virtual Chassis ports.

In operational mode (`>`), narrow down the example location without making changes:

```
show chassis pic fpc-slot 0 pic-slot 2
show interfaces terse | match "0/2/"
show virtual-chassis vc-port
show chassis alarms
show log messages | match "xcvr|transceiver|SFP|PIC" | last 50
```

Use the FPC and PIC numbers from your own inventory. An empty interface filter only means no matching name is currently displayed. An inventory entry means the module was read, **not** that it is supported or that an Ethernet interface is available. `NON-JNPR` alone proves neither operation nor failure. If no matching interface appears, check the PIC status and messages, inspect the Virtual Chassis port role, and verify platform/Junos and transceiver compatibility against the vendor documentation. Changing Virtual Chassis ports can interrupt connections between switches; do not change them speculatively. If possible, test a transceiver approved for Ethernet on both the switch and peer in the same port. Do not change settings for an interface that has not been unambiguously identified.

In particular, **Fibre Channel and Ethernet are different protocols**: a transceiver marked for Fibre Channel is not necessarily suitable for an Ethernet uplink merely because it has an SFP form factor or matching fiber. Check both endpoints' protocols and supported speeds, and the approval for the specific port; suitable Ethernet modules do not help if the peer speaks Fibre Channel only.

Once the matching physical interface appears in `show interfaces terse`, use its name without a logical suffix such as `.0` in the following commands; `<interface>` is a placeholder, not literal input. For example: `show interfaces xe-0/2/0 extensive | no-more`. Check each affected interface separately:

```
show interfaces <interface> extensive | no-more
show configuration interfaces <interface> | display inheritance | no-more
show interfaces diagnostics optics <interface>
```

The last command reports optical diagnostics only on supported platforms and with readable modules. Check whether the interface is administratively disabled (the `disable` configuration). Only if the direct configuration disables this interface, remove that statement in exclusive configuration mode:

```
configure exclusive
show | compare
delete interfaces <interface> disable
show | compare
commit confirmed 5
```

If `disable` is inherited, adjust the responsible group or interface range after checking it instead. Do not commit unexplained changes. After `commit confirmed 5`, verify link status and access in configuration mode with `run show interfaces <interface> terse`; if successful, confirm the change with `commit`, or it rolls back after five minutes. If no `disable` is configured, do not change other settings speculatively: an SFP port does not necessarily need separate activation.

If the physical link remains down, check module support for the platform and Junos version, supported speed and form factor at both ends, and fiber type, wavelength, and connector polarity. Also inspect both endpoints, the cable, and connectors; not every module provides optical diagnostics. If the link is **up** but traffic does not pass, next check VLAN assignment, access/trunk mode, and any LAG/LACP configuration. An active physical link alone does not establish Layer 2 connectivity.

# Configure VLANs and LAGs via CLI

The following examples use the **EX3400 ELS syntax** (`interface-mode`, not `port-mode`) and do not require J-Web. An **access port** belongs to one VLAN and carries its data traffic untagged. A **trunk** transports multiple VLANs with 802.1Q tags. A **LAG** combines physical ports into a logical interface such as `ae0`; VLANs and access/trunk mode are then configured on `ae0.0`, not on the individual members.

## Example Layout and Port Numbers

The following layout is assumed for a single **EX3400-48T**:

* **First socket:** `ge-0/0/0`, access VLAN 10 (`DMZ`), no membership in VLAN 1.
* **Normal LAN sockets:** `ge-0/0/1` through `ge-0/0/7` and `ge-0/0/10` through `ge-0/0/47`, access VLAN 1 (`default`).
* **Ninth and tenth sockets:** `ge-0/0/8` and `ge-0/0/9`, Hyper-V uplinks; either a LACP LAG or two independent trunks for SET.

Junos numbers ports starting at **0**. The mapping above means the first, ninth, and tenth sockets of a layout previously numbered from 1. If the device panel already labels ports 9 and 10, these are not automatically `ge-0/0/8` and `ge-0/0/9`. Check cabling and interface identification before changing anything. In a Virtual Chassis, the first number in the interface name may also differ. SFP+ uplinks and the separate `vme` management interface are not part of the LAN port ranges.

> VLAN 10 is a Layer 2 network for the DMZ/firewall connection here. No routing, NAT, or Internet access is configured. VLANs do not replace a firewall. "All VLANs" on the Hyper-V trunk includes the DMZ and VLANs added later; grant this access only to an appropriately trusted host.
{.is-warning}

## Check Existing Configuration and Hyper-V Mode

First back up the active configuration externally as described under [Upgrade Junos via SSH/CLI – Back Up the Configuration Externally](#2-back-up-the-configuration-externally). Preferably use SSH through the separate management interface, not a port being reconfigured. In operational mode (`>`):

```
show interfaces terse | no-more
show configuration interfaces | display inheritance | no-more
show configuration vlans | display set | no-more
show configuration chassis aggregated-devices | display set
show configuration protocols rstp | display inheritance | no-more
show vlans | no-more
show lacp interfaces
```

Check VLAN names, IDs, existing `ae` interfaces, interface ranges, and inherited settings. The examples assume VLAN 1 is named `default`, VLAN 10 can be created as `DMZ`, and `ae0` is unused. VLAN names are case-sensitive: `Default` and `default` are not identical. If these IDs already exist under other names, use those names; do not create a second VLAN definition with the same ID.

On the **Hyper-V host**, in an administrative PowerShell, check the existing mode:

```
Get-VMSwitch | Format-List Name,SwitchType,EmbeddedTeamingEnabled
Get-NetLbfoTeam | Format-Table Name,TeamingMode,LoadBalancingAlgorithm
```

* **SET (Switch Embedded Teaming)** is switch-independent: **no LAG and no LACP on the switch**. Use variant B. This also applies to a switch-independent LBFO team.
* **LACP team:** use variant A only if the peer actually uses LACP and the Windows/Hyper-V version supports this teaming arrangement. LBFO beneath a Hyper-V vSwitch is deprecated and restricted or unsupported on newer versions; prefer SET for a new deployment.
* A **static** team is not the same as LACP. Do not apply the LACP variant to a static team without checking.

## Configure VLANs and Access Ports

Enter configuration mode and first check for pending changes:

```
configure exclusive
show | compare
```

Do not proceed with unexplained changes: a commit applies the entire candidate configuration. The following commands remain uncommitted initially; verification is performed together below.

```
set vlans default vlan-id 1
set vlans DMZ vlan-id 10
```

Assign **only** VLAN 10 to the first port. If it already has directly configured VLAN membership, remove it after checking with `delete interfaces ge-0/0/0 unit 0 family ethernet-switching vlan members`. For inherited membership, first adjust the relevant range or group so this port no longer receives VLAN 1. Also check and selectively remove old trunk/native VLAN settings when changing mode.

```
set interfaces ge-0/0/0 description "DMZ-Firewall"
set interfaces ge-0/0/0 unit 0 family ethernet-switching interface-mode access
set interfaces ge-0/0/0 unit 0 family ethernet-switching vlan members DMZ
```

This corresponds to "native VLAN 10" for a device sending untagged frames; `native-vlan-id` is not required on the access port. The other end must also use an untagged connection to this network.

An interface range can be used for normal LAN ports. **Apply only if these sockets are intended to be ordinary access ports**; do not overwrite existing server trunks, uplinks, or other VLAN assignments. First selectively remove conflicting direct or inherited VLAN memberships. In particular, an existing range covering all ports must exclude the DMZ and Hyper-V ports.

```
set interfaces interface-range LAN-ACCESS member-range ge-0/0/1 to ge-0/0/7
set interfaces interface-range LAN-ACCESS member-range ge-0/0/10 to ge-0/0/47
set interfaces interface-range LAN-ACCESS unit 0 family ethernet-switching interface-mode access
set interfaces interface-range LAN-ACCESS unit 0 family ethernet-switching vlan members default
```

For an individual socket, set the same `unit 0 family ethernet-switching` options directly under its interface name. An access port must not additionally receive `vlan members all`.

If `commit check` reports that an assigned VLAN does not exist, compare the name in the membership with `show vlans | display inheritance` in configuration mode, which also shows inherited definitions. For example, if `Default` was mistakenly set instead of the existing `default`, selectively remove the incorrect entry and set the correct one:

```
delete interfaces interface-range LAN-ACCESS unit 0 family ethernet-switching vlan members Default
set interfaces interface-range LAN-ACCESS unit 0 family ethernet-switching vlan members default
```

Proceed similarly for other affected interfaces or `ae` interfaces. For inherited entries, adjust the responsible range or group; an additional `set` alone does not remove the incorrect membership.

## Variant A: Ninth and Tenth Sockets as a LACP LAG

**Do not apply together with variant B.** Both cables must connect to the same logical LACP peer. Speed and MTU must match.

At least one aggregate must be available for `ae0`:

```
set chassis aggregated-devices ethernet device-count 1
```

**Do not reduce this value to 1** if more aggregate interfaces are already provisioned. In that case, retain the higher existing value. For another `aeN`, the value must be at least `N + 1`.

After checking, remove existing `unit 0` configuration from both member ports; it must not remain alongside the AE assignment. Run the two `delete` commands only for units that actually exist. Also remove inherited units from the responsible range or group. Do not accidentally delete a management address or other required configuration.

```
delete interfaces ge-0/0/8 unit 0
delete interfaces ge-0/0/9 unit 0
set interfaces ge-0/0/8 ether-options 802.3ad ae0
set interfaces ge-0/0/9 ether-options 802.3ad ae0
set interfaces ae0 description "Hyper-V-LACP"
set interfaces ae0 aggregated-ether-options minimum-links 1
set interfaces ae0 aggregated-ether-options lacp active
set interfaces ae0 unit 0 family ethernet-switching interface-mode trunk
set interfaces ae0 unit 0 family ethernet-switching vlan members all
```

After checking, remove existing RSTP entries for the physical LAG members and configure RSTP on the aggregate if needed. This example assumes that both physical entries exist directly and RSTP is to be explicitly configured on `ae0`:

```
delete protocols rstp interface ge-0/0/8
delete protocols rstp interface ge-0/0/9
set protocols rstp interface ae0
```

Run the `delete` commands only for direct entries that exist. For inherited entries, adjust the responsible group. If `interface all` is already configured, check its effect on `ae0` rather than replacing it indiscriminately or assuming an additional entry is needed. Check RSTP options and effects on the existing topology before making changes. For additional LAGs, use their respective members and `ae` interfaces.

`minimum-links 1` keeps the LAG operational if one member fails. The peer must have matching LACP configuration; an active link alone does not prove the LAG works. A single connection does not automatically use the sum of both link speeds.

For a **different LAG used as an access connection**, set access mode and exactly one VLAN membership on the `ae` interface as well, analogous to the DMZ port. Do not configure physical LAG members as access ports or additionally switch the Hyper-V trunk to access mode.

## Variant B: Hyper-V SET with Two Independent Trunks

With SET, both switchports remain independent. They must not have an `ether-options 802.3ad` binding. When deliberately migrating from an existing LAG, selectively remove these bindings after checking; do not indiscriminately delete an existing AE configuration.

First remove existing VLAN memberships and conflicting inherited access settings from both ports. Then:

```
set interfaces ge-0/0/8 description "Hyper-V-SET-1"
set interfaces ge-0/0/8 unit 0 family ethernet-switching interface-mode trunk
set interfaces ge-0/0/8 unit 0 family ethernet-switching vlan members all
set interfaces ge-0/0/9 description "Hyper-V-SET-2"
set interfaces ge-0/0/9 unit 0 family ethernet-switching interface-mode trunk
set interfaces ge-0/0/9 unit 0 family ethernet-switching vlan members all
```

## Align VLAN Tags Between Switch and Hyper-V

Both trunk variants initially assume **no native VLAN**: VLAN 1, VLAN 10, and all other defined VLANs are transported tagged; without `native-vlan-id`, untagged data traffic is dropped on the trunk. Therefore, check existing native VLAN configuration before applying these examples. The Hyper-V host's management adapter must also match the chosen tagging, or its connectivity may be lost.

Set a normal VM's VLAN ID on its virtual network adapter in Hyper-V; allowing all VLANs on the physical switchport alone does not make the VM a trunk. Configure a matching virtual trunk only for a VM that needs to process multiple VLANs itself. For a VM with a Hyper-V access VLAN, the guest OS normally sends untagged traffic; Hyper-V handles tagging on the uplink. Check host and VM VLAN settings on the **Hyper-V host**:

```
Get-VMNetworkAdapterVlan -ManagementOS
Get-VMNetworkAdapterVlan -VMName "VM-Name"
```

Replace `VM-Name` with the actual name. With `OperationMode: Untagged`, Hyper-V sends traffic from that adapter over the uplink without a VLAN tag; without a native VLAN on the switch trunk, it cannot enter the intended VLAN there. Alternatively, configure the appropriate Hyper-V access VLAN on the virtual adapter so Hyper-V tags its uplink traffic. The choice must match the existing VLAN and firewall configuration.

If untagged traffic should deliberately enter VLAN 1 (`default`) with **variant B**, and that VLAN is already allowed on the trunk, add the following to **both** independent SET ports in configuration mode:

```
set interfaces ge-0/0/8 native-vlan-id 1
set interfaces ge-0/0/9 native-vlan-id 1
```

For **variant A**, configure the equivalent setting directly on `ae0` instead (`set interfaces ae0 native-vlan-id 1`), not on the LAG members. Use only the setting appropriate to the selected variant. With ELS, `native-vlan-id` is directly under the interface, not under `family ethernet-switching`. Align the native VLAN and allowed VLANs at both ends; verify ingress assignment and outgoing tagging against vendor documentation and a connectivity test.

A successful ping between two VMs on the same host does not prove connectivity over the physical uplink. After the change, also test traffic between a VM and the physical LAN, as well as required tagged VLANs, and confirm only after successful tests as described below.

`vlan members all` means **VLANs defined on the switch**, not automatically every ID from 1 through 4094. Additional VLANs must first be created. Example for an additional VLAN that is needed:

```
set vlans SERVER vlan-id 20
```

Both trunk variants then automatically include this VLAN. To restrict the LAG's allowed VLANs, first remove the existing `all` membership and set an explicit list; for independent trunks, make the same change on both ports:

```
delete interfaces ae0 unit 0 family ethernet-switching vlan members
set interfaces ae0 unit 0 family ethernet-switching vlan members [ default DMZ SERVER ]
```

This list is a separate example and assumes the three named VLANs exist; include only VLANs actually required.

## Apply Changes Safely and Test

In configuration mode (`#`), check the resulting interface configuration, including inherited port assignments, and then the complete diff. `show | compare` alone does not show unchanged inherited memberships. Proceed only once no unexpected changes or memberships remain:

```
show interfaces | display inheritance | no-more
show protocols rstp | display inheritance | no-more
show | compare
commit check
commit confirmed 10
exit
```

The switch automatically rolls back after ten minutes unless the change is confirmed. During testing, do not run another `commit` or `commit check`, as this can confirm the pending confirmed commit. Within that time, check in operational mode (`>`):

```
show vlans | no-more
show ethernet-switching table | no-more
```

For **variant A**, additionally:

```
show interfaces ae0 terse
show lacp interfaces ae0
```

Both members should be synchronized through LACP and collecting/distributing data (`Collecting`/`Distributing`). For **variant B**, check both physical links instead; no LACP peer is expected there.

Do not check only link status: the first socket must belong exclusively to VLAN 10 and normal LAN ports to VLAN 1. Test management access, desired DMZ/LAN traffic, and every required Hyper-V VLAN connection. For a redundancy test, disconnect and reconnect one cable at a time, never both together. If a test fails, do not confirm; wait for rollback or clarify the cause.

Only after successful tests, re-enter configuration mode, ensure there are no new pending changes, and confirm:

```
configure exclusive
show | compare
commit
exit
```

Then back up the working configuration [externally](#2-back-up-the-configuration-externally). Do not mistake a timer rollback for a successful commit.

# Upgrade Junos via SSH/CLI

This procedure requires neither J-Web nor a USB drive or serial console cable. First obtain the appropriate installation package on the PC, then transfer it using SCP over the existing SSH connection. The switch itself does not need Internet access for this.

> The following procedure applies to a single EX switch with one Routing Engine. A Virtual Chassis with multiple members or a system with two Routing Engines requires an appropriate separate upgrade procedure. Rebooting interrupts network traffic and SSH. Plan a maintenance window, reliable power, and a fallback: if the switch fails to boot or management remains unreachable, on-site or console access may be required.
{.is-warning}

## 1. Check Software Version and Prerequisites

Log in via SSH with an authorized administrator account. In the following examples, adapt the previously used example address `192.168.10.2` and username to your environment. Run switch commands in **Junos operational mode (`>`)**, not in the shell (`%`) or configuration mode (`#`):

```
show version | no-more
show virtual-chassis | no-more
show chassis routing-engine | no-more
show system storage
show system alarms
show chassis alarms
```

Record the model and current Junos version. For the target release, check the vendor recommendation, release notes, supported upgrade path, and model-specific prerequisites. Do not skip an arbitrary number of releases; identify any intermediate releases beforehand and repeat the procedure, including rebooting and verification, for each step.

### Installation Packages, J-Web, and Download Access

The download portal offers options including **Junos**, **Junos SR**, and **J-Web**:

* **Junos** and **Junos SR** are Junos OS installation images. `SR` means *Service Release* (for example, `22.4R3-S9`); it is not an additional package to install alongside the regular Junos package. Select exactly **one** matching **Install Package** for the switch model or platform and the planned, supported target release. Choose Junos SR instead of another Junos target when that is the recommended target, not in addition to it. The USB/Install Media image is not the package for the SCP/CLI procedure described here.
* **J-Web** is optional. On EX switches running Junos `14.1X53-D10` or later, the J-Web Platform package is included with Junos and provides basic features. Install the separate **J-Web Application package** only if you need the full J-Web interface. If you do not need the full web interface, this package is not required.

For a Junos upgrade, install the Junos package first, reboot, and verify the new release. The separately installed J-Web Application package is removed during the Junos upgrade; if you need it, install the application compatible with the new Junos major release afterward. Juniper says a separate reboot is not required after installing the J-Web package. You do not need to install every intermediate J-Web Application version: a later application version for the same Junos release supersedes the earlier one. First check the compatibility table and release notes, though; some J-Web versions require a particular minimum Junos service release. This is separate from the Junos OS upgrade path: for Junos itself, still follow the supported path and do not skip required intermediate releases.

**Download access:** Seeing a package listed does not necessarily mean it can be downloaded without signing in or having the required entitlement. Juniper may restrict downloads based on the support account and entitlement for the registered product or contract; the exact requirement depends on the product and download. If access is blocked, ask the Juniper account administrator or support-contract owner to associate the device/account, or contact the seller, an authorized Juniper partner, or Juniper Support with the serial number and proof of purchase/contract to clarify eligibility. Ask them whether a support contract is required. Do not use unofficial firmware mirrors or someone else’s account; provenance, integrity, and usage rights cannot be reliably established that way.

`junos-paket.tgz` below is only a placeholder: use the actual downloaded filename in every command.

For **EX2300, EX3400, and EX4100** switches, Juniper requires at least **620 MB of free storage before transferring the package to `/var/tmp`**. Check the relevant filesystem with `show system storage`. If space is insufficient, first save required files and logs externally; confirm `request system storage cleanup` only after reviewing the files proposed for deletion. Do not indiscriminately delete directories. Resolve existing alarms and unexplained configuration changes before upgrading.

## 2. Back Up the Configuration Externally

The backup has two steps: first write the active configuration to a file on the switch, then copy that file to the PC. It is an external backup only after the local copy has been transferred successfully and checked.

On the **switch (`>`)**, write the active configuration to a file:

```
show configuration | save /var/tmp/config-before-upgrade.conf
```

Check that saving succeeded. Then download the file in a **second terminal on the PC**, not inside the SSH session. This example uses PowerShell with OpenSSH:

```
scp -O switchadmin@192.168.10.2:/var/tmp/config-before-upgrade.conf ".\config-before-upgrade.conf"
```

Check that the local backup file is complete and store it securely; it may contain sensitive configuration data. A backup only on the switch is insufficient: an upgrade may clear `/var/tmp`.

`-O` uses an uppercase O and forces the legacy SCP protocol. Current OpenSSH clients otherwise use SFTP by default, which may not be enabled on the switch. If an older client reports an unknown `-O` option, use the same command without that option. Enter passwords only when prompted, not in commands. Verify SSH host keys; if a key changes unexpectedly, do not disable verification or remove the saved key without checking.

## 3. Transfer and Verify the Installation Package

In the **PC terminal**, change to the directory containing the downloaded package and transfer the file:

```
scp -O ".\junos-paket.tgz" switchadmin@192.168.10.2:/var/tmp/
```

Proceed only after a successful transfer. On the **switch (`>`)**, check the file and its SHA-256 checksum:

```
file list /var/tmp/junos-paket.tgz detail
file checksum sha-256 /var/tmp/junos-paket.tgz
```

The checksum must match the SHA-256 checksum published for that exact package in the vendor portal. If it differs, do not install; obtain the file again from the trusted source and transfer it again.

## 4. Install the Package

On the **switch (`>`)**:

```
request system software add /var/tmp/junos-paket.tgz
```

Wait for installation to finish and check the output for successful package and configuration validation and completed installation. If an error occurs, do not proceed with rebooting. Do not indiscriminately add options such as `no-validate` or `force-host`; use them only for an explicitly documented requirement for the specific model and upgrade path.

During installation, do not power off the switch, interrupt the process, or change the configuration in parallel. If SSH disconnects unexpectedly, reconnect and first clarify the installation status; do not blindly repeat the installation command.

## 5. Reboot and Verify the Result

Only after installation has completed successfully, on the **switch (`>`)**:

```
request system reboot
```

Confirm if prompted. SSH disconnects; allow several minutes for startup to complete. Then log in again from the **PC terminal**:

```
ssh switchadmin@192.168.10.2
```

On the **switch (`>`)**:

```
show version | no-more
show system uptime
show interfaces terse | no-more
show system alarms
show chassis alarms
```

The displayed Junos version must match the planned target for this step. Also check management access, important interfaces, and actual network traffic. If anything differs, do not proceed to another release; save the messages and plan recovery or a downgrade using the model-specific vendor instructions. After successful completion, back up the configuration [externally](#2-back-up-the-configuration-externally).

A Junos upgrade does not guarantee that a J-Web issue will be resolved. The optional J-Web installation and version compatibility are described above under **Installation Packages, J-Web, and Download Access**.

# Sources

* [Juniper: Recovering Root Password on Switches](https://networkingdocs.hpe.com/documentation/us/en/software/junos/user-access/topics/topic-map/recovering-root-password.html#id-troubleshooting-loss-of-the-root-password)
* [Juniper: Recovering Root Password on Junos OS with Upgraded FreeBSD](https://networkingdocs.hpe.com/documentation/us/en/software/junos/user-access/topics/topic-map/recovering-root-password.html#id-recovering-the-root-password-on-junos-os-with-upgraded-freebsd)
* [Juniper Feature Explorer: Junos with Upgraded FreeBSD](https://apps.juniper.net/feature-explorer/feature/6774)
* [Juniper: Connect EX3400 to Console and Management Network](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-connecting-to-management-device.html)
* [Juniper: EX3400 Chassis and Ports](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-chassis.html)
* [Juniper: EX3400 Transceivers and Hardware Compatibility](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-network-cable-transceiver-planning.html)
* [Juniper: Display PIC Status](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/show-chassis-pic.html)
* [Juniper: Display Virtual Chassis Ports](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/show-virtual-chassis-vc-port.html)
* [Juniper: EX3400 Factory Configuration and Initial Setup](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-configuring-junos-os.html)
* [Juniper: Configuring HTTPS Web Management](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/statement/https-edit-system.html)
* [Juniper: Restarting Junos Processes](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/restart.html)
* [Juniper: Installing and Upgrading Software on EX Switches](https://networkingdocs.hpe.com/documentation/us/en/software/junos/junos-install-upgrade/topics/topic-map/install-software-on-ex.html)
* [Juniper: Junos OS Installation Package Names](https://networkingdocs.hpe.com/documentation/us/en/software/junos/junos-install-upgrade/topics/topic-map/software-install-and-upgrade-overview.html#id-junos-os-installation-package-names)
* [Juniper: Suggested Junos Releases to Consider (KB21476)](https://supportportal.juniper.net/s/article/Junos-Software-Versions-Suggested-Releases-to-Consider-and-Evaluate)
* [Juniper: Calculating a File's SHA-256 Checksum](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/file-checksum-sha-256.html)
* [OpenSSH: SCP and the -O Option](https://man.openbsd.org/scp)
* [Juniper: J-Web Packages and Release Compatibility](https://networkingdocs.hpe.com/documentation/us/en/software/jweb-ex/jweb-ex-app-package-faq/jweb-ex-application-package/topics/concept/jweb-ex-app-package-faq.html)
* [Juniper: Software Downloads](https://support.juniper.net/support/downloads/)
* [Juniper: Contact Support](https://support.juniper.net/support/requesting-support/)
* [Juniper: Layer 2 Configuration with ELS, Access and Trunk Ports](https://networkingdocs.hpe.com/documentation/us/en/software/junos/multicast-l2/topics/topic-map/layer-2-understanding.html)
* [Juniper: Configuring Aggregated Ethernet Interfaces](https://networkingdocs.hpe.com/documentation/us/en/software/junos/interfaces-ethernet-switches/topics/topic-map/switches-interface-aggregated.html)
* [Juniper: LACP for Switches](https://networkingdocs.hpe.com/documentation/us/en/software/junos/interfaces-ethernet-switches/topics/topic-map/aggregated-ethernet-lacp-switches.html)
* [Juniper: Native VLAN ID and ELS Hierarchy](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/statement/native-vlan-id-edit-interfaces-qfx-series.html)
* [Microsoft: Host Network Requirements and Switch-Independent SET](https://learn.microsoft.com/en-us/azure/azure-local/concepts/host-network-requirements)
* [Microsoft: SET and Replacing LBFO Beneath Hyper-V](https://techcommunity.microsoft.com/blog/networkingblog/teaming-in-azure-stack-hci/1070642)
* [Microsoft: VLAN Settings for Virtual Hyper-V Network Adapters](https://learn.microsoft.com/en-us/powershell/module/hyper-v/set-vmnetworkadaptervlan)
* [Juniper: Commit and Automatic Rollback with commit confirmed](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/commit.html)
* [Juniper: Configuring Automatic Software Retrieval with ZTP](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/statement/auto-image-upgrade-edit-chassis.html)
* [Juniper: Displaying DHCP Client Bindings (Platform-Dependent Command Reference)](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/show-dhcp-client-binding-srx.html)
