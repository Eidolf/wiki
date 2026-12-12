---
title: Hyper-V Cluster Network Configuration
description: 
published: true
date: 2026-12-11T17:01:08.988Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:33:40.708Z
---

# Hyper-V Cluster and Network Adapter Bindings

## Management Network

The management network is used to communicate with the Hyper-V hosts. This includes file access, WMI access, backups, and communication with System Center agents. Therefore, this network has IP as well as "Client for Microsoft Networks" and "File and Printer Sharing" bound.

## CSV or Heartbeat Network

Through this network, the cluster determines whether the other cluster nodes are healthy (heartbeat), and if a host loses its storage connection, traffic to the storage is redirected via another host. This network is also used when, for example, backing up a CSV volume requires exclusive access to the storage through the coordinator node. Therefore, this network must have IP as well as "Client for Microsoft Networks" and "File and Printer Sharing" bound.

## VM Network

The virtual machines communicate with their "normal" network over the VM network. In Hyper-V, these adapters should have nothing bound except the "Microsoft Network Adapter Multiplexor Protocol" / "Hyper-V Extensible Virtual Switch" ("Protokoll für Microsoft virtuelle Netzwerk-Switch").

## Live Migration Network

During live migration, the VM's memory is transferred from one cluster node to another over this network. Because the VM continues running and memory keeps changing while the initial transfer is taking place, this network should have very high performance. In the example configuration, IP as well as "Client for Microsoft Networks" and "File and Printer Sharing" are bound. The latter two are present for redundancy with the CSV network and can also be omitted.

## iSCSI Network

The final network is the iSCSI connection. It connects the cluster nodes to an existing iSCSI storage system. Only the IP binding is required here.

## Source:
http://www.hyper-v-server.de/management/hyper-v-cluster-und-netzwerkkarten-bindungen/