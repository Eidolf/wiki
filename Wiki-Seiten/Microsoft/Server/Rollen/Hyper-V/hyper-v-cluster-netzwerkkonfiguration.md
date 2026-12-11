---
title: Hyper-V Cluster Netzwerkkonfiguration
description: 
published: true
date: 2026-12-11T17:01:08.988Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:33:40.708Z
---

# Hyper-V Cluster und Netzwerkkarten Bindungen

## Management-Netzwerk

Über das Management-Netzwerk wird mit den Hyper-V Hosts kommuniziert. Hierzu gehört unteranderem Dateizugriff, WMI-Zugriffe, das Backup und Kommunikation der Systemcenter Agenten. Dieses Netz hat deshalb sowohl IP wie auch den “Client für Microsoft Netzwerk” und auch die “Datei und Druckfreigabe” gebunden.

## CSV- oder Heartbeat-Netzwerk

Über dieses Netz stellt der Cluster einerseits fest, ob es den anderen Cluster Knoten gut geht (Heartbeat) und andererseits wird hierrüber bei Ausfall einer Storageanbindung eines Host der Traffic zum Storage über einen anderen Host umgeleitet. Ebenso wird dieses Netz benutzt, wenn z.B. beim Backup eines CSV Volumes über den Koordinator-Node exclusive auf den Storage zugegriffen wird. Dieses Netz muss deshalb sowohl IP, wie auch den “Client für Microsoft Netzwerk” und auch die “Datei und Druckfreigabe” gebunden haben.

## VM-Netzwerk

Über das VM-Netzwerk kommunizieren die virtuellen Maschinen mit ihrem “normalen” Netzwerk. Im Hyper-V sollten diese Karten nichts gebunden haben, außer das ”Protokoll für Microsoft virtuelle Netzwerk-Switch”.

## Livemigrations-Netzwerk

Über dieses Netz wird bei der Livemigration der Speicher der VM von einem Cluster Knoten auf den anderen übertragen. Da die VM weiterläuft und dadurch noch während der ersten Übertragung des Speichers schon wieder Veränderungen an dem Speicher vorkommen, sollte dieses Netz sehr performant angebunden sein. In der Beispielkonfiguration ist sowohl IP wie auch die “Client für Microsoft Netzwerk” und auch die “Datei und Druckfreigabe” gebunden. Die letzten beiden sind aus gründen der Redundanz für das CSV Netz vorhanden und können auch wegfallen.

## iSCSI-Netzwerk

Das letzte Netzwerk ist die iSCSI Anbindung. Sie dient als Anbindung der Cluster Knoten an ein vorhandenes iSCSI Storage System. Hier ist nur die IP Bindung notwendig.

## Quelle:
http://www.hyper-v-server.de/management/hyper-v-cluster-und-netzwerkkarten-bindungen/