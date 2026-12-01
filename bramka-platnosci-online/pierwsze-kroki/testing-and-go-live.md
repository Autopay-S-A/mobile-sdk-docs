# Uruchomienie i testy

## Implementacja interfejsów i procesów po stronie Partnera

W minimalnej wersji integracji należy zaimplementować [rozpoczęcie transakcji](../podstawowy-proces-platnosci/start-transaction.md), [powrót z płatności](../podstawowy-proces-platnosci/customer-redirect.md) oraz [odbiór komunikatów ITN](../podstawowy-proces-platnosci/transaction-status-and-itn.md).

{% hint style="info" %}
Zaleca się zapoznanie ze [schematem działania](payment-overview.md). W razie potrzeby warto zapoznać się także z [dodatkowymi parametrami](../dane-transakcji/additional-parameters.md) lub [pozostałymi operacjami API](../pozostale-operacje-api/README.md).
{% endhint %}

## Dane do testów

Do testów możesz użyć wspólnego testowego Serwisu albo Serwisu dedykowanego, przygotowanego w trakcie integracji.

| | Wartość |
| --- | --- |
| ServiceID | `903206` |
| Klucz współdzielony | na prośbę — przekaże go opiekun integracji |
| Adres startu transakcji | `https://pay-accept.bm.pl/payment` |

Dedykowany Serwis może mieć dodatkowe parametry startu transakcji lub ITN, zależne od:

* ustaleń z integracji,
* modelu Serwisu (`MERCHANT` lub `PAYER`) — zwraca go metoda [legalData](../pozostale-operacje-api/legal-consents.md) w polu `serviceModel`,
* dostępnych kanałów płatności — zwraca je metoda [gatewayList](../pozostale-operacje-api/gateway-list.md); znajdziesz je też w panelu administracyjnym,
* dostępnych języków — w panelu administracyjnym.

<!-- TODO: Adres startu z arkusza scenariuszy (pay-accept.bm.pl) różni się od hosta testowego na stronie „Środowiska” (testpay.autopay.eu) — do potwierdzenia, który obowiązuje dla ServiceID 903206. -->

## Testy i migracja na środowisko produkcyjne

{% stepper %}
{% step %}
### Przejdź scenariusze testowe

Wykonaj [scenariusze podstawowe](test-scenarios.md#scenariusze-podstawowe), a jeśli uruchamiasz BLIK OneClick lub płatności automatyczne kartą — także [scenariusze dodatkowe](test-scenarios.md#scenariusze-dodatkowe). Do płatności kartą użyj [kart testowych](test-cards.md).
{% endstep %}

{% step %}
### Zapisz wyniki

Dla każdego scenariusza zapisz `OrderID`, datę i godzinę testu, wysłane wywołanie, otrzymaną odpowiedź i statusy z ITN.
{% endstep %}

{% step %}
### Prześlij wyniki opiekunowi integracji

Na tej podstawie Autopay potwierdzi poprawność integracji i przygotuje migrację na środowisko produkcyjne.
{% endstep %}
{% endstepper %}

[Dane integracyjne](integration-credentials.md) · [Scenariusze testowe](test-scenarios.md) · [Karty testowe](test-cards.md) · [Środowiska](../../zacznij-tutaj/environments.md)
