# Karty testowe

Na środowisku testowym płatności kartowe obsługują mocki: wynik uwierzytelnienia 3DS i autoryzacji zależy od numeru karty, a w portfelach — od kwoty transakcji. Karty działają we wszystkich wariantach płatności kartą: w [Paywall](../metody-platnosci/cards.md#paywall), w WhiteLabel bez widgetu i w [Widgecie Kartowym](../whitelabel/widget/cards.md). Na środowisku produkcyjnym nie działają.

{% hint style="info" %}
Imię, nazwisko i CVV mogą być dowolne, a data ważności — dowolna z przyszłości. Każdy scenariusz ma kartę Visa i Mastercard o tym samym działaniu.
{% endhint %}

## Płatności jednorazowe

| Visa | Mastercard | Wynik | 3DS | Scenariusz |
| --- | --- | --- | --- | --- |
| `4444 4444 4444 4000` | `5555 5555 5555 2000` | ✅ Udana | bez challenge | Podstawowa udana płatność; 3DS przebiega w tle (frictionless). |
| `4444 4444 4444 2111` | `5555 5555 5555 0111` | ✅ Udana | challenge | Udana płatność z przekierowaniem Klienta na ekran 3DS. |
| `4444 4444 4444 2202` | `5555 5555 5555 0202` | ❌ Odrzucona | challenge | Odmowa `CARD_LIMIT_EXCEEDED` (kod 61) po udanym 3DS. |
| `4444 4444 4444 6666` | `5555 5555 5555 9666` | ✅ Udana | bez challenge | Udana płatność z opóźnioną odpowiedzią autoryzacji (timeout) — sprawdza obsługę statusu przychodzącego później. |
| `4400 0000 0000 0008` | `5500 0000 0000 0012` | ❌ Odrzucona | bez challenge | Odmowa na weryfikacji BIN-ów sankcyjnych. |
| `4444 4444 4444 4083` | `5555 5555 5555 2083` | ❌ Odrzucona* | bez challenge | Karta kredytowa: odmowa `V01`, jeśli Serwis akceptuje wyłącznie karty debetowe. |

\* Tylko gdy dla Serwisu włączono akceptowanie wyłącznie kart debetowych; w innym przypadku płatność jest udana.

## Płatności automatyczne i cykliczne

| Visa | Mastercard | Wynik | Scenariusz |
| --- | --- | --- | --- |
| `4444 4444 4444 7706` | `5555 5555 5555 5706` | ✅ Udana | Zapisanie karty (`GatewayID=1503`, aktywacja z 3DS challenge, komunikat RPAN), potem udane obciążenia: `RecurringAction=AUTO` bez udziału Klienta i `MANUAL` z 3DS. |
| `4444 4444 4444 7805` | `5555 5555 5555 5805` | ✅ Udana | Płatność cykliczna o stałej kwocie (FIXED): aktywacja z 3DS challenge i udane kolejne obciążenia. |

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
