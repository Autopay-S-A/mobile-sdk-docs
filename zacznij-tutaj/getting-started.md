# O Płatnościach Online Autopay

Płatności Online Autopay pozwalają przyjmować w sklepie internetowym lub aplikacji przelewy, Pay by Link, BLIK, płatności kartą, Google Pay i Apple Pay — w jednej integracji. Wybierz sposób integracji dopasowany do Twojego serwisu.

## Wybierz sposób integracji

<table data-view="cards"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Wtyczka e-commerce</strong></td><td>Gotowa integracja dla PrestaShop, WooCommerce i Magento. Uruchomisz płatności bez programowania — wystarczy zainstalować i skonfigurować wtyczkę.</td><td><a href="../wtyczki-e-commerce/plugins.md">plugins.md</a></td></tr><tr><td><strong>Bramka płatności (Paywall)</strong></td><td>Najprostsza integracja przez API. Klient wybiera metodę płatności na stronie Autopay, a Ty obsługujesz start transakcji, powrót i powiadomienia ITN.</td><td><a href="../bramka-platnosci-online/pierwsze-kroki/payment-overview.md">payment-overview.md</a></td></tr><tr><td><strong>Integracja zaawansowana (WhiteLabel)</strong></td><td>Klient wybiera metodę płatności i akceptuje regulaminy w Twoim serwisie. Opcjonalnie osadzasz Widget Autopay do płatności kartą i Visa Mobile.</td><td><a href="../bramka-platnosci-online/whitelabel/README.md">README.md</a></td></tr><tr><td><strong>SDK mobilne</strong></td><td>Biblioteki dla aplikacji Android i iOS z gotowymi widokami płatności, które dopasujesz do wyglądu aplikacji.</td><td><a href="../sdk-mobilne/mobile-sdk.md">mobile-sdk.md</a></td></tr></tbody></table>

## Który sposób wybrać?

| | Wtyczka | Paywall | WhiteLabel | SDK mobilne |
| --- | --- | --- | --- | --- |
| **Dla kogo** | sklepy na PrestaShop, WooCommerce lub Magento | serwisy z własnym backendem | serwisy, które chcą pełnej kontroli nad ścieżką płatności | aplikacje Android i iOS |
| **Gdzie Klient wybiera metodę płatności** | na stronie Autopay lub w sklepie — zależnie od konfiguracji | na stronie Autopay | w Twoim serwisie | w aplikacji |
| **Programowanie** | nie | backend | backend i frontend | aplikacja i backend |

Pozostałe elementy integracji — [dane transakcji](../bramka-platnosci-online/dane-transakcji/README.md), [powiadomienia](../bramka-platnosci-online/powiadomienia/README.md) i [bezpieczeństwo](../bramka-platnosci-online/bezpieczenstwo/README.md) — są wspólne dla integracji przez API, niezależnie od wybranego modelu.

## Kolejne kroki

{% stepper %}
{% step %}
### Przygotuj dane do integracji

Sprawdź, jakie dane wymieniasz z Autopay: [Dane potrzebne do integracji](../bramka-platnosci-online/pierwsze-kroki/integration-credentials.md).
{% endstep %}

{% step %}
### Połącz się ze środowiskiem testowym

Adresy środowisk testowego i produkcyjnego znajdziesz na stronie [Środowisko testowe i produkcyjne](environments.md).
{% endstep %}

{% step %}
### Przetestuj i uruchom

Przejdź [scenariusze testowe](../bramka-platnosci-online/pierwsze-kroki/test-scenarios.md), a potem [uruchom integrację na produkcji](../bramka-platnosci-online/pierwsze-kroki/testing-and-go-live.md).
{% endstep %}
{% endstepper %}

{% hint style="info" %}
Znaczenie terminów używanych w dokumentacji wyjaśnia [słownik pojęć](../informacje-dodatkowe/glossary.md).
{% endhint %}
