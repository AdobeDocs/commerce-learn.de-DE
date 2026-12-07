---
title: Aufspaltung des Zahlungs-POC — Voraussetzungen und Einrichtung der Umgebung
description: Erfahren Sie, wie Sie Commerce, Admin für COD und Store-Guthaben, OAuth-Integration, I/O-Ereignisse, App Builder und AIO CLI einrichten, bevor die Aufspaltung zur Zahlungserstellung auffordert.
feature: App Builder, Configuration, Eventing, Extensibility, Paas, Payments, REST
topic: App Builder, Commerce, Development, I/O Events, Integrations, Runtime
role: Developer, User
level: Intermediate
doc-type: Tutorial
duration: 262
jira: KT-20902
last-substantial-update: 2026-04-27
source-git-commit: 63ac13d8c5a97ee81dcdd1f3785a9875aaf2a4db
workflow-type: tm+mt
source-wordcount: '776'
ht-degree: 5%
---
# Aufspaltung des Zahlungs-POC: Voraussetzungen und Einrichtung der Umgebung

Führen Sie jeden Schritt in diesem Tutorial aus, bevor Sie eine der Build-Anweisungen ausführen. Das Fehlen eines einzelnen Schritts ist der häufigste Grund dafür, dass der Fluss während des Tutorials unterbrochen wird.

## &#x200B;1. Adobe Commerce-Anforderungen

* Adobe Commerce **2.4.5 oder höher** (On-Premise oder Commerce Cloud)
* Git-Zugriff auf das Commerce-Projekt (Sie fügen ein Modul unter `app/code/` hinzu)
* Zugriff auf **[!UICONTROL Commerce Admin]**

### Nur Commerce Cloud: I/O-Eventing aktivieren

Fügen Sie `.magento.env.yaml` Folgendes hinzu und stellen Sie es bereit, bevor Sie das Modul hinzufügen:

```yaml
stage:
  global:
    ENABLE_EVENTING: true
```

> **Warnung:** Diese Bereitstellung muss erfolgreich abgeschlossen werden, bevor die I/O-Ereignismodulabhängigkeit aufgelöst werden kann.


## &#x200B;2. Commerce Admin-Konfiguration

Führen Sie diese Schritte vor allen anderen Schritten aus. Der Checkout-JavaScript hängt von den exakten Zeichenfolgen-Übereinstimmungen ab.

### 2a. Nachnahme mit dem genauen Titel aktivieren

**[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Payment Methods]** > **[!UICONTROL Cash On Delivery Payment]**

* **[!UICONTROL Enabled]**: **Ja**
* **[!UICONTROL Title]**: **`Cash`** (Diese exakte Zeichenfolge entspricht der Checkout-JavaScript)

> **Hinweis:** Wenn Ihr Store eine andere Cash-on-Delivery (COD)-Implementierung oder einen anderen Titel verwendet, passen Sie `payment-method-helper.js` im Commerce-Modul an.

### 2b. Filialkredit aktivieren

**[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Customers]** > **[!UICONTROL Customer Configuration]** > **[!UICONTROL Store Credit Options]**

* **[!UICONTROL Enable Store Credit Functionality]**: **Ja**

### 2c. Hinzufügen von Warenkorb-Guthaben zu einem Testkunden

**[!UICONTROL Customers]** > **[!UICONTROL All Customers]** > *[Ihr Testkunde]* > **[!UICONTROL Store Credit]** > **[!UICONTROL Update Balance]**

Mindestens **$50** im Ladenguthaben hinzufügen. Testen Sie mit einer Bestellung unter insgesamt $100.

### 2 T. Erstellen der Commerce-Integration

**[!UICONTROL System]** > **[!UICONTROL Integrations]** > **[!UICONTROL Add New Integration]**

* **[!UICONTROL Name]**: `Split Payment App Builder` (oder ein beliebiger von Ihnen bevorzugter Name)
* Geben Sie auf der Registerkarte **[!UICONTROL API]** mindestens Folgendes ein:
  * `Magento_Sales::actions` (erforderlich für den Endpunkt `cash-received`)
  * `Magento_Sales::cancel` (erforderlich für den Endpunkt `cash-decline`)
  * Verwaltung von Angeboten oder Warenkörben (vollständig oder eine relevante Teilmenge)
  * **[!UICONTROL Customer balance]** (vollständig oder eine relevante Teilmenge)

Select **[!UICONTROL Save]**, dann **[!UICONTROL Activate]**.

**Kopieren Sie alle vier Werte; sie werden nur einmal angezeigt:**

| Wert | Umgebungsvariable |
| --- | --- |
| Consumer Key | `COMMERCE_CONSUMER_KEY` |
| Verbrauchergeheimnis | `COMMERCE_CONSUMER_SECRET` |
| Zugriffstoken | `COMMERCE_ACCESS_TOKEN` |
| Zugriffstoken-Geheimnis | `COMMERCE_ACCESS_TOKEN_SECRET` |

Speichern Sie diese Werte sicher. Sie benötigen sie in jeder App Builder `.env`-Datei.


## &#x200B;3. Adobe Developer Console und App Builder

* Zugriff auf eine Adobe Developer Console-Organisation
* Ein **App Builder-Projekt** (neu oder wiederverwendet)
* Ein Arbeitsbereich wurde konfiguriert. Die Eingabeaufforderungen gehen von **[!UICONTROL Stage]** aus
* **[!UICONTROL Adobe I/O Events]** wurde als Service zum Arbeitsbereich hinzugefügt
* **Commerce** ist als Ereignisanbieter für den Arbeitsbereich verbunden

Der im Konzeptnachweis verwendete Ereigniscode lautet: `com.adobe.commerce.observer.sales_order_place_before`

Wenn Sie Commerce nicht als Ereignisanbieter verbunden haben, lesen Sie [Konfigurieren von Commerce für die Ereignisausgabe an Adobe I/O](https://developer.adobe.com/commerce/extensibility/events/configure-commerce/){target="_blank"} im Handbuch zur Commerce-Erweiterbarkeit.


## &#x200B;4. Lokale Entwicklungsumgebung

```bash
# Required versions
node --version    # 18.x or later
npm --version     # any recent version

# Adobe I/O CLI
npm install -g @adobe/aio-cli

# Authenticate
aio login

# Select your project and workspace
aio app use
# Confirm the org, project, and workspace shown are correct
```


## &#x200B;5. Zwei Projektverzeichnisse

In diesem Tutorial werden zwei separate Ordnerstämme verwendet. Getrennt halten.

**Stammordner des Commerce-Projekts** (Ihr Magento-Git-Repository):

```text
<commerce-root>/
└── app/code/Client/SplitPayment/   ← Module goes here
```

**Stammordner des App Builder-Projekts** (der Ordner `split-payment-orchestrator` aus dem Quellpaket oder ein neues Projekt, das Sie erstellen):

```text
split-payment-orchestrator/
├── app.config.yaml
├── package.json
├── .env                            ← Copy from .env.example, then fill in
└── actions/
```


## &#x200B;6. entity_id verglichen mit increment_id

> **Verwenden Sie `entity_id` (die numerische Datenbank-ID) immer und nicht `increment_id` (z. B. `000000042`) in REST-Aufrufen.**

`entity_id` in der **[!UICONTROL Commerce Admin]**-Bestell-URL finden:

```text
/admin/sales/order/view/order_id/42/   →   entity_id = 42
```

Oder vom Simulationsskript:

```bash
node scripts/simulate-split-payment.mjs show 42
```


## &#x200B;7. Der Schwellenwert von 100 Dollar

Die aufgeteilte Zahlungs-Benutzeroberfläche und der Schwellenwert zielen auf Bestellungen von **$100.00 oder weniger** ab. Der Fluss verhält sich wie folgt:

* **Um oder unter 100 $:** Die Aufspaltungs-Zahlungs-Benutzeroberfläche wird angezeigt. Der Kunde kann eine Aufteilung von Bargeld und Warenkorb-Guthaben festlegen
* **Über $100:** `CheckoutPlugin` gibt beim Zahlungsschritt einen Fehler aus

Erstellen Sie zum Testen einen Warenkorb, dessen Zwischensumme, Versandkosten und Steuer **kleiner oder gleich 100 $** sind (z. B. ein Produkt unter 90 $, sodass Versand und Steuer immer noch unter die Obergrenze passen).

Der Schwellenwert wird gespeichert in:

* Commerce-Konfiguration: `split_payment/general/threshold` (Standard `100` in `etc/config.xml`)
* App Builder-Umgebung: `PAYMENT_THRESHOLD=100` (muss mit Commerce übereinstimmen)


## &#x200B;8. Fastly (nur Commerce Cloud)

App Builder-Aktionen rufen Commerce über REST auf (`/rest/V1/split-payment/orders/...`). Wenn Ihr Commerce Cloud-Projekt Fastly mit IP-Zulassungsauflistung verwendet, müssen die Egress-IP-Adressen der App Builder-Laufzeitumgebung auf die Zulassungsliste gesetzt werden.

**Überprüfen:** Führen Sie zuerst das Simulationsskript aus (direkte cURL mit OAuth-Signierung). Wenn dies funktioniert, die App Builder-Aktion jedoch `403` zurückgibt, blockiert Fastly wahrscheinlich die Anfrage.

Verwenden Sie die aktuelle Dokumentation von Adobe für App Builder Egress-IP-Bereiche und fügen Sie sie nach Bedarf zu Ihrer Fastly-Konfiguration hinzu.


## Verifizierungs-Checkliste

Bevor Sie mit den Buildaufforderungen beginnen, bestätigen Sie Folgendes:

* [ ] Commerce-Version ist 2.4.5 oder höher
* [ ] I/O-Eventing ist aktiviert (Commerce Cloud) und bereitgestellt
* [ ] Nachnahme wird aktiviert, wobei der Titel genau auf `Cash` gesetzt ist.
* [ ] Gutschrift für Speicher ist aktiviert
* [ ] Der Testkunde hat mindestens 50 USD Warenkorb-Guthaben
* [ ] Die Commerce-Integration wird erstellt und aktiviert, und alle vier OAuth-Werte werden gespeichert
* [ ] Für das App Builder-Projekt ist der E/A-Ereignisdienst und der Commerce-Ereignisanbieter konfiguriert
* [ ] `aio login` ist abgeschlossen und der richtige Arbeitsbereich wird mit `aio app use` ausgewählt
* [ ] Node.js 18 oder höher wird installiert und die `aio`-CLI wird installiert
* [ ] `.env` Dateien werden pro [Aufspaltungs-Zahlungs-POC vorbereitet: Umgebungsvariablen-Referenz](./env-reference.md) (und Ihr Quellpaket, falls Sie einen verwenden)


{{$include /help/_includes/split-payment-ai-tools-related-links.md}}
