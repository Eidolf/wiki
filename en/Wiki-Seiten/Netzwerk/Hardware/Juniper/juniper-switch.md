---
title: Juniper Switch
description: Initial access, password recovery, and CLI upgrades on Juniper switches running Junos OS
published: true
date: 2026-12-13T02:15:47.004Z
tags: juniper, switch, junos, ex3400
editor: markdown
dateCreated: 2026-12-11T19:23:48.942Z
---

# Juniper Switch

This page describes initial access, password recovery, and a software upgrade via CLI on a Juniper EX switch running Junos OS. Details of the boot menu and interfaces may vary depending on the model and Junos version; specifics for the EX3400 are marked accordingly.

> Only perform on devices for which you have authorization. Rebooting interrupts network traffic. For a Virtual Chassis or a production switch, check the impact and maintenance window beforehand.
{.is-warning}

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

Obtain the **Install Package** matching the model and architecture from the official Juniper download portal on the PC; an authorized vendor account may be required. Do not use a USB image, Install Media package, or J-Web Application package as a Junos upgrade. `junos-paket.tgz` below is only a placeholder: use the actual downloaded filename in every command.

For **EX2300, EX3400, and EX4100** switches, Juniper requires at least **620 MB of free storage before transferring the package to `/var/tmp`**. Check the relevant filesystem with `show system storage`. If space is insufficient, first save required files and logs externally; confirm `request system storage cleanup` only after reviewing the files proposed for deletion. Do not indiscriminately delete directories. Resolve existing alarms and unexplained configuration changes before upgrading.

## 2. Back Up the Configuration Externally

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

The displayed Junos version must match the planned target for this step. Also check management access, important interfaces, and actual network traffic. If anything differs, do not proceed to another release; save the messages and plan recovery or a downgrade using the model-specific vendor instructions. After successful completion, back up the configuration externally again.

A Junos upgrade does not guarantee that a J-Web issue will be resolved. If the separate J-Web Application package is used, check its compatibility with the new Junos major release and install the matching version if necessary; it does not replace the Junos installation package.

# Sources

* [Juniper: Recovering Root Password on Switches](https://networkingdocs.hpe.com/documentation/us/en/software/junos/user-access/topics/topic-map/recovering-root-password.html#id-troubleshooting-loss-of-the-root-password)
* [Juniper: Recovering Root Password on Junos OS with Upgraded FreeBSD](https://networkingdocs.hpe.com/documentation/us/en/software/junos/user-access/topics/topic-map/recovering-root-password.html#id-recovering-the-root-password-on-junos-os-with-upgraded-freebsd)
* [Juniper Feature Explorer: Junos with Upgraded FreeBSD](https://apps.juniper.net/feature-explorer/feature/6774)
* [Juniper: Connect EX3400 to Console and Management Network](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-connecting-to-management-device.html)
* [Juniper: EX3400 Chassis and Ports](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-chassis.html)
* [Juniper: EX3400 Factory Configuration and Initial Setup](https://networkingdocs.hpe.com/documentation/us/en/hardware/ex3400/topics/topic-map/ex3400-configuring-junos-os.html)
* [Juniper: Configuring HTTPS Web Management](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/statement/https-edit-system.html)
* [Juniper: Restarting Junos Processes](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/restart.html)
* [Juniper: Installing and Upgrading Software on EX Switches](https://networkingdocs.hpe.com/documentation/us/en/software/junos/junos-install-upgrade/topics/topic-map/install-software-on-ex.html)
* [Juniper: Suggested Junos Releases to Consider (KB21476)](https://supportportal.juniper.net/s/article/Junos-Software-Versions-Suggested-Releases-to-Consider-and-Evaluate)
* [Juniper: Calculating a File's SHA-256 Checksum](https://networkingdocs.hpe.com/documentation/us/en/software/junos/cli-reference/topics/ref/command/file-checksum-sha-256.html)
* [OpenSSH: SCP and the -O Option](https://man.openbsd.org/scp)
* [Juniper: J-Web Packages and Release Compatibility](https://networkingdocs.hpe.com/documentation/us/en/software/jweb-ex/jweb-ex-app-package-faq/jweb-ex-application-package/topics/concept/jweb-ex-app-package-faq.html)
