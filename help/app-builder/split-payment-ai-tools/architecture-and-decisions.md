---
title: Aufspaltung des Zahlungs-POC - Architektur- und Design-Entscheidungen
description: Erfahren Sie, wie der Split-Payment-POC den Synchronisierungs-Checkout mit Commerce und I/O-gesteuerte Schritte mit App Builder zuordnet, einschließlich Erweiterungsattributen, REST und fünf Plug-in-Edge-Fällen.
feature: App Builder, Eventing, Extensibility, Paas, Payments, REST
topic: App Builder, Commerce, Development, I/O Events, Integrations, Runtime
role: Developer, User
level: Intermediate
doc-type: Tutorial
duration: 293
jira: KT-20902
last-substantial-update: 2026-04-27
source-git-commit: 63ac13d8c5a97ee81dcdd1f3785a9875aaf2a4db
workflow-type: tm+mt
source-wordcount: '863'
ht-degree: 1%
---
# Aufspaltung des Zahlungs-POC: Architektur- und Design-Entscheidungen

Auf dieser Seite werden die architektonischen Optionen hinter dem aufgeteilten Zahlungsnachweis des Konzepts erläutert. Lesen Sie es, bevor Sie die Build-Eingabeaufforderungen in dieser Reihe verwenden, damit Sie verstehen, wie jede Komponente strukturiert ist und wie Sie die Muster in Ihrem eigenen Projekt anpassen können.

## Das Grundprinzip

Bei dem Machbarkeitsnachweis geht es nicht um die eleganteste Split-Zahlungsimplementierung. Es geht darum, **zu zeigen, wie man mit dem Verschieben der Commerce-Logik nach App Builder ohne eine Big-Bang-Umschreibung beginnt**.

Die Regel, die durchgängig angewendet wird, lautet:

> **Wenn etwas synchron im Commerce-Anfragezyklus ausgeführt werden muss oder Commerce-interne APIs aufrufen muss, die keine saubere externe Oberfläche haben, bleibt es in PHP. Alles andere wird nach App Builder verschoben.**

## Was lebt in Commerce (PHP) und warum

### &#x200B;1. Kreditantrag speichern: `PlaceOrderPlugin`

Das Filialguthaben wird mit `Magento\CustomerBalance\Api\BalanceManagementInterface::apply()` auf den Warenkorb angewendet. Diese Methode funktioniert nur für einen **aktiven** Warenkorb. Der Warenkorb wird zum Zeitpunkt der Bestellung inaktiv. App Builder erhält das I/O-Ereignis *nach* der Bestellung. Daher ist die Anwendung einer Store-Gutschrift von App Builder nicht möglich.

**Die Lektion:** Alles, was den Warenkorbstatus vor der Bestellplatzierung ändern muss, muss in Commerce ausgeführt werden. Es gibt keine Problemumgehung.

### &#x200B;2. Synchroner Schwellenwert-Guard: `CheckoutPlugin`

Die Prüfung des Bestellschwellenwerts von 100 $ muss den Kunden beim Zahlungsschritt blockieren, bevor er **[!UICONTROL Place Order]** auswählt. Die Antwort muss im Commerce-Anfragezyklus synchron sein. App Builder ist ereignisgesteuert und asynchron, sodass in diesem Moment kein sofortiger Fehler zurückgegeben werden kann.

App Builder *validiert auch* den Schwellenwert (als Audit), aber das Kundenerlebnis hängt davon ab, dass die Commerce-Prüfung zuerst ausgeführt wird.

### &#x200B;3. Benutzerdefinierte REST-Endpunkte: `webapi.xml` und `SplitPaymentManagement`

Die folgenden Endpunkte müssen:

* `SplitInvoiceService` aufrufen (Rechnungen, die den internen Rechnungsdienst von Commerce verwenden)
* `ShipOrder::execute()` aufrufen (interner Versand-Service von Commerce)
* Status und Status der Bestellung mit dem Auftragsstatus-Computer von Commerce aktualisieren

`/V1/split-payment/orders/:id/cash-received` und `/V1/split-payment/orders/:id/cash-decline`

Es gibt keine saubere öffentliche REST-Ebene für dieses Verhalten, sodass Commerce die Endpunkte verfügbar macht. App Builder nennt sie.

### &#x200B;4. Aufspaltung der Beträge nach Angebot und Bestellung: Beobachter und Plugins

Commerce benötigt die aufgeteilten Beträge (`split_store_credit_amount`, `split_cash_amount`, `split_cash_status`) für die Bestellung, sowohl für die REST-Antworten, die App Builder liest, als auch für die Bestellansicht **[!UICONTROL Admin]**. Die Beträge werden mit Erweiterungsattributen angehängt und in einem Beobachter auf `sales_model_service_quote_submit_before` aus dem Angebot in den Auftrag kopiert.

## Was lebt in App Builder und warum

### &#x200B;1. Ereignisgesteuerte Auftragsverarbeitung: `payment-orchestrator`

Nachdem `sales_order_place_before` ausgelöst wird, empfängt App Builder das Ereignis. Er überprüft den Schwellenwert erneut (als Audit), zeichnet einen *ausstehenden* Kommentar zur Bestellung auf und aktualisiert den Bestellstatus. Nichts davon erfordert neues PHP, nur REST zurück in Commerce.

### &#x200B;2. Barakzepte: `payment-accept`

Wenn ein ERP (oder ein Benutzer im Dashboard) den Empfang von Bargeld bestätigt, ruft `payment-accept` `POST /V1/split-payment/orders/:id/cash-received` auf. Rechnung, Versand und Auftragsstatus werden in Commerce abgewickelt. App Builder ist der Trigger.

### &#x200B;3. Kassenrückgang: `payment-decline`

`payment-decline` ruft `POST /V1/split-payment/orders/:id/cash-decline` auf, und Commerce hebt die Bestellung auf. Das gleiche Muster wie Barakzepte.

### &#x200B;4. Benutzer-Dashboard: `demo-dashboard`

Ein eigenständiges HTML-Dashboard, das von einer App Builder-Web-Aktion bereitgestellt wird. Es ruft Bestellungen, die auf Bargeld warten, aus Commerce REST ab und stellt **[!UICONTROL Accept]** / **[!UICONTROL Decline]** Aktionen bereit, die die oben genannten App Builder-Aktionen aufrufen. Commerce **[!UICONTROL Admin]** ist nicht erforderlich.

## Der Schwellenwert: zweimal absichtlich erzwungen

```text
Customer at checkout
        |
        v
[Commerce: CheckoutPlugin]     <- Synchronous, blocks immediately, user sees error
        |
        |  (if somehow bypassed: direct API call, and so on)
        v
[Order placed] -> I/O Event -> [App Builder: payment-orchestrator]
                                        |
                                        v
                              [evaluateThreshold()]  <- Async audit, records failure comment
```

**Commerce steuert den für Benutzende gerichteten Schutz; App Builder steuert die Prüfung nach der Platzierung.** Das ist Absicht.

## Der Store-Abspann: Warum es in PHP bleibt

```text
What you might think would work (it does not):
  Order placed -> I/O Event -> App Builder -> PUT /V1/carts/:id/store-credit
  (Fails: cart is inactive after place order)

What actually works:
  AroundPlaceOrder plugin
  -> BalanceManagementInterface::apply($cartId, $amount)  <- cart is still active
  -> place order
  -> order placed
  -> I/O event: App Builder (store credit is already applied)
```

Die Datei `store-credit.js` im Orchestrator dokumentiert dies. Es ist ein No-op-Stub mit Kommentaren, die erklären, warum es nicht verwendet wird.

## Erweiterungsattribute: der Kleber

Aufspaltungsbeträge bewegen sich durch das System bei Erweiterungsattributen:

```text
Checkout JavaScript (Knockout)
    |  POST /V1/split-payment/set
    v
SplitPaymentSession (PHP session)
    |  AroundPlaceOrder reads the session
    v
CartInterface extension attributes
    |  `sales_model_service_quote_submit_before` observer
    v
OrderInterface extension attributes -> `sales_order` flat columns
    |  I/O event payload includes these fields
    v
App Builder `payment-orchestrator` reads the split amounts
```

## Datenmodell

**`sales_order`flache Spalten, die dieses Modul hinzufügt**

| Spalte | Typ | Zweck |
| --- | --- | --- |
| `split_store_credit_amount` | floaten | Angewandte Gutschrift speichern |
| `split_cash_amount` | floaten | Fälliger Barbetrag |
| `split_cash_status` | varchar | `pending`, `received` oder `declined` |
| `split_sc_invoice_id` | int | Entitäts-ID der Filialgutschrift-Rechnung |
| `split_cash_invoice_id` | int | Entitäts-ID der Kassenrechnung |

**Erweiterungsattribute** (auf `CartInterface`, `OrderInterface` und `OrderPaymentInterface`)

* `split_store_credit_amount` (Gleitkommazahl)
* `split_cash_amount` (Gleitkommazahl)
* `split_cash_status` (Zeichenfolge)

## Payload-Felder des I/O-Ereignisses

`observer.sales_order_place_before` ist in `io_events.xml` konfiguriert, um Folgendes in das Ereignis einzuschließen:

```xml
entity_id, quote_id, increment_id, subtotal,
split_store_credit_amount, split_cash_amount, split_cash_status
```

App Builder verwendet `entity_id` als Auftrags-ID und `split_store_credit_amount` und `split_cash_amount` für die Schwellenwertvalidierung.

## Die fünf Randfälle des Konzeptnachweises umfassen

### 1. `CapCustomerBalanceCollectPlugin`

Der native Gesamt-Collector von Commerce **[!UICONTROL Customer balance]** kann zu viel anwenden (er kann den vollständigen verfügbaren Saldo sehen, nicht den sitzungsdeklarierten Aufspaltungsbetrag). Dieses Plug-in begrenzt den Betrag auf den in der Sitzung deklarierten Wert.

### 2. `FixSplitPaymentGrandTotalPlugin`

Nachdem das Store-Guthaben angewendet wurde, kann das Angebot **[!UICONTROL Grand Total]** auf den reinen Bargeldbetrag fallen. Die Checkout-JavaScript muss die Bestellsumme für die Aufspaltungsvalidierung *vor* dieser Änderung berechnen. Das Plug-in wird nach der Gesamterfassung ausgeführt und korrigiert die Anzeige, während der JavaScript `grand_total` allein nicht vertraut und den Wert aus Zwischensummensegmenten rekonstruiert.

### 3. `FixInvoiceCustomerBalanceAfterTotalsPlugin`

Wenn die Rechnungssummen zurückgezogen werden, kann die Gutschrift des Geschäfts zweimal vorgenommen werden. Dieses Plug-in korrigiert `customer_balance_amount` auf Rechnungen.

### 4. `SplitPaymentZeroTotalPlugin`

Nachdem das Filialguthaben angewendet wurde, kann der Warenkorb **[!UICONTROL Grand Total]** $0 sein (vollständige Filialguthaben-Bestellung). Die Prüfung **[!UICONTROL Zero subtotal checkout]** von Commerce kann in diesem Fall Code blockieren. Dieses Plug-in ermöglicht COD, wenn der Barbetrag der Sitzung größer als 0 ist.

### &#x200B;5. Erinnerung an Zitat vor `BalanceManagementInterface::apply()`

`apply()` vergleicht den Betrag mit dem aktuellen **[!UICONTROL Grand Total]**. Wenn die Summe bereits nur der Cash-Teil ist, kann `apply()` fehlschlagen oder die Obergrenze einschränken. `PlaceOrderPlugin` setzt die Gesamtreparatur vorübergehend aus, während der Saldo angewendet wird, wobei ein Sitzungs-Flag verwendet wird (`beginBalanceApply` / `endBalanceApply`).


{{$include /help/_includes/split-payment-ai-tools-related-links.md}}
