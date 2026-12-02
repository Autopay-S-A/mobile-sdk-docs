# Scenariusze testowe

Przed uruchomieniem produkcyjnym przejdź scenariusze testowe na środowisku testowym. **Scenariusze podstawowe** dotyczą każdej integracji, **dodatkowe** — tylko usług, które uruchamiasz (BLIK OneClick, płatności automatyczne kartą).

Wszystkie scenariusze startują transakcję przez [przedtransakcję](../zaawansowane-scenariusze-platnosci/pretransaction.md) i sprawdzają, czy Twój serwis poprawnie odbiera i potwierdza [komunikaty ITN](../powiadomienia/itn.md). Dane testowe znajdziesz w części [Uruchomienie i testy](testing-and-go-live.md#dane-do-testow), a numery kart — na stronie [Karty testowe](test-cards.md).

{% hint style="info" %}
Dla każdego scenariusza zapisz `OrderID`, datę i godzinę testu oraz otrzymane statusy. Wyniki prześlij opiekunowi integracji przed migracją na środowisko produkcyjne.
{% endhint %}

## Ściąga: wynik sterowany danymi testowymi

Na środowisku testowym wynik płatności zależy od danych, które przekażesz. W BLIK decyduje kod (`AuthorizationCode`), a dla odmów po przyjęciu zlecenia — kwota.

| Kod BLIK (`AuthorizationCode`) | Wynik |
| --- | --- |
| `111111` | Płatność udana; z aliasem — rejestracja aliasu OneClick i komunikat RPAN |
| `111112` | Płatność udana, bez rejestracji aliasu |
| `111115` | Płatność udana i wyrejestrowanie aliasu — komunikat RPDN |
| `111121` | Odmowa synchroniczna `WRONG_TICKET`, brak ITN |
| `111122` | Odmowa synchroniczna `TICKET_EXPIRED`, brak ITN |
| `111123` | Odmowa synchroniczna `TICKET_USED`, brak ITN |

| Kwota (z kodem `111112`) | `paymentStatusDetails` w ITN |
| --- | --- |
| `756.31` | `INSUFFICIENT_FUNDS` |
| `756.32` | `ISSUER_DECLINED` |
| `756.33` | `LONG_TIMEOUT` |
| `756.34` | `USER_TIMEOUT` |
| `756.35` | `AM_TIMEOUT` |
| `756.36` | `SEC_DECLINED` |
| `756.37` | `BAD_PIN` |
| `756.38` | `LIMIT_EXCEEDED` |
| `756.39` | `SYSTEM_ERROR` |
| `756.40` | `GENERAL_ERROR` |

## Scenariusze podstawowe

| # | Scenariusz | Dane | Oczekiwany wynik |
| --- | --- | --- | --- |
| 0.1 | Udana płatność Pay by Link | `GatewayID=106` (mock PBL), na formularzu mocka **Zapłać** | ITN `PENDING`, potem ITN `SUCCESS`; brak RPAN |
| 0.2 | Odrzucona płatność Pay by Link | `GatewayID=106`, na formularzu mocka **Anuluj** | ITN `PENDING`, potem ITN `FAILURE`; brak RPAN |
| 1.14 | Udana płatność BLIK | `GatewayID=509`, `AuthorizationCode=111112` | Odpowiedź `CONFIRMED`, ITN `SUCCESS`; brak RPAN |
| 1.10 | Odrzucona płatność BLIK | `GatewayID=509`, `AuthorizationCode=111121` | Odpowiedź `NOTCONFIRMED`, `reason=WRONG_TICKET`; brak ITN |

<details>

<summary>0.1 i 0.2 — Pay by Link (mock 106): kroki i przykład</summary>

1. Wyślij przedtransakcję z `GatewayID=106`.
2. W odpowiedzi otrzymasz link do kontynuacji transakcji, a System wyśle ITN ze statusem `PENDING` — potwierdź go.
3. Otwórz link do kontynuacji i na formularzu mocka kliknij **Zapłać** (0.1) albo **Anuluj** (0.2).
4. System wyśle ITN ze statusem `SUCCESS` (0.1) albo `FAILURE` (0.2) — potwierdź go.

{% tabs %}
{% tab title="Wywołanie (parametry przedtransakcji)" %}
```
ServiceID=903206
OrderID=7bde489ff55026a4b51e83fcefc1a1ce
Amount=1.00
GatewayID=106
CustomerEmail=test@example.com
Hash=7165b53089ee7c003beb3e27976cf18a99a3616a69571bf004e51cc4f098f795
```
{% endtab %}

{% tab title="Odpowiedź" %}
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<transaction>
    <status>PENDING</status>
    <redirecturl>https://testpay.autopay.eu/payment/continue/AZSSTZU7WZ/1CXRGCZHR</redirecturl>
    <orderID>7bde489ff55026a4b51e83fcefc1a1ce</orderID>
    <remoteID>AZSSTZU7WZ</remoteID>
    <hash>5a0e5bf591ab931e829b3527bd2be549177d03f52fefe8cc68255caed4da257c</hash>
</transaction>

+ ITN 
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<transactionList>
    <serviceID>903206</serviceID>
    <transactions>
        <transaction>
            <orderID>7bde489ff55026a4b51e83fcefc1a1ce</orderID>
            <remoteID>AZSSTZU7WZ</remoteID>
            <amount>1.00</amount>
            <currency>PLN</currency>
            <gatewayID>106</gatewayID>
            <paymentDate>20210129180342</paymentDate>
            <paymentStatus>PENDING</paymentStatus>
        </transaction>
    </transactions>
    <hash>ce147caefcf5161634ad61bd692af6210b8fbb0faaf07c77867b112edca883e1</hash>
</transactionList>

+ ITN
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<transactionList>
    <serviceID>903206</serviceID>
    <transactions>
        <transaction>
            <orderID>7bde489ff55026a4b51e83fcefc1a1ce</orderID>
            <remoteID>AZSSTZU7WZ</remoteID>
            <amount>1.00</amount>
            <currency>PLN</currency>
            <gatewayID>106</gatewayID>
            <paymentDate>20210129180349</paymentDate>
            <paymentStatus>SUCCESS</paymentStatus>
            <paymentStatusDetails>AUTHORIZED</paymentStatusDetails>
            <customerData>
                <fName>Jan</fName>
                <lName>Kowalski</lName>
                <streetName>Jasna</streetName>
                <streetHouseNo>6</streetHouseNo>
                <streetStaircaseNo>A</streetStaircaseNo>
                <streetPremiseNo>3</streetPremiseNo>
                <postalCode>10-234</postalCode>
                <city>Warszawa</city>
                <nrb>96109010301793218160815294</nrb>
            </customerData>
        </transaction>
    </transactions>
    <hash>a4717e6f4a892e8352133d32862ef1bb3877ab101e77865937277f7f4f4c3782</hash>
</transactionList>
```
{% endtab %}
{% endtabs %}

</details>

<details>

<summary>1.14 i 1.10 — BLIK: kroki i przykład</summary>

1. Wyślij przedtransakcję z `GatewayID=509` i kodem w `AuthorizationCode`: `111112` (1.14) albo `111121` (1.10).
2. **1.14:** w odpowiedzi otrzymasz `confirmation=CONFIRMED`, a następnie ITN ze statusem `SUCCESS` (bez RPAN) — potwierdź go.
3. **1.10:** w odpowiedzi otrzymasz `confirmation=NOTCONFIRMED` i `reason=WRONG_TICKET`; ITN nie zostanie wysłany.

{% tabs %}
{% tab title="Wywołanie (parametry przedtransakcji)" %}
```
ServiceID=903206
OrderID=ced3badee82cee67ff279f2cac45f1cd
Amount=1.00
GatewayID=509
CustomerEmail=test@example.com
AuthorizationCode=111112
Hash=7b0b276c54cb14db50010b423151615d5c48edd38b44e8d1ac5fe2c7edebf8df
```
{% endtab %}

{% tab title="Odpowiedź" %}
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<transaction>
    <orderID>ced3badee82cee67ff279f2cac45f1cd</orderID>
    <remoteID>AI2LIC3U9P</remoteID>
    <confirmation>CONFIRMED</confirmation>
    <paymentStatus>PENDING</paymentStatus>
    <hash>82a32a97639526828404c805a958d3d8d3e5f90daab35fd59e1d2a69af8dad7c</hash>
</transaction>
```
{% endtab %}
{% endtabs %}

</details>

## Scenariusze dodatkowe

### BLIK OneClick

Scenariusze wymagają przekazania aliasu UID w przedtransakcji (`BlikUIDKey`, `BlikUIDLabel`). Komunikaty RPAN i RPDN są wysyłane, jeśli tak uzgodniono w trakcie integracji.

| # | Scenariusz | Dane | Oczekiwany wynik |
| --- | --- | --- | --- |
| 1.1 | Płatność z rejestracją aliasu | alias + `AuthorizationCode=111111` | `CONFIRMED`, ITN `SUCCESS` i RPAN z `ClientHash` |
| 1.3 | Płatność bez rejestracji aliasu | alias + `AuthorizationCode=111112` | `CONFIRMED`, ITN `SUCCESS`; brak RPAN |
| 1.8 | Pełny cykl aliasu: rejestracja, użycie, wyrejestrowanie | alias + `111111`, potem bez kodu, potem `111115` | 3 × ITN `SUCCESS`, 1 × RPAN, na końcu RPDN |
| 1.10 | Odmowa: błędny kod | alias + `AuthorizationCode=111121` | `NOTCONFIRMED`, `reason=WRONG_TICKET`; brak ITN |
| 1.11 | Odmowa: kod wygasł | alias + `AuthorizationCode=111122` | `NOTCONFIRMED`, `reason=TICKET_EXPIRED`; brak ITN |
| 1.12 | Odmowa: kod użyty | alias + `AuthorizationCode=111123` | `NOTCONFIRMED`, `reason=TICKET_USED`; brak ITN |
| 3.1–3.10 | Odmowa po przyjęciu zlecenia | alias + `111112` + kwota `756.31`–`756.40` | `CONFIRMED`, ITN `FAILURE` z `paymentStatusDetails` wg [ściągi](#sciaga-wynik-sterowany-danymi-testowymi) |

<details>

<summary>1.8 — pełny cykl aliasu OneClick: kroki</summary>

**A. Rejestracja aliasu**

1. Wyślij przedtransakcję z `GatewayID=509`, `BlikUIDKey=3`, `BlikUIDLabel=Label1` i `AuthorizationCode=111111`.
2. W odpowiedzi otrzymasz `CONFIRMED`; System wyśle ITN `SUCCESS` i RPAN z `ClientHash` — potwierdź oba.

**B. Płatność zarejestrowanym aliasem**

1. Wyślij przedtransakcję z `GatewayID=509`, `BlikUIDKey=3`, `BlikUIDLabel=Label1` — **bez** `AuthorizationCode`.
2. W odpowiedzi otrzymasz `CONFIRMED`; System wyśle ITN `SUCCESS` — potwierdź go.

**C. Wyrejestrowanie aliasu**

1. Wyślij przedtransakcję z `GatewayID=509`, `BlikUIDKey=3`, `BlikUIDLabel=Label1` i `AuthorizationCode=111115`.
2. W odpowiedzi otrzymasz `CONFIRMED`; System wyśle ITN `SUCCESS` i RPDN z `ClientHash` — potwierdź oba.

</details>

<details>

<summary>1.1 — rejestracja aliasu: przykład</summary>

{% tabs %}
{% tab title="Wywołanie (parametry przedtransakcji)" %}
```
ServiceID=903206
OrderID=1f7dc18dc291f5c15a66129a6a4a09db
Amount=1.00
GatewayID=509
CustomerEmail=test@example.com
AuthorizationCode=111111
BlikUIDKey=20210118112
BlikUIDLabel=Label1
Hash=03d8652b0561b0c22a75be162f0cfcfcbe91fa58dd7f7ccc7b3be42534197284
```
{% endtab %}

{% tab title="Odpowiedź" %}
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<transaction>
    <orderID>1f7dc18dc291f5c15a66129a6a4a09db</orderID>
    <remoteID>AI73QBXL81</remoteID>
    <confirmation>CONFIRMED</confirmation>
    <paymentStatus>PENDING</paymentStatus>
    <hash>c367d29a75f381737ca2435d155edfa8f346379471fdfb7309bcd9f077e9abeb</hash>
</transaction>

+ITN (ew. RPAN) - pomijamy logi
```
{% endtab %}
{% endtabs %}

</details>

### Płatności automatyczne kartą

Scenariusze używają kanału `GatewayID=1503`. Rejestracja karty zwraca `ClientHash` w komunikacie RPAN — użyj go w kolejnych obciążeniach.

| # | Scenariusz | Dane | Oczekiwany wynik |
| --- | --- | --- | --- |
| 1 | Rejestracja karty | `GatewayID=1503`, karta `4444444444447706` (Mastercard `5555555555555706`), 3DS challenge | ITN `SUCCESS` i RPAN |
| 2 | Rejestracja karty z niepowodzeniem | `GatewayID=1503`, karta `4444444444444000` (Mastercard `5555555555552000`) | ITN `FAILURE` |
| 3 | Obciążenie automatyczne | `RecurringAction=AUTO`, `ClientHash` z rejestracji | Odpowiedź `PENDING`, ITN `SUCCESS` |
| 4 | Obciążenie z udziałem Klienta (OneClick) | `RecurringAction=MANUAL`, `ClientHash` z rejestracji | Odpowiedź `PENDING` z linkiem do 3DS; po weryfikacji ITN `SUCCESS` |
| 5 | Obciążenie odrzucone | rejestracja kartą `4444444444447714`, potem obciążenie | Odpowiedź `PENDING`, ITN `FAILURE` z `CARD_LIMIT_EXCEEDED` (61) |

<!-- Scenariusz 2: tymczasowo karta do płatności jednorazowych (FRICTIONLESS_SUCCESS), która nie obsługuje 1503 INIT — rejestracja kończy się niepowodzeniem. Docelowo dedykowana karta z mocków kartowych. -->

<details>

<summary>1–5 — płatności automatyczne: kroki</summary>

**1. Rejestracja karty**

1. Wyślij przedtransakcję z `GatewayID=1503`; w odpowiedzi otrzymasz link do kontynuacji płatności.
2. Na stronie płatności podaj kartę `4444444444447706` (lub Mastercard `5555555555555706`), zatwierdź płatność i przejdź weryfikację 3DS.
3. Odbierz i potwierdź ITN (`paymentStatus=SUCCESS`) oraz RPAN z `ClientHash`.

**2. Rejestracja z niepowodzeniem** — jak wyżej, ale z kartą `4444444444444000` (lub Mastercard `5555555555552000`), która obsługuje wyłącznie płatności jednorazowe; odbierz ITN z `paymentStatus=FAILURE`.

**3. Obciążenie automatyczne**

1. Wyślij przedtransakcję z `RecurringAction=AUTO` i `ClientHash` z rejestracji.
2. W odpowiedzi otrzymasz `paymentStatus=PENDING`, a następnie ITN `SUCCESS`.

**4. Obciążenie z udziałem Klienta (OneClick)**

1. Wyślij przedtransakcję z `RecurringAction=MANUAL` i `ClientHash` z rejestracji.
2. W odpowiedzi otrzymasz `paymentStatus=PENDING` i link do weryfikacji 3DS — przekieruj na niego Klienta.
3. Po weryfikacji 3DS odbierz ITN `SUCCESS`.

**5. Obciążenie odrzucone**

1. Zarejestruj kartę `4444444444447714` (lub Mastercard `5555555555555714`) jak w scenariuszu 1.
2. Po otrzymaniu ITN i RPAN wyślij obciążenie z otrzymanym `ClientHash`.
3. W odpowiedzi otrzymasz `paymentStatus=PENDING`, a następnie ITN `FAILURE` z `paymentStatusDetails=CARD_LIMIT_EXCEEDED`.

</details>

<details>

<summary>3 — obciążenie automatyczne: przykład</summary>

{% tabs %}
{% tab title="Wywołanie (parametry przedtransakcji)" %}
```
ServiceID=102183
OrderID=TEST120718012021
Amount=1.00
GatewayID=1503
CustomerEmail=test@example.com
RecurringAcceptanceState=NOT_APPLICABLE
RecurringAction=AUTO
ClientHash=84d2cc014bc31a56b90d2b7a824a77f3a791459b
Hash=f6825861c8315fdf52ceb92351ae020fca282fc3e9f01010073adbbad59bc67c
```
{% endtab %}

{% tab title="Odpowiedź" %}
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<transaction>
    <orderID>TEST123218012021</orderID>
    <remoteID>AIWRZDQQ9R</remoteID>
    <confirmation>CONFIRMED</confirmation>
    <paymentStatus>PENDING</paymentStatus>
    <hash>ea6f8a207d2dfd7f4b22a937b2a880b3fd254ec68ef1de5c68b9c35091d6ab46</hash>
</transaction>

+ITN

?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<transactionList>
    <serviceID>102183</serviceID>
    <transactions>
        <transaction>
            <orderID>TEST123218012021</orderID>
            <remoteID>AIWRZDQQ9R</remoteID>
            <amount>1.00</amount>
            <currency>PLN</currency>
            <gatewayID>1503</gatewayID>
            <paymentDate>20210118123545</paymentDate>
            <paymentStatus>SUCCESS</paymentStatus>
            <paymentStatusDetails>AUTHORIZED</paymentStatusDetails>
            <startAmount>1.00</startAmount>
            <cardData>
                <index>411191</index>
                <validityYear>2021</validityYear>
                <validityMonth>11</validityMonth>
                <issuer>VISA</issuer>
                <bin>444444</bin>
                <mask>4000</mask>
            </cardData>
        </transaction>
    </transactions>
    <hash>e75ed843f43177022bbc5853e699cd425a30098574562e30637c65493c2c4d4f</hash>
</transactionList>
```
{% endtab %}
{% endtabs %}

</details>
