# Karty testowe

Na środowisku testowym płatności kartowe obsługują mocki: wynik uwierzytelnienia 3DS i autoryzacji zależy od numeru karty, a w portfelach — od kwoty transakcji. Karty działają we wszystkich wariantach płatności kartą: w [Paywall](../metody-platnosci/cards.md#paywall), w WhiteLabel bez widgetu i w [Widgecie Kartowym](../whitelabel/widget/cards.md). Na środowisku produkcyjnym nie działają.

{% hint style="info" %}
Imię, nazwisko i CVV mogą być dowolne, a data ważności — dowolna z przyszłości. Każdy scenariusz ma kartę Visa i Mastercard o tym samym działaniu.
{% endhint %}

## Płatności jednorazowe

<table><thead><tr><th width="190">Visa</th><th width="190">Mastercard</th><th width="130">Wynik</th><th width="130">3DS</th><th>Scenariusz</th></tr></thead><tbody><tr><td><code>4444444444444000</code></td><td><code>5555555555552000</code></td><td>✅ Udana</td><td>bez challenge</td><td>Podstawowa udana płatność; 3DS przebiega w tle (frictionless).</td></tr><tr><td><code>4444444444442111</code></td><td><code>5555555555550111</code></td><td>✅ Udana</td><td>challenge</td><td>Udana płatność z przekierowaniem Klienta na ekran 3DS.</td></tr><tr><td><code>4444444444442202</code></td><td><code>5555555555550202</code></td><td>❌ Odrzucona</td><td>challenge</td><td>Odmowa <code>CARD_LIMIT_EXCEEDED</code> (kod 61) po udanym 3DS.</td></tr><tr><td><code>4444444444446666</code></td><td><code>5555555555559666</code></td><td>✅ Udana</td><td>bez challenge</td><td>Udana płatność z opóźnioną odpowiedzią autoryzacji (timeout) — sprawdza obsługę statusu przychodzącego później.</td></tr><tr><td><code>4400000000000008</code></td><td><code>5500000000000012</code></td><td>❌ Odrzucona</td><td>bez challenge</td><td>Odmowa na weryfikacji BIN-ów sankcyjnych.</td></tr><tr><td><code>4444444444444083</code></td><td><code>5555555555552083</code></td><td>❌ Odrzucona*</td><td>bez challenge</td><td>Karta kredytowa: odmowa <code>V01</code>, jeśli Serwis akceptuje wyłącznie karty debetowe.</td></tr></tbody></table>

\* Tylko gdy dla Serwisu włączono akceptowanie wyłącznie kart debetowych; w innym przypadku płatność jest udana.

## Płatności automatyczne i cykliczne

<table><thead><tr><th width="190">Visa</th><th width="190">Mastercard</th><th width="130">Wynik</th><th>Scenariusz</th></tr></thead><tbody><tr><td><code>4444444444447706</code></td><td><code>5555555555555706</code></td><td>✅ Udana</td><td>Zapisanie karty (<code>GatewayID=1503</code>, aktywacja z 3DS challenge, komunikat RPAN), potem udane obciążenia: <code>RecurringAction=AUTO</code> bez udziału Klienta i <code>MANUAL</code> z 3DS.</td></tr><tr><td><code>4444444444447805</code></td><td><code>5555555555555805</code></td><td>✅ Udana</td><td>Płatność cykliczna o stałej kwocie (FIXED): aktywacja z 3DS challenge i udane kolejne obciążenia.</td></tr></tbody></table>

Kartę do scenariusza odrzuconego obciążenia znajdziesz w [scenariuszach testowych](test-scenarios.md#płatności-automatyczne-kartą) (scenariusz 5).

## Portfele — wynik sterowany kwotą

W portfelach nie wpisuje się numeru karty, więc o wyniku decyduje kwota transakcji (w dowolnej walucie).

| Portfel | Kwota | Wynik | Scenariusz |
| --- | --- | --- | --- |
| Google Pay, Apple Pay, Visa Mobile | `11.11` lub `2.25` | ✅ Udana | Płatność portfelem (`GatewayID` 1512, 1513, 1523); dla Apple Pay (1513) z 3DS challenge. |
| Google Pay, Apple Pay, Visa Mobile | każda inna | ❌ Odrzucona | Odmowa `BANK_DECLINED` (kod 12), mimo udanego 3DS. |
| Click to Pay | `9.77` | ✅ Udana | Płatność portfelem Click to Pay z 3DS i propozycją DCC. |
| Visa Mobile | `22.22` | ❌ Odrzucona | Klient odrzuca płatność w aplikacji Visa Mobile — brak obciążenia. |

<!-- Źródło: kartowe przypadki testowe, lista „najpopularniejszych/najważniejszych przypadków” (cards-mock-accept.bm.pl/info), stan 2026-12-01; pominięto przypadki „dla testów endpointów”. -->
