---
title: Installieren des Commerce Optimizer-Connectors und Überprüfen der Synchronisierung
description: Verwenden Sie Adobe CX Enterprise Coworker, um den Commerce Optimizer-Connector unter Commerce PaaS zu installieren, die Integration zu aktivieren und die anfängliche Katalogsynchronisierung zu überprüfen.
feature:
  - Paas
  - Install
  - Integration
  - Catalog Management
topic: Commerce
role: Admin, User
level: Intermediate
doc-type: Technical Video
duration: 328
last-substantial-update: 2026-12-14
jira: KT-23401
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: ef0c45ae-6bee-4821-a65e-e1e118e8a01c
    internal-label: Commerce Optimizer
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
TQID: https://experienceleague.adobe.com/nryhlpvV5S1RIrVY2wpG7i0vNmt0EMwCsN0IFEX6sC4
source-git-commit: 784cb93358e13c078cb3b29ebcf723c2cc0e10d6
workflow-type: tm+mt
source-wordcount: '229'
ht-degree: 0%
---
# Installieren des Commerce Optimizer-Connectors und Überprüfen der Synchronisierung

Erfahren Sie, wie Adobe CX Enterprise Coworker Sie durch die Installation des Adobe Commerce Optimizer-Connectors auf Adobe Commerce in Cloud-Infrastrukturen (PaaS), die Aktivierung der Integration und die Überprüfung der anfänglichen Katalogsynchronisierung führt. Diese Sitzung setzt die Serie nach dem Erfassen der Verbindungsdetails und API-Anmeldeinformationen fort.

## Für wen ist dieses Video bestimmt?

* Adobe Commerce-Administratoren
* Benutzerinnen und Benutzer, die eine durch Kollegen unterstützte Commerce Optimizer-Integration mit einem Commerce-Backend einrichten

## Videoinhalt

* Verwenden Sie den Composer-Befehl von Coworker und Copilot in VS Code , um den Connector zu installieren, die lokalen Änderungen zu validieren und sie in der Commerce Cloud-Umgebung bereitzustellen.
* Aktivieren Sie die Integration mit `bin/magento aco:config:init` unter Verwendung der Organisations-ID, Mandanten-ID, Client-ID und des für die Verbindung gesammelten Client-Geheimnisses. Die Mandanten-ID ist die Commerce Optimizer-Instanz-ID.
* Überprüfen Sie die Erstsynchronisierung unter **System > Datenübertragung > Status der Daten-Feed-Synchronisierung** in Commerce Admin und **Datensynchronisierung** in Commerce Optimizer.

Halten Sie API-Anmeldeinformationen, insbesondere das Client-Geheimnis, geheim. Diese exemplarische Anleitung zu Connectoren gilt für Adobe Commerce Cloud oder selbstgehostete Commerce-Backends. Überspringen Sie diese Anleitung, wenn Sie ein anderes Commerce-Backend verwenden.

Wenn der Connector installiert und die Katalogsynchronisierung überprüft wurde, kehren Sie für den nächsten Schritt in der Implementierung zu Coworker zurück.

>[!VIDEO](https://video.tv.adobe.com/v/3510546?captions=ger&learn=on)
