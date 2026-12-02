# Android

## 1. Przygotowanie projektu - wymagana konfiguracja

{% hint style="warning" %}
**SDK** wspiera system Android w wersji **>= 8.0 (API 26)**. Dodatkowe wymagania:
- Android Gradle Plugin 8.12.0
- Gradle 9.0
{% endhint %}

Biblioteka została napisana w technologii Jetpack Compose (Compose BOM - 2025.08.00) z wykorzystaniem Javy 11.

### build.gradle (aplikacja)

SDK jest dystrybuowane przez Maven Central. Upewnij się, że repozytorium Maven Central jest dodane do konfiguracji Gradle w Twoim projekcie:

```Groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

Następnie, w pliku `build.gradle` modułu, w którym planujesz użycie SDK, dodaj odpowiednią zależność:

`implementation("eu.autopay.pay:sdk:X.Y.Z")`, gdzie `X.Y.Z` to aktualny numer wersji **SDK** (4.1.1).

### OCR / Google Pay

Jeśli chcesz korzystać z wersji z obsługą Google OCR i/lub z Google Pay, użyj:

`implementation("eu.autopay.pay:sdk-ocr:X.Y.Z")`, gdzie `X.Y.Z` to aktualny numer wersji **SDK** (4.1.1).

Wersja z Google Pay używa biblioteki `com.google.pay.button:compose-pay-button` do renderowania przycisku płatności.

### Jeśli język domyślny aplikacji jest inny niż język domyślny SDK

**SDK** wspiera języki EN, PL, DE, gdzie EN jest wersją domyślną. Jeśli twoja aplikacja korzysta z PL lub DE, **SDK** automatycznie będzie wyświetlać treści w tych językach.

Aby zapewnić poprawne wyświetlanie regulaminów, powinno się ustawić ich domyślny język wyświetlania w metodzie inicjalizacyjnej `Autopay.init()` poprzez parametr `regulationsFallbackLanguageCode`, gdzie jego domyślna wartość to **PL**

{% hint style="warning" %}
Pamiętaj o upewnieniu się, że backend Autopay wspiera zwracanie regulaminów w języku jaki ustawisz jako domyślny, w przeciwnym wypadku nie uda się rozpocząć płatności.
{% endhint %}

## 2. Tutorial - przykładowa implementacja

Poniższy tutorial opisuje sposób integracji biblioteki w wariancie z wykorzystaniem tokenu transakcyjnego uzyskanego z backendu aplikacji (Wariant 2). Zalecany jest wariant mieszany – z użyciem `WebView` i tworzeniem transakcji po stronie backendu. Aplikacja otrzymuje jedynie link do kontynuacji, który następnie jest ładowany w komponencie [APWebView za pomocą metody loadUrl](#apwebview).

Wykonaj poniższe czynności, aby zintegrować Twoją aplikację na Androida z **Autopay SDK**:

<figure><img src="../../.gitbook/assets/diagram_numbers_variant_II.png" alt=""><figcaption></figcaption></figure>

{% stepper %}
{% step %}
Aplikacja odpytuje swój backend o token transakcyjny (akcja dzieje się bez udziału SDK).
{% endstep %}

{% step %}
Backend aplikacji odpytuje backend Autopay o token transakcyjny (zob. [Skąd wziąć token?](../token.md)).
{% endstep %}

{% step %}
Backend aplikacji otrzymuje token transakcyjny ważny 1h.
{% endstep %}

{% step %}
Backend aplikacji przekazuje token transakcyjny do aplikacji mobilnej.
{% endstep %}

{% step %}
Aplikacja wykorzystuje token do dokonania transakcji.
{% endstep %}

{% step %}
Status transakcji zostaje przesłany do backendu partnera jako ITN (zob. [Powiadomienia ITN](../../bramka-platnosci-online/powiadomienia/itn.md)).
{% endstep %}
{% endstepper %}

### Klasa AutopayConfig

```kotlin
Autopay.init(
    AutopayConfig.Builder(
            token = "",
            serviceId = "serviceID",
            acceptorId = "acceptorID",
            environmentType = APEnvironmentType.PROD,
        )
        .enableLogging(false)
        .googlePayMerchantId(null)
        .contextPath("/payment")
        .currencies(listOf("PLN"))
        .regulationsFallbackLanguageCode("PL")
        .merchantCountryCode("PL")
        .useWebBlik(false)
        .build()
)
```

Do pobrania listy kanałów płatności oraz startu transakcji wymagane jest utworzenie obiektu `AutopayConfig` za pomocą `AutopayConfig.Builder` zainicjalizowanego specjalnym **tokenem transakcyjnym** do bezpośredniej komunikacji **SDK** z **Systemem Płatności Online BM**, **numerem serwisu** i **numerem akceptanta** przydzielonymi przez **System Płatności Online BM** oraz **adresem środowiska Systemu Płatności Online BM**. Używając obiekt `AutopayConfig` należy zainicjować SDK za pomocą metody `Autopay.init()` - najlepiej wywołać ją w klasie pochodnej `Application`.

Wymagane pola:
- `token`
- `serviceId`
- `acceptorId`
- `environmentType` - `APEnvironmentType.DEV` lib `APEnvironmentType.PROD`, w zależności od środowiska (sandbox lub produkcyjne)

Opcjonalne pola:
- `regulationsFallbackLanguageCode` - kod języka regulaminów, w przypadku gdy w domyślnym języku urządzenia nie są dostępne. Kod w formacie ISO-3166-1 alfa-2 (domyślnie `PL`)
- `contextPath` - ścieżka endpointu inicjującego transakcję, domyślnie `/payment`
- `enableLogging` - włącza logowanie danych w **SDK**, domyślnie `false`, **niezalecane** ustawienie na `true` w wersjach produkcyjnych. Wartości numeru karty płatniczej, kodu CVV oraz tokenu karty płatniczej są anonimizowane.
- `googlePayMerchantId` - [identyfikator merchanta Google Pay](../../bramka-platnosci-online/metody-platnosci/google-pay.md)
- `merchantCountryCode` - kod kraju w formacie ISO-3166-1 alfa-2 (domyślnie `PL`)
- `currencies` - lista obsługiwanych walut (domyślnie tylko `PLN`); zaleca się podanie jednej waluty. **Płatność zostanie wykonana w pierwszej walucie podanej do listy currencies!**
- `useWebBlik` - wyłącza możliwość wprowadzania kodu BLIK na ekranie natywnym. W takim przypadku proces wpisywania kodu BLIK jest realizowany w WebView.

Inicjalizację można przeprowadzić również w dowolnym innym momencie cyklu życia aplikacji, **ale zawsze przed użyciem komponentów SDK lub metod klasy** `Autopay`. 

{% hint style="warning" %}
Token transakcyjny ma ograniczony czas ważności, tym samym przed każdym użyciem metody z klasy `Autopay` zalecane jest pobranie z backendu aplikacji nowego tokenu transakcyjnego i wywołanie metody `updateToken(token: String)` w klasie `Autopay`, w celu ustawienia nowego tokenu.
{% endhint %}

### Informacje ogólne

Poniżej przedstawiono podstawowe użycie **SDK Autopay** z wykorzystaniem udostępnionych widoków. Przykładową implementację można znaleźć w aplikacji demonstracyjnej w "Plikach do pobrania".

⚠️ **Widoki SDK są zależne od danych z REST API**, dlatego ich wysokość może przekraczać wysokość ekranu urządzenia. **Zaleca się opakowanie ich w widok scrollowalny**, aby nie obciąć żadnej części widoków SDK.

Widoki:
- nie zawierają tła - należy je nadać nadrzędnemu widokowi,
- nie posiadają marginesów ani paddingów - należy dodać je samodzielnie.

### Lista kanałów płatności

Za wyświetlanie rozbudowanego widoku listy kanałów płatności odpowiadają klasy `APGatewayListCompose` oraz `APGatewayListView` w zależności, czy korzystasz w swojej aplikacji z `Jetpack Compose` czy tradycyjnie z widoków opartych o `xml`. 
Widoki te obsługują automatyczne pobieranie (z backendu Autopay) i wyświetlanie dostępnych kanałów płatności. Po rozwinięciu grupy kanałów, SDK wykonuje zapytanie o kwotę opłaty konsumenckiej oraz odpowiednie regulaminy. Wysokość opłaty konsumenckiej jest zależna od modelu biznesowego jaki został ustalony dla merchanta. Każda rozwinięta grupa kanałów płatności pozwala na rozpoczęcie transakcji. 

{% tabs %}
{% tab title="APGatewayListCompose" %}
```kotlin
APGatewayListCompose(
    amount = BigDecimal("29.00"),
    paymentSummary = "Testowa płatność",
    customerEmail: String? = null,
    customerPhone: String? = null,
    orderId: String? = null,
    showSingleItemGroup = false,
    excludedGateways: APExcluding? = null,
    customParams: Map<String, String>? = null,	
    onPreTransactionDone = { preTransaction: APPreTransaction -> },
    onPaymentStateChange = { sdkState: APSdkState -> },
    onPreTransactionError = { throwable: Throwable -> },
    finishBeforePreTransaction: ((APTransactionData) -> Unit)? = null,
    customerFirstName: String? = null,
    customerLastName: String? = null,
)
```
{% endtab %}

{% tab title="APGatewayListView" %}
```Java
APGatewayListView gatewayView = new APGatewayListView(requireContext());
gatewayView.setAmount(new BigDecimal("29.00"));
gatewayView.setPaymentSummary("Testowa płatność");
gatewayView.setCustomerEmail(null); // optional
gatewayView.setCustomerPhone(null); // optional
gatewayView.setOrderId(null);  // optional
gatewayView.setOnPreTransactionDone(apPreTransaction -> Unit.INSTANCE);
gatewayView.setOnPaymentStateChange(apSdkState -> Unit.INSTANCE);
gatewayView.setOnPreTransactionError(throwable -> Unit.INSTANCE);
gatewayView.setFinishBeforePreTransaction(null); // optional
gatewayView.setCustomerFirstName(null); // optional
gatewayView.setCustomerLastName(null); // optional
// add gatewayView to your view group
```
{% endtab %}

{% tab title="APGatewayListView XML" %}
```xml
<eu.autopay.pay.sdk.ui.list.APGatewayListView
   android:id="@+id/gatewayList"
   android:layout_width="match_parent"
   android:layout_height="wrap_content" />
```
{% endtab %}
{% endtabs %}

<figure><img src="../../.gitbook/assets/sdk/android/00_gateway_list.jpg" alt="Lista form płatności" width="300"><figcaption></figcaption></figure>

Konfigurowalne parametry:
- `amount` - wymagany; kwota transakcji bez opłaty konsumenckiej
- `paymentSummary` - tekst w podsumowaniu płatności; jeśli null lub pusty, widok podsumowania (nad grupami płatności) nie będzie widoczny
- `excludedGateways` - opcjonalna lista wykluczonych grup i/lub kanałów płatności (domyślnie null - SDK wyświetla wszystkie grupy i kanały płatności)
- `customerEmail` - dodatkowy parametr z emailem użytkownika, dołączany do dokonywanej transakcji. Zaleca się podanie jeśli posiadamy jego wartość
- `customerPhone` - dodatkowy parametr z numerem telefonu użytkownika, dołączany do dokonywanej transakcji. Zaleca się podanie jeśli posiadamy jego wartość
- `customerFirstName` - opcjonalne imię klienta, wpisane w pole imienia w formularzu karty, tylko gdy pole w formularzu jest puste. SDK usuwa cyfry i ogranicza długość do 40 znaków.
- `customerLastName` - opcjonalne nazwisko klienta, wpisane w pole nazwiska w formularzu karty, tylko gdy pole w formularzu jest puste. SDK usuwa cyfry i ogranicza długość do 40 znaków.
- `orderId` - opcjonalny identyfikator transakcji, musi mieć do 32 znaków z zakresu "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz_-", jeśli nie spełni tego kryterium, będzie wygenerowany automatycznie
- `showSingleItemGroup` - określa, czy kliknięcie w grupę zawierającą jeden kanał ma ją rozwijać, czy przenosić użytkownika bezpośrednio na ekran płatności; domyślnie false
- `customParams` - opcjonalne dodatkowe parametry, które będą dodawane do requestów płatności
- `onPreTransactionDone` - callback po udanej inicjalizacji transakcji (może zwrócić `redirectUrl`, którego otworzenie jest **wymagane** w `APWebView`)
- `onPreTransactionError` - callback w przypadku błędu przy inicjalizacji transakcji oraz w przypadku wygaśnięcia tokenu
- `onPaymentStateChange` - callback reagujący na zmianę stanu widoku (ładowanie, wyświetlenie listy, rozwinięcie grupy, rozpoczęcie transakcji)
- `finishBeforePreTransaction` - callback opcjonalny, jeśli nie jest nullem, wtedy `onPreTransactionDone` jest ignorowane, zwraca zestaw danych potrzebnych do samodzielnego rozpoczęcia transakcji z wykorzystaniem swojego backendu (Wariant I)

### Podsumowanie płatności

<figure><img src="../../.gitbook/assets/sdk/android/00_payment_summary_collapsed.jpg" alt="Podsumowanie płatności zwinięte" width="432"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/sdk/android/00_payment_summary_expanded.jpg" alt="Podsumowanie płatności rozwinięte" width="432"><figcaption></figcaption></figure>

Jeśli `paymentSummary` zawiera wartość, widok "Podsumowanie płatności" zostanie wyświetlony i będzie zawierał przekazaną treść; w przeciwnym wypadku zostanie ukryty. Po przejściu do konkretnego kanału płatności, jeśli pobrane regulaminy dla kanału płatności posiadają parametr `serviceModel` o wartości `PAYER`, pobierana i dodawana jest opłata konsumencka, aktualizująca sumę.

### Regulaminy

<figure><img src="../../.gitbook/assets/sdk/android/00_regulations_content.jpg" alt="Regulaminy" width="432"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/sdk/android/00_regulations_links.jpg" alt="Regulaminy - linki" width="432"><figcaption></figcaption></figure>

- SDK automatycznie pobiera i prezentuje użytkownikowi zestaw dokumentów regulaminowych odpowiednich dla wybranego kanału płatności.
- Wymagane regulaminy mogą posiadać checkboxy - brak zgody blokuje transakcję
- Długie zgody można rozwinąć przyciskiem „Zobacz więcej”
- Możliwość wyświetlenia pełnych treści regulaminów (przycisk „Zapoznaj się z treścią”)
- W celu ukrycia sekcji regulaminów przekazujemy odpowiednie wartości w `Autopay.setRegulationsHidden`. Umożliwia to merchantowi wyświetlenie regulaminów w innym miejscu aplikacji. 

### Grupy kanałów płatności

<figure><img src="../../.gitbook/assets/sdk/android/00_gateway_group.jpg" alt="Grupy kanałów płatności" width="500"><figcaption></figcaption></figure>

Wyświetlane są na podstawie danych z REST API, ale można je ograniczyć parametrem `excludedGateways`. Wyświetlane są tylko kanały, które udostępniają płatność w walucie podanej jako pierwszej do listy `currencies`. Jeśli kanał jest tymczasowo niedostępny, będzie on wyświetlony jako nieaktywny. Jeśli wszystkie kanały w grupie są tymczasowo niedostępne, cała grupa będzie nieaktywna. Grupy nieposiadające kanałów lub posiadające tylko kanały **stale** wyłączone, nie będą wyświetlane w widoku. Kanał może posiadać minimalną i maksymalną obsługiwaną kwotę dla danej waluty. Kanały, które nie obsługują podanej kwoty płatności, nie są wyświetlane. Tekst w rozwiniętej grupie, nad kanałami, jest definiowany w API.

{% hint style="warning" %}
API narzuca kolejność wyświetlania zarówno grup, jak i kanałów płatności.
{% endhint %}

Każdy kanał płatności zawiera przycisk „Zmień formę płatności”, prowadzący z powrotem do listy wszystkich grup. Widoki kanałów zawierają także regulaminy i przycisk rozpoczęcia transakcji (aktywny tylko po spełnieniu wszystkich warunków).

#### Płatności Blika

<figure><img src="../../.gitbook/assets/sdk/android/00_gateway_blik.jpg" alt="Formularz płatności BLIK" width="300"><figcaption></figcaption></figure>

- Wymagane jest wpisanie 6-cyfrowego kodu
- Przycisk aktywuje się po wpisaniu ostatniej cyfry
- Parametr `useWebBlik` w `AutopayConfig` przenosi pole na wprowadzenie kodu BLIK z natywnego widoku do strony wyświetlonej w WebView.

#### Karta płatnicza / Płatność automatyczna

<figure><img src="../../.gitbook/assets/sdk/android/00_gateway_card.jpg" alt="Formularz płatności kartą płatniczą" width="300"><figcaption></figcaption></figure>

- Nazwa zależy od konfiguracji: czy na liście kanałów płatności dostaniemy kanał z `gatewayType` = `Card`, czy też sam kanał z `AutoPaymentCard`. Nazwa kanału z `AutoPaymentCard` jest używana, jeśli z backendu Autopay dostaniemy **tylko** formę płatności z typem `AutoPaymentCard`.
- Możliwa aktywacja płatności automatycznej przy pomocy przełącznika. Switch **pojawia się** w sytuacji, gdy backend Autopay zwraca nam obie formy płatności - `Card` i `AutoPaymentCard`. Ukrycie można wymusić, wyłączając wyświetlanie kanału `AutoPaymentCard` w `excludedGateways`.
- Wszystkie pola formularza są wymagane.
- Pola imienia i nazwiska można wstępnie wypełnić parametrami `customerFirstName` i `customerLastName`.
- Wariant z OCR-em umożliwia skanowanie karty (kamera/NFC).
- Poprawne wypełnienie aktywuje przycisk płatności.
- Formatka kartowa spełnia wymagania PCI DSS i gwarantuje, że żadne wrażliwe dane kartowe nie trafiają do backendu ani aplikacji Merchanta.

Po poprawnym wypełnieniu formularza przycisk rozpoczynania płatności zmieni stan na aktywny.

📌 **Dodatkowe opcjonalne zabezpieczenie ekranów z płatnością**

W trakcie płatności użytkownik może wpisywać dane karty płatniczej. Aby ekran z wpisanymi danymi nie wyświetlał tych danych w systemowej sekcji „Ostatnio używane aplikacje” oraz zabezpieczyć aplikację implementującą przed możliwością zrobienia zrzutu tych ekranów, można zabezpieczyć ją za pomocą systemowej flagi [WindowManager.LayoutParams#FLAG_SECURE](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE). Flaga ta wyłącza możliwość robienia zrzutów ekranu, dlatego należy użyć jej tylko na wymaganych ekranach z płatnością, aby nie blokować zrzutów w innych częściach aplikacji.

#### Google Pay

<figure><img src="../../.gitbook/assets/sdk/android/00_gateway_google_pay.jpg" alt="Formularz płatności Google Pay" width="300"><figcaption></figcaption></figure>

- Google Pay dostępny tylko w wariancie SDK z OCR - `implementation("eu.autopay.pay:sdk-ocr:X.Y.Z")`
- SDK samodzielnie wykrywa dostępność usługi - w przypadku jej braku na telefonie użytkownika kanał jest ukrywany
- Przycisk płatności to oficjalny przycisk Google Pay - `PayButton` z `com.google.pay.button:compose-pay-button`
- Przycisk otwiera interfejs płatności Google Pay
- Z `primaryButtonStyle` przycisk bierze tylko `radius` i `minHeight`; kolorystyka jest dobierana automatycznie do trybu jasnego / ciemnego.
- Przy błędnej konfiguracji Google Pay oficjalny `PayButton` może się nie zainicjalizować - nie wyświetli się w GUI - w celu diagnozy należy sprawdzić log aplikacji.

{% hint style="warning" %}
Zaleca się ustawianie wartości `merchantId` (otrzymanej podczas rejestracji aplikacji w konsoli Google Pay) poprzez metodę  `googlePayMerchantId()` w klasie `APConfig.Builder`. Wynika to z planowanego wprowadzenia przez Google tej wartości jako obowiązkowej.
{% endhint %}

{% hint style="warning" %}
Przed wdrożeniem kanału płatności **Google Pay** na środowisko produkcyjne niezbędne jest zweryfikowanie zgodnie z [listą kontrolną](https://developers.google.com/pay/api/android/guides/test-and-deploy/integration-checklist) umieszczoną na stronie **Google**, czy wszystkie wymagane kroki z integracji zostały wykonane.
{% endhint %}

{% hint style="warning" %}
Wdrożenie na produkcję wymaga odpowiedniego podpisania aplikacji oraz jej włączenia na [profilu programisty](https://developers.google.com/pay/api/android/guides/test-and-deploy/deploy-your-application) w **Google Pay**.
{% endhint %}

#### Generyczny widok kanału płatności

<figure><img src="../../.gitbook/assets/sdk/android/00_gateway_generic.jpg" alt="Generyczny widok kanału płatności" width="300"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/sdk/android/00_gateway_generic2.jpg" alt="Generyczny widok kanału płatności - pop-up" width="500"><figcaption></figcaption></figure>

- Używany do obsługi pozostałych kanałów płatności
- Może zawierać przycisk "Zobacz szczegóły", którego kliknięcie otwiera pop-up ze szczegółowym opisem dostarczonym przez API
- Wszelkie wymagane pola będą zebrane w WebView
- Po załadowaniu dane umożliwiają rozpoczęcie transakcji

### APWebView

SDK zawiera własną implementację `WebView` w postaci klasy `APWebView`

{% tabs %}
{% tab title="APWebView" %}
```kotlin
public fun loadUrl(
   url: String,
   transactionCallback: (APResult?) -> Unit,
   eventCallback: (APEvent?) -> Unit,
   errorCallback: (APError?) -> Unit,
)
```
{% endtab %}

{% tab title="APWebView" %}
```kotlin
AndroidView(
   factory = { context ->
      val view = APWebView(context)
      view.canGoBack()
      view.loadUrl(
         url = "https://redirectUrl.com",
         transactionCallback = { apResult: APResult? ->
            ...
         },
         eventCallback = { apEvent: APEvent? ->
            ...
         },
         errorCallback = { apError: APError? ->
            ...
         },
      )
      view
   },
   modifier = Modifier.fillMaxSize(),
)
```
{% endtab %}

{% tab title="APWebView" %}
```xml
<eu.autopay.pay.sdk.ui.webview.APWebView
            android:id="@+id/webView"
            android:layout_width="match_parent"
            android:layout_height="match_parent" />
```
{% endtab %}

{% tab title="APWebView" %}
```Java
((APWebView) view.findViewById(R.id.webView))
   .loadUrl(
      "https://redirectUrl.com",
      result -> {
         ...
          return Unit.INSTANCE;
      },
      event -> {
         ...
          return Unit.INSTANCE;
      },
      error -> {
         ...
          return Unit.INSTANCE;
      }
   );
```
{% endtab %}
{% endtabs %}

- `url` - url przekierowania otrzymany z rozpoczętej transakcji
- `transactionCallback` - informuje o zakończeniu transakcji. Może być nullem ponieważ jest to wstępna informacja o statusie transakcji. Dla potwierdzenia rezultatu należy skorzystać z metody `checkTransactionStatus(orderId)` z klasy `Autopay`
- `eventCallback` - zwraca zdarzenia typu `APEvent`
- `errorCallback` - obsługuje błędy transakcji

**Zalecane użycie**: do obsługi `redirectUrl` po inicjalizacji transakcji w `onPreTransactionDone`.

### Analiza rezultatu transakcji

Rezultat transakcji jest otrzymywany w metodach `onPreTransactionDone` i `onActivationDone` i jest taki sam dla wszystkich typów transakcji/kanałów płatności. Rezultat transakcji zwracany przez kanał płatności jest tylko wstępną informacją o statusie transakcji (może być nullem). Jeśli w `APPreTransaction.redirectUrl` znajduje się wartość, **dokończenie transakcji należy wykonać** w `APWebView`. Jeśli w obiekcie `APPreTransaction` występuje parametr `reason` można spróbować go zmapować na enumerator `APErrorType`. Jeśli uda się zmapować, definicje wartości tego enuma są opisane w definicji klasy [APErrorType](szczegolowy-opis-klas-i-metod.md#aperrortype).

[Dla potwierdzenia rezultatu](../../bramka-platnosci-online/pozostale-operacje-api/transaction-status.md) należy skorzystać z metody `checkTransactionStatus()` z klasy `Autopay`.

Jeśli `onPreTransactionError` zostanie zwrócony błąd, trasnakcja nie powiodła się.

{% hint style="warning" %}
Jeśli token wygaśnie, w `onPreTransactionError` zwrócony zostanie `Throwable`. Aby sprawdzić czy jest to wyjątek informujący o wygaśnięciu tokenu, należy wywołać `ErrorUtils.isTokenExpired()`. Po zwróceniu przez tę metodę true, należy zablokować interfejs użytkownika, pobrać nowy token, zaktualizować go w SDK metodą `Autopay.updateToken()`, odblokować interfejs i pozwolić użytkownikowi na kontynuowanie płatności. Jeśli `ErrorUtils.isTokenExpired()` zwróci false, płatność nie powiodła się i powinno to zostać obsłużone po stronie aplikacji implementującej.
{% endhint %}

### Kompletny przykład poprawnie zintegrowanej biblioteki

1. Inicjalizacja SDK podając poprawne dane:

```kotlin
Autopay.init(
    AutopayConfig.Builder(
            token = "",
            serviceId = "serviceID",
            acceptorId = "acceptorID",
            environmentType = APEnvironmentType.PROD,
        )
        .enableLogging(false)
        .googlePayMerchantId(null)
        .contextPath("/payment")
        .currencies(listOf("PLN"))
        .regulationsFallbackLanguageCode("PL")
        .merchantCountryCode("PL")
        .useWebBlik(false)
        .build()
)
```

W wersji Java:

```java
Autopay.init(new AutopayConfig.Builder(
    APEnvironmentType.DEV.INSTANCE,
    "token",
    "serviceId",
    "acceptorId"
)
.contextPath("/payment")
.enableLogging(true)
.googlePayMerchantId("merchantId")
.useWebBlik(false)
.build());
```

2. Wewnątrz swojej kompozycji umieść `APGatewayListCompose`:

```kotlin
...
Column(
   Modifier.verticalScroll(rememberScrollState())
      .fillMaxWidth()
      .padding(horizontal = 16.dp, vertical = 12.dp)
) {
   APGatewayListCompose(
      BigDecimal("123.45"),
      paymentSummary = "Payment summary",
      customerEmail = "customer@email.com",
      customerPhone = "123456789",
      customerFirstName = "", //optional
      customerLastName = "", //optional
      onPreTransactionDone = { preTransaction: PreTransaction ->
         // handle preTransaction.redirectUrl or preTransaction.reason as? APErrorType
      },
      onPaymentStateChange = { sdkState: APSdkState ->
         // handle sdkState
      },
      onPreTransactionError = { throwable: Throwable ->
         if (it.isTokenExpired()) {
            // Display progress that blocks UI, refresh token in your app, update it by using:
            // Autopay.updateToken("new_token_here")
            // Hide progress and let user use retry button inside SDK
         } else {
            // handle throwable
         }
      },
   )
}
...
```

Lub w wersji Java umieść `APGatewayListView` wewnątrz scrollowalnego widoku i uzupełnij mu dane w kodzie:

{% tabs %}
{% tab title="GatewayListXml example" %}
```xml
...
<ScrollView
   android:layout_width="match_parent"
   android:layout_height="0dp"
   android:layout_weight="1">

   <eu.autopay.pay.sdk.ui.list.APGatewayListView
      android:id="@+id/gatewayList"
      android:layout_width="match_parent"
      android:layout_height="wrap_content"
      android:paddingHorizontal="16dp"
      android:paddingVertical="12dp" />
 </ScrollView>
 ...
```
{% endtab %}

{% tab title="GatewayListView example" %}
```Java
...
@Override
public void onViewCreated(@NonNull View view, @Nullable Bundle savedInstanceState) {
    super.onViewCreated(view, savedInstanceState);

    APGatewayListView gatewayView = view.findViewById(R.id.gatewayList);
    gatewayView.setAmount(new BigDecimal("123.45"));
    gatewayView.setCustomerEmail("customer@email.com");
    gatewayView.setCustomerPhone("123456789");
    gatewayView.setCustomerFirstName(""); //optional
    gatewayView.setCustomerLastName(""); //optional
    gatewayView.setPaymentSummary("Payment summary");
    gatewayView.setOnPreTransactionDone(apPreTransaction -> {
        // handle apPreTransaction.getRedirectUrl() or apPreTransaction.reason as? APErrorType
        return Unit.INSTANCE;
    });
    gatewayView.setOnPaymentStateChange(apSdkState -> {
        // handle apSdkState
        return Unit.INSTANCE;
    });
    gatewayView.setOnPreTransactionError(throwable -> {
        if (ErrorUtils.INSTANCE.isTokenExpired(throwable)) {
            // Display progress that blocks UI, refresh token in your app, update it by using:
            // Autopay.updateToken("new_token_here");
            // Hide progress and let user use retry button inside SDK
        } else {
            // handle throwable
        }
        return Unit.INSTANCE;
    });
}
...
```
{% endtab %}
{% endtabs %}

3. Następnie obsłużenie `redirectUrl` z obiektu `APPreTransaction` należy wykonać poprzez użycie widoku `APWebView` 

```kotlin
AndroidView(
   factory = { context ->
      val view = APWebView(context)
      view.canGoBack()
      view.loadUrl(
         url = "https://redirectUrl.com",
         transactionCallback = { apResult: APResult? ->
            ...
         },
         eventCallback = { apEvent: APEvent? ->
            ...
         },
         errorCallback = { apError: APError? ->
            ...
         },
      )
      view
   },
   modifier = Modifier.fillMaxSize(),
)
```

Lub w wersji Java:

{% tabs %}
{% tab title="APWebView example XML" %}
```xml
<eu.autopay.pay.sdk.ui.webview.APWebView
            android:id="@+id/webView"
            android:layout_width="match_parent"
            android:layout_height="match_parent" />
```
{% endtab %}

{% tab title="APWebView example Java" %}
```Java
((APWebView) view.findViewById(R.id.webView))
   .loadUrl(
      "https://redirectUrl.com",
      result -> {
         ...
          return Unit.INSTANCE;
      },
      event -> {
         ...
          return Unit.INSTANCE;
      },
      error -> {
         ...
          return Unit.INSTANCE;
      }
   );
```
{% endtab %}
{% endtabs %}

Pełne przykłady uruchamiania WebView, wraz z trzymaniem stanu przy zmianie konfiguracji / śmierci procesu aplikacji są przedstawione w [aplikacji demonstracyjnej](https://github.com/Autopay-S-A/demo-autopay-sdk-android).

## 3. Funkcjonalności zaawansowane

### Kontynuacja transakcji z linku

Oprócz startu transakcji bezpośrednio z aplikacji mobilnej, istnieje również możliwość kontynuacji transakcji na podstawie adresu `URL` otrzymanego z backendu aplikacji. W takim przypadku wykorzystywany jest widok [`APWebView`](#apwebview), który posiada metodę `loadUrl(url: String, transactionCallback: (APResult?) -> Unit, eventCallback: (APEvent?) -> Unit, errorCallback: (APError?) -> Unit)`.

Wykonaj poniższe czynności, aby zintegrować Twoją aplikację w trybie kontynuacji transakcji.

#### Wariant I (mieszany)

<figure><img src="../../.gitbook/assets/diagram_numbers_variant_I.png" alt=""><figcaption></figcaption></figure>

{% stepper %}
{% step %}
Aplikacja odpytuje swój backend o token transakcyjny (akcja dzieje się bez udziału SDK).
{% endstep %}

{% step %}
Backend aplikacji odpytuje backend Autopay o token transakcyjny (zob. [Skąd wziąć token?](../token.md)).
{% endstep %}

{% step %}
Backend aplikacji otrzymuje token transakcyjny ważny 1h.
{% endstep %}

{% step %}
Backend aplikacji przekazuje token transakcyjny do aplikacji mobilnej.
{% endstep %}

{% step %}
SDK odpytuje o listę kanałów płatności backend Autopay.
{% endstep %}

{% step %}
SDK odbiera listę kanałów płatności i ładuje ją do natywnych widoków.
{% endstep %}

{% step %}
Aplikacja mobilna musi mieć zaimplementowaną metodę `finishBeforePreTransaction` w natywnych widokach, dzięki której SDK nie rozpoczyna transkacji po kliknięciu przycisku **Płacę**, tylko przekazuje do aplikacji mobilnej zestaw parametrów klasy `APTransactionData` (możliwe parametry: PaymentToken, AuthorizationCode, GatewayId, RegulationParams, WalletType), które aplikacja mobilna przesyła do backendu partnera.
{% endstep %}

{% step %}
Backend partnera wykonuje odpytanie o przedtransakcję do backendu Autopay, dla otrzymanych od aplikacji mobilnej parametrów transakcji.
{% endstep %}

{% step %}
W rezultacie żądania rozpoczęcia transakcji, backend partnera dostaje w zależności od kanału płatności:
* Link do kontynuacji transakcji (PBL, Fast Transfer, Google Pay, Aktywacja i płatność kartą)
* Wstępne informacje o statusie transakcji (BLIK)
{% endstep %}

{% step %}
Backend aplikacji przekazuje link do kontynuacji transakcji do aplikacji mobilnej jako odpowiedź na informację o potrzebie rozpoczęcia transakcji.
{% endstep %}

{% step %}
Aplikacja wykorzystuje link do kontynuacji transakcji poprzez wywołanie metody `loadUrl(url: String, transactionCallback: (APResult?) -> Unit, eventCallback: (APEvent?) -> Unit, errorCallback: (APError?) -> Unit)` z klasy [`APWebView`](#apwebview).
{% endstep %}

{% step %}
Status transakcji zostaje przesłany do backendu partnera jako ITN (zob. [Powiadomienia ITN](../../bramka-platnosci-online/powiadomienia/itn.md)).
{% endstep %}
{% endstepper %}

#### Wariant III

<figure><img src="../../.gitbook/assets/diagram_numbers_variant_III.png" alt=""><figcaption></figcaption></figure>

{% stepper %}
{% step %}
Aplikacja informuje swój backend o potrzebie wystartowania transakcji na skutek np. kliknięcia przycisku **Zapłać** (akcja dzieje się bez udziału SDK).
{% endstep %}

{% step %}
Backend aplikacji odpytuje backend Autopay o przedtransakcję ([Przedtransakcja](../../bramka-platnosci-online/zaawansowane-scenariusze-platnosci/pretransaction.md)).
{% endstep %}

{% step %}
Backend aplikacji otrzymuje link do kontynuacji transakcji.
{% endstep %}

{% step %}
Backend aplikacji przekazuje link do kontynuacji transakcji do aplikacji mobilnej jako odpowiedź na informację o potrzebie rozpoczęcia transakcji.
{% endstep %}

{% step %}
Aplikacja wykorzystuje link do kontynuacji transakcji poprzez wywołanie metody `loadUrl(url: String, transactionCallback: (APResult?) -> Unit, eventCallback: (APEvent?) -> Unit, errorCallback: (APError?) -> Unit)` z klasy [`APWebView`](#apwebview).
{% endstep %}

{% step %}
Status transakcji zostaje przesłany do backendu partnera jako ITN (zob. [Powiadomienia ITN](../../bramka-platnosci-online/powiadomienia/itn.md)).
{% endstep %}
{% endstepper %}

#### Przykładowa kontynuacja transackji z linku

Kontynuacja transakcji z linku realizowana jest poprzez uruchomienie klasy `APWebView` z linkiem przekierowania otrzymanym w ramach rozpoczętej transakcji.

```kotlin
AndroidView(
   factory = { context ->
      val view = APWebView(context)
      view.canGoBack()
      view.loadUrl(
         url = "https://redirectUrl.com",
         transactionCallback = { apResult: APResult? ->
            ...
         },
         eventCallback = { apEvent: APEvent? ->
            ...
         },
         errorCallback = { apError: APError? ->
            ...
         },
      )
      view
   },
   modifier = Modifier.fillMaxSize(),
)
```

Lub w wersji Java:

{% tabs %}
{% tab title="APWebView example XML" %}
```xml
<eu.autopay.pay.sdk.ui.webview.APWebView
            android:id="@+id/webView"
            android:layout_width="match_parent"
            android:layout_height="match_parent" />
```
{% endtab %}

{% tab title="APWebView example Java" %}
```Java
((APWebView) view.findViewById(R.id.webView))
   .loadUrl(
      "https://redirectUrl.com",
      result -> {
         ...
          return Unit.INSTANCE;
      },
      event -> {
         ...
          return Unit.INSTANCE;
      },
      error -> {
         ...
          return Unit.INSTANCE;
      }
   );
```
{% endtab %}
{% endtabs %}

Pełne przykłady uruchamiania WebView, wraz z trzymaniem stanu przy zmianie konfiguracji / śmierci procesu aplikacji są przedstawione w [aplikacji demonstracyjnej](https://github.com/Autopay-S-A/demo-autopay-sdk-android).

### Aktywacja karty płatniczej

<figure><img src="../../.gitbook/assets/sdk/android/00_gateway_card_activation.jpg" alt="Formularz aktywacji karty płatniczej" width="300"><figcaption></figcaption></figure>

Widok w wariancie `INIT_WITH_REFUND`. W domyślnym wariancie `INIT_WITHOUT_PAYMENT` tekst o opłacie zwrotnej nie jest wyświetlany.

{% tabs %}
{% tab title="APCardActivationCompose" %}
```kotlin
@Composable public fun APCardActivationCompose(
    onActivationDone: (APPreTransaction) -> Unit,
    onActivationError: (Throwable) -> Unit = {},
    finishBeforePreTransaction: ((APTransactionData) -> Unit)? = null,
    orderId: String? = null,
    activationTextColor: APThemeColor = APThemeColor(Color(0xFF282828), Color(0xFFFAFAFA)),
    activationTextSize: TextUnit = 12.sp,
    customParams: Map<String, String>? = null,
    recurringActionType: APCardActivationRecurringAction =
        APCardActivationRecurringAction.INIT_WITHOUT_PAYMENT,
    customPayButtonTitle: String? = null,
    customActivationFeeText: String? = null,
    customerFirstName: String? = null,
    customerLastName: String? = null,
)
```
{% endtab %}

{% tab title="APCardActivationView" %}
```java
APCardActivationView cardPaywall = view.findViewById(R.id.cardPaywall);

cardPaywall.setOnActivationDone(apPreTransaction -> {
   return Unit.INSTANCE;
});
cardPaywall.setOnActivationError(error -> {
   return Unit.INSTANCE;
});
cardPaywall.setOrderId("");
cardPaywall.setActivationTextColor(new APThemeColor(Color.parseColor("#282828"), Color.parseColor("#FAFAFA")));
cardPaywall.setActivationTextSize(12);
cardPaywall.setFinishBeforePreTransaction(transactionData -> {
   return Unit.INSTANCE;
});
cardPaywall.setRecurringActionType(APCardActivationRecurringAction.INIT_WITHOUT_PAYMENT);  // optional
cardPaywall.setCustomPayButtonTitle(""); // optional
cardPaywall.setCustomActivationFeeText(""); // optional
cardPaywall.setCustomerFirstName(""); // optional
cardPaywall.setCustomerLastName(""); // optional
```
{% endtab %}

{% tab title="APCardActivationView XML" %}
```xml
<eu.autopay.pay.sdk.ui.card.APCardActivationView
   android:id="@+id/cardPaywall"
   android:layout_width="match_parent"
   android:layout_height="wrap_content" />
```
{% endtab %}
{% endtabs %}

**SDK** udostępnia widok pozwalający na dokonanie aktywacji karty płatniczej. Występuje tutaj zarówno wersja dla Compose `APCardActivationCompose`, jak i implementacja dla aplikacji wykorzystujących widoki z XML'ami `APCardActivationView`.

📌 **Zalecenie:** opakować widok w scrollowalny komponent, aby uniknąć zasłaniania widoku przez klawiaturę lub brak miejsca na ekranie urządzenia.

{% hint style="warning" %}
Jeśli token wygaśnie, w `onActivationError` zwrócony zostanie `Throwable`. Aby sprawdzić czy jest to wyjątek informujący o wygaśnięciu tokenu, należy wywołać `ErrorUtils.isTokenExpired()`. Po zwróceniu przez tę metodę true, należy zablokować interfejs użytkownika, pobrać nowy token, zaktualizować go w SDK metodą `Autopay.updateToken()`, odblokować interfejs i pozwolić użytkownikowi na kontynuowanie aktywacji.
{% endhint %}

- Wszystkie pola formularza są obowiązkowe.
- Niepoprawne uzupełnienie skutkuje pokazaniem błędu przy danym polu.
- Jeśli używany wariant SDK zawiera OCR – pojawi się ikona aparatu umożliwiająca odczyt danych karty.
- Jeżeli urządzenie obsługuje NFC – dostępna jest ikona NFC uruchamiająca skanowanie.
- Po poprawnym wypełnieniu formularza, przycisk aktywacji staje się aktywny.

- Widok można uruchomić w jednym z dwóch trybów, używając wartości pola `recurringActionType`: `APCardActivationRecurringAction.INIT_WITHOUT_PAYMENT` (domyślny) - nie obciąża użytkownika kwotą, brak tekstu informującego o opłacie; `APCardActivationRecurringAction.INIT_WITH_REFUND` - obciąża użytkownika kwotą 1.00 i wyświetla tekst informujący o pobieranej opłacie zwrotnej.
- `customPayButtonTitle` - opcjonalne pole którego wartość zastąpi tekst wyświetlany na przycisku aktywacji.
- `customActivationFeeText` - opcjonalny tekst zastępujący tekst informacyjny o pobieranej opłacie; jeśli zostanie podany wyświetla się zawsze, niezależnie od trybu podanego w `recurringActionType`
- `customerFirstName` - opcjonalne imię klienta, wpisane w pole imienia w formularzu karty, tylko gdy pole w formularzu jest puste. SDK usuwa cyfry i ogranicza długość do 40 znaków.
- `customerLastName` - opcjonalne nazwisko klienta, wpisane w pole nazwiska w formularzu karty, tylko gdy pole w formularzu jest puste. SDK usuwa cyfry i ogranicza długość do 40 znaków.

📌 **Wariant I (mieszany)** - jeśli korzystasz z `finishBeforePreTransaction`, zwrócony obiekt `APTransactionData` zależy od wybranego trybu `recurringActionType`:
- `INIT_WITHOUT_PAYMENT` (domyślny) - `amount` = 0, w `params` para `"RecurringAction"` - `"INIT_WITHOUT_PAYMENT"`,
- `INIT_WITH_REFUND` - `amount` = 1.00, w `params` para `"RecurringAction"` - `"INIT_WITH_REFUND"`.

Backend partnera powinien przekazać te wartości bez zmian w żądaniu rozpoczęcia transakcji. **UWAGA**: do wersji 4.1.0 aktywacja zawsze odbywała się w trybie `INIT_WITH_REFUND` z kwotą 1.00 - jeśli Twój backend zakładał stałą kwotę lub stały `RecurringAction`, dostosuj go albo ustaw `recurringActionType = INIT_WITH_REFUND`.

### Indywidualne grupy i kanały płatności

**Autopay SDK** umożliwia użycie dedykowanych pojedynczych grup i kanałów płatności, zamiast pełnej listy kanałów.

| **Typ widoku** | **Compose** | **XML**
|---|---|---
| BLIK | `APBlikGatewayCompose` | `APBlikGatewayView`
| Karty | `APCardGatewayCompose` | `APCardGatewayView`
| Google Pay | `APGooglePayGatewayCompose` | `APGooglePayGatewayView`
| Generyczny widok kanału płatności | `APGenericGatewayCompose` | `APGenericGatewayView`
| Generyczny widok grupy płatności | `APGenericGroupCompose` | `APGenericGroupView`
Wspólne parametry:
- `amount` - wymagany; kwota transakcji bez opłaty konsumenckiej
- `customerEmail` - dodatkowy parametr z emailem użytkownika, dołączany do dokonywanej transakcji. Zaleca się podanie jeśli posiadamy jego wartość
- `customerPhone` - dodatkowy parametr z numerem telefonu użytkownika, dołączany do dokonywanej transakcji. Zaleca się podanie jeśli posiadamy jego wartość
- `orderId` - opcjonalny identyfikator transakcji, musi mieć do 32 znaków z zakresu "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz_-", jeśli nie spełni tego kryterium, będzie wygenerowany automatycznie
- `onPreTransactionDone` - callback po udanej inicjalizacji transakcji (może zwrócić `redirectUrl`, którego otworzenie jest **wymagane** w `APWebView`)
- `onPreTransactionError` - callback w przypadku błędu przy inicjalizacji transakcji oraz w przypadku wygaśnięcia tokenu
- `finishBeforePreTransaction` - callback opcjonalny, jeśli nie jest nullem, wtedy `onPreTransactionDone` jest ignorowane, zwraca zestaw danych potrzebnych do samodzielnego rozpoczęcia transakcji z wykorzystaniem swojego backendu (Wariant I)
- `customParams` - opcjonalne dodatkowe parametry, które będą dodawane do requestów płatności

📌 Dla płatności BLIK mamy dodatkowy parametr `contentHeader` będący odniesieniem do przestrzeni tłumaczeń pozwalający na zmianę nagłówka tego kanału płatności.

📌 Dla 'Generycznego widoku kanału płatności' mamy dodatkowy parametr `gatewayType` definiujący który typ kanału płatności ma być w nim wyświetlony. Jeśli typ kanału nie występuje jako obiekt w `APGatewayType`, należy go utworzyć poprzez użycie metody `APGatewayType.fromId(gatewayId: Long)`.

📌 Dla 'Generycznego widoku grupy płatności' mamy dodatkowe parametry:
- `gatewayGroupType` - definiujący, który typ grupy płatności ma być w nim wyświetlony. Jeśli typ grupy nie występuje jako obiekt w `APGatewayGroupType`, należy go utworzyć poprzez użycie metody `APGatewayGroupType.fromApiType(type: String)`.
- `excludedGateways` - opcjonalny parametr pozwalający wykluczyć kanały płatnicze z widoczności w GUI

📌 Dla widoków kart (`APCardGatewayCompose` / `APCardGatewayView`) oraz generycznego widoku kanału płatności (`APGenericGatewayCompose` / `APGenericGatewayView`, gdy wyświetla kanał kartowy) mamy dodatkowe parametry:
- `customerFirstName` - opcjonalne imię klienta, wpisane w pole imienia w formularzu karty, tylko gdy pole w formularzu jest puste. SDK usuwa cyfry i ogranicza długość do 40 znaków.
- `customerLastName` - opcjonalne nazwisko klienta, wpisane w pole nazwiska w formularzu karty, tylko gdy pole w formularzu jest puste. SDK usuwa cyfry i ogranicza długość do 40 znaków.

Przykładowo dla płatności kartą (i analogicznie dla każdego innego widoku):

{% tabs %}
{% tab title="APCardGatewayCompose" %}
```kotlin
@Composable
public fun APCardGatewayCompose(
   amount: BigDecimal,
   customerEmail: String? = null,
   customerPhone: String? = null,
   orderId: String? = null,
   onPreTransactionDone: (APPreTransaction) -> Unit = {},
   onPreTransactionError: (Throwable) -> Unit = {},
   finishBeforePreTransaction: ((APTransactionData) -> Unit)? = null,
   customParams: Map<String, String>? = null,
   customerFirstName: String? = null,
   customerLastName: String? = null,
)
```
{% endtab %}

{% tab title="APCardGatewayView" %}
```java
APCardGatewayView cardGateway = view.findViewById(R.id.cardGateway);

cardGateway.setAmount(new BigDecimal("1.23"));
cardGateway.setOnPreTransactionDone(apPreTransaction -> {
   return Unit.INSTANCE;
});
cardGateway.setOnPreTransactionError(error -> {
   return Unit.INSTANCE;
});
cardGateway.setFinishBeforePreTransaction(transactionData -> {
   return Unit.INSTANCE;
});
cardGateway.setCustomerPhone("");
cardGateway.setCustomerEmail("");
cardGateway.setOrderId("");
cardGateway.setCustomerFirstName("");
cardGateway.setCustomerLastName("");
```
{% endtab %}

{% tab title="APCardGatewayView XML" %}
```xml
<eu.autopay.pay.sdk.ui.views.card.APCardGatewayView
   android:id="@+id/cardGateway"
   android:layout_width="match_parent"
   android:layout_height="wrap_content" />
```
{% endtab %}
{% endtabs %}

### Google Pay

{% hint style="warning" %}
Zaleca się ustawianie wartości `merchantId` (otrzymanej podczas rejestracji aplikacji w konsoli Google Pay) poprzez metodę `googlePayMerchantId()` w klasie `AutopayConfig.Builder`. Wynika to z planowanego wprowadzenia przez Google tej wartości jako obowiązkowej.
{% endhint %}

W przypadku integracji SDK w wariancie I (mieszanym), gdy aplikacja przesyła dane transakcji do swojego backendu, pomocna może okazać się statyczna metoda `extractPaymentTokenFromGooglePayPaymentToken()` z klasy `PreTransactionUtils`. Konwertuje ona `paymentToken` na format obsługiwany przez backend **Autopay**.

{% hint style="warning" %}
Przed wdrożeniem kanału płatności **Google Pay** na środowisko produkcyjne niezbędne jest zweryfikowanie zgodnie z [listą kontrolną](https://developers.google.com/pay/api/android/guides/test-and-deploy/integration-checklist) umieszczoną na stronie **Google**, czy wszystkie wymagane kroki z integracji zostały wykonane.
{% endhint %}

{% hint style="warning" %}
Wdrożenie na produkcję wymaga odpowiedniego podpisania aplikacji oraz jej włączenia na [profilu programisty](https://developers.google.com/pay/api/android/guides/test-and-deploy/deploy-your-application) w **Google Pay**.
{% endhint %}

### Generyczny widok grupy płatności

<figure><img src="../../.gitbook/assets/sdk/android/00_group_generic.jpg" alt="Generyczny widok grupy płatności" width="500"><figcaption></figcaption></figure>

- Samodzielny widok używany do obsługi grup generycznych kanałów płatności
- Ma podstawowe GUI, bez formularzy
- Wszelkie wymagane pola będą zebrane w WebView
- Po załadowaniu dane umożliwiają rozpoczęcie transakcji

### Regulaminy

Przed integracją **SDK** warto upewnić się w **Autopay** czy obsługa regulaminów i zgód dla płatności będzie odbywała się po stronie aplikacji mobilnej i  **SDK**. W zależności od konfiguracji po stronie **Autopay**, jeśli regulaminy i zgody nie mają być wyświetlane w widokach mobilnych, należy w obiekcie `Autopay` wywołać metodę `setRegulationsHidden` z odpowiednimi grupami kanałów płatności. Niezgodność konfiguracji po stronie **Autopay** i stanu `setRegulationsHidden` w  **SDK** może skutkować błędami podczas wykonywania transakcji.

##  4. Personalizacja

**SDK** umożliwia szereg globalnych personalizacji widoków, które udostępnia. Służy do tego metoda `Autopay.setUiStyle` przyjmująca z parametr obiekt `AutopayUIStyle`. Obiekt ten zawiera style domyślne oraz kolorystykę przedstawioną w aplikacji demonstracyjnej, tak by użytkownik mógł podmienić tylko to czego potrzebuje.

📌 **SDK** dostarcza domyślną stylistykę widoków zgodną i dostosowaną do wymogów dostępności WCAG. Przy wykorzystaniu SDK i dokonywaniu zmian w kolorach, wymiarach, twórca aplikacji bierze na siebie odpowiedzialność za ich dobór aby spełnić wymogi dostępności.

```kotlin
public data class AutopayUIStyle(
    val typography: APTypography = APTypography(),
    val primaryButtonStyle: APButtonStyle = APButtonStyle.APPrimaryButtonStyle,
    val secondaryButtonStyle: APButtonStyle = APButtonStyle.APSecondaryButtonStyle,
    val tertiaryButtonStyle: APButtonStyle = APButtonStyle.APTertiaryButtonStyle,
    val inputStyle: APTextInputStyle = APTextInputStyle(),
    val gatewayTitleStyle: APGatewayTitleStyle = APGatewayTitleStyle(),
    val checkboxStyle: APCheckboxStyle = APCheckboxStyle(),
    val switchStyle: APSwitchStyle = APSwitchStyle(),
    val radioButtonStyle: APRadioButtonStyle = APRadioButtonStyle(),
    val dialogStyle: APDialogStyle = APDialogStyle(),
    val loaderStyle: APLoaderStyle = APLoaderStyle(),
    val paymentSummaryStyle: APPaymentSummaryStyle = APPaymentSummaryStyle(),
    val dccPaymentFormStyle: APDCCPaymentFormStyle = APDCCPaymentFormStyle(),
    val errorColor: APThemeColor = APThemeColor(APColors.errorLight, APColors.errorDark),
    val footerIconsColor: APThemeColor = APThemeColor(APColors.greyDarkLight, APColors.greyDarkDark),
    val paymentListTileStyle: APPaymentListTileStyle = APPaymentListTileStyle(),
    val genericGroupGridStyle: APGenericGroupGridStyle = APGenericGroupGridStyle(),
) {
    /** Builder class to make easier creation [AutopayUIStyle] object in Java projects. */
    public class Builder(private var styleInstance: AutopayUIStyle = AutopayUIStyle()) {

        public fun build(): AutopayUIStyle = styleInstance

        public fun typography(typography: APTypography): Builder {
            styleInstance = styleInstance.copy(typography = typography)
            return this
        }

        public fun primaryButtonStyle(primaryButtonStyle: APButtonStyle): Builder {
            styleInstance = styleInstance.copy(primaryButtonStyle = primaryButtonStyle)
            return this
        }

        public fun secondaryButtonStyle(secondaryButtonStyle: APButtonStyle): Builder {
            styleInstance = styleInstance.copy(secondaryButtonStyle = secondaryButtonStyle)
            return this
        }

        public fun tertiaryButtonStyle(tertiaryButtonStyle: APButtonStyle): Builder {
            styleInstance = styleInstance.copy(tertiaryButtonStyle = tertiaryButtonStyle)
            return this
        }

        public fun inputStyle(inputStyle: APTextInputStyle): Builder {
            styleInstance = styleInstance.copy(inputStyle = inputStyle)
            return this
        }

        public fun gatewayTitleStyle(gatewayTitleStyle: APGatewayTitleStyle): Builder {
            styleInstance = styleInstance.copy(gatewayTitleStyle = gatewayTitleStyle)
            return this
        }

        public fun checkboxStyle(checkboxStyle: APCheckboxStyle): Builder {
            styleInstance = styleInstance.copy(checkboxStyle = checkboxStyle)
            return this
        }

        public fun switchStyle(switchStyle: APSwitchStyle): Builder {
            styleInstance = styleInstance.copy(switchStyle = switchStyle)
            return this
        }

        public fun radioButtonStyle(radioButtonStyle: APRadioButtonStyle): Builder {
            styleInstance = styleInstance.copy(radioButtonStyle = radioButtonStyle)
            return this
        }

        public fun dialogStyle(dialogStyle: APDialogStyle): Builder {
            styleInstance = styleInstance.copy(dialogStyle = dialogStyle)
            return this
        }

        public fun loaderStyle(loaderStyle: APLoaderStyle): Builder {
            styleInstance = styleInstance.copy(loaderStyle = loaderStyle)
            return this
        }

        public fun paymentSummaryStyle(paymentSummaryStyle: APPaymentSummaryStyle): Builder {
            styleInstance = styleInstance.copy(paymentSummaryStyle = paymentSummaryStyle)
            return this
        }

        public fun dccPaymentFormStyle(dccPaymentFormStyle: APDCCPaymentFormStyle): Builder {
            styleInstance = styleInstance.copy(dccPaymentFormStyle = dccPaymentFormStyle)
            return this
        }

        public fun errorColor(errorColor: APThemeColor): Builder {
            styleInstance = styleInstance.copy(errorColor = errorColor)
            return this
        }

        public fun footerIconsColor(footerIconsColor: APThemeColor): Builder {
            styleInstance = styleInstance.copy(footerIconsColor = footerIconsColor)
            return this
        }
		
        public fun genericGroupGridStyle(genericGroupGridStyle: APGenericGroupGridStyle): Builder {
            styleInstance = styleInstance.copy(genericGroupGridStyle = genericGroupGridStyle)
            return this
        }

        public fun paymentListTileStyle(paymentListTileStyle: APPaymentListTileStyle): Builder {
            styleInstance = styleInstance.copy(paymentListTileStyle = paymentListTileStyle)
            return this
        }
    }
}
```

Klasa ta zawiera zestaw klas grupujących personalizację odpowiednich widoków oraz kilka ogólnych parametrów. W przypadku ustawiania kolorów dla danych elementów korzystamy z klasy `APThemeColor` przyjmującej 2 parametry: `lightColor` - wymagany kolor dla trybu jasnego, a także `darkColor` będący kolorem używanym w trakcie korzystania z ciemnego trybu w systemie. Kolor dla trybu ciemnego jest opcjonalny, jeśli nie zostanie podany, brana jest wartość koloru dla trybu jasnego.

📌 **UWAGA** Bblioteka wspiera systemową obsługę trybu nocnego (dark/night mode). Aby kolorowanie elementów wizualnych działało poprawnie powinieneś podać we wszystkich miejscach wartość dla `darkColor`. Jeżeli nie używasz trybu nocnego w swojej aplikacji, powinieneś ustawić domyślny tryb `AppCompatDelegate.setDefaultNightMode(AppCompatDelegate.MODE_NIGHT_NO)` w klasie aplikacji lub w bazowym activity. Domyślnie SDK dostarcza kolory dla obu trybów.

Wszystkie parametry należące do biblioteki Compose mają swoje odpowiedniki, tak by można było je utworzyć w projektach pisanych w Javie:
- Dp, TextUnit - float konwertowany do tych wartości
- Color - integer
- FontWeight - integer
- TextStyle - osobna klasa `APTextStyleWrapper` mogąca być używana jako zamiennik

Każda klasa określająca styl ma także swoją klasę Builder, która może być pomocna w tworzeniu styli w projektach pisanych w Javie.

W klasie `AutopayUIStyle` możemy dostarczyć personalizację poszczególnych elementów:

- `errorColor` - kolor błędów
- `footerIconsColor` - kolor ikon partnerów występujący na dole listy kanałów płatności
- `typography` - zestaw styli tekstów wraz ze wspólnym kolorem domyślnym tekstów. System zakłada użycie biblioteki w 4 rozmiarach - 12, 14, 16, 18, o wadze 400. Jedynie czcionka o rozmiarze 12 ma swój pogrubiony odpowiednik o wadze 500. Każdy styl tekstu przekazywany jest w postaci parametrów **androidx.compose.ui.text.TextStyle** 
    - `defaultTextColor` - kolor tekstu dla wszystkich styli tekstów w tym obiekcie, nie dotyczy koloru tekstów na przyciskach
    - `labelSmall` - mały styl tekstu, domyślnie wielkości 12.sp
    - `labelSmallBold` - mały styl tekstu pogrubiony, domyślnie waga 500, domyślnie wielkości 12.sp
    - `labelMedium` - średni styl tekstu, domyślnie wielkości 14.sp
    - `labelLarge`- wielki styl tekstu, domyślnie wielkości 16.sp
    - `labelXLarge` - największy styl tekstu, domyślnie wielkości 18.sp
- `primaryButtonStyle`, `secondaryButtonStyle`, `tertiaryButtonStyle`- zestaw parametrów stylizujących przyciski, odpowiednio: `primaryButtonStyle` - główny (wypełniony) w SDK - używany na większości ekranów, `secondaryButtonStyle` -  przycisk dodatkowy (obramowany) w SDK, użwany w dialogu z odnośnikami do Regulaminów, dialogu przewalutowania, dialogu skanowania NFC, `tertiaryButtonStyle` - trzeci przycisk z domyślnie mniejszą czcionką, używany w sekcji regulaminów. Przycisk Google Pay korzysta tylko z `radius` i `minHeight` stylu `primaryButtonStyle` a jego kolorów nie można zmienić.

  <figure><img src="../../.gitbook/assets/sdk/android/00_style_buttons.png" alt="APButtonStyles" width="223"><figcaption></figcaption></figure>

    - `containerColor` - kolor tła przycisku
    - `inactiveContainerColor` - kolor tła przycisku w stanie zablokowanym
    - `contentColor` - kolor treści przycisku
    - `inactiveContentColor` - kolor treści przycisku w stanie zablokowanym
    - `borderColor` - kolor obramowania przycisku
    - `inactiveBorderColor` - kolor obramowania przycisku w stanie zablokowanym
    - `radius` - promień zaokrąglenia przycisku
    - `minHeight` - minimalna wysokość przycisku
    - `textStyle` - tekst stylu przycisku
    - `borderWidth` - grubość obramowania
- `inputStyle` - zestaw parametrów stylizujących widoki wprowadzania danych tekstowych 

  <figure><img src="../../.gitbook/assets/sdk/android/00_style_text_input.jpg" alt="APTextInputStyle" width="432"><figcaption></figcaption></figure>

    - `inputTextStyle` - styl tekstu wprowadzanego
    - `inputTextColor` - kolor tekstu wprowadzanego
    - `placeholderTextColor` - kolor tekstu placeholdera
    - `labelTextStyle` - styl tekstu etykiety nad widokiem
    - `labelTextColor` - kolor tekstu etykiety nad widokiem
    - `errorTextStyle` - styl tekstu błędu pod widokiem
    - `errorTextColor` - kolor tekstu błędu pod widokiem
    - `borderInactiveColor` - kolor obramowania w stanie domyślnym
    - `borderActiveColor` - kolor obramowania w stanie zaznaczonym
    - `borderErrorColor` - kolor obramowania w przypadku błędu w formularzu
    - `backgroundColor` - kolor tła wewnątrz obramowania
    - `trailingIconsColor` - kolor ikon dodatkowych (OCR i NFC w formularzu karty płatniczej w okienku numeru karty płatniczej)
    - `radius` - promień załamania obramowania
    - `strokeWidth` - grubość obramowania
    - `spaceBetweenInputs` - odległość między polami w formularzu
- `gatewayTitleStyle` - zestaw parametrów stylizujących tytuł kanału płatności po wybraniu danej formy i rozwinięciu jej szczegółów

  <figure><img src="../../.gitbook/assets/sdk/android/00_style_gateway_title.jpg" alt="APGatewayTitleStyle" width="432"><figcaption></figcaption></figure>

    - `backgroundColor` - kolor tła
    - `iconColor` - kolor ikon na przycisku - tylko w przypadku Karty płatniczej oraz Przelewów bankowych, pozostałe przyciski mają ikony wielokolorowe odpowiadające ich markom
    - `textColor` - kolor tekstu na przycisku
    - `textStyle` - styl tekstu na przycisku
    - `radius` - promień załamania tła
- `checkboxStyle` - zestaw parametrów stylizujących widoki typu checkbox
    ![APCheckboxStyle](../../.gitbook/assets/sdk/android/00_style_checkbox.png)
    - `checkedColor` - kolor wypełnienia zaznaczonego checkboxa
    - `uncheckedColor` - kolor obramowania w stanie domyślnym niezaznaczonym
    - `errorColor` - kolor obramowania w przypadku błędu spowodowanego niezaznaczeniem checkboxa
- `switchStyle` - zestaw parametrów stylizujących widoki typu switch
    ![APSwitchStyle](../../.gitbook/assets/sdk/android/00_style_switch.png)
    - `checkedThumbColor` - kolor przełącznika w stanie zaznaczonym
    - `uncheckedThumbColor` - kolor przełącznika w stanie niezaznaczonym
    - `checkedTrackColor` - kolor tła w stanie zaznaczonym
    - `uncheckedTrackColor` - kolor tła w stanie niezaznaczonym
    - `checkedBorderColor` - kolor obramowania w stanie zaznaczonym
    - `uncheckedBorderColor` - kolor obramowania w stanie niezaznaczonym
- `radioButtonStyle` - zestaw parametrów stylizujących widoki typu radio button
    ![APRadioButtonStyle](../../.gitbook/assets/sdk/android/00_style_radio_buttons.png)
    - `checkedColor` - kolor w stanie zaznaczonym
    - `uncheckedColor` - kolor w stanie odznaczonym
- `dialogStyle` - zestaw parametrów stylizujących wyświetlane okna w SDK
    - `dialogRadius` - zaokrąglenie okna
    - `dialogBackgroundColor` - kolor tła okna
- `loaderStyle` - zestaw parametrów stylizujących widoki ładowania danych
    ![APLoaderStyle](../../.gitbook/assets/sdk/android/00_style_loader.png)
    - `color` - kolor loadera
    - `size` - rozmiar loadera
- `paymentSummaryStyle` - zestaw parametrów stylizujących etykietę z podsumowaniem płatności

  <figure><img src="../../.gitbook/assets/sdk/android/00_style_payment_summary.png" alt="APPaymentSummaryStyle" width="239"><figcaption></figcaption></figure>

    - `backgroundColor` - kolor tła etykiety
    - `borderColor` - kolor obramowania etykiety
    - `borderWidth` - grubość obramowania etykiety
    - `dividerColor` - kolor separatora w etykiecie
    - `dividerHeight` - grubość separatora w etykiecie
    - `radius` - promień załamania obramowania etykiety
- `dccPaymentFormStyle` - zestaw parametrów stylizujących okno z formularzem przewalutowania przy płatności kartą

  <figure><img src="../../.gitbook/assets/sdk/android/00_style_dcc.png" alt="APDCCPaymentFormStyle" width="300"><figcaption></figcaption></figure>

    - `selectedBorderColor` - kolor obramowania etykiety zaznaczonej waluty
    - `unselectedBorderColor` - kolor obramowania etykiety niezaznaczonej waluty
    - `cellRadius` - promień załamania obramowania etykiety z walutą
    - `cellBackgroundColor` - kolor wypełnienia etykiety z walutą wewnątrz obramowania
- `paymentListTileStyle` - zestaw parametrów stylizujących grupy i kanały płatności na liście grup płatności

  <figure><img src="../../.gitbook/assets/sdk/android/00_gateway_group.jpg" alt="APPaymentListTileStyle" width="500"><figcaption></figcaption></figure>

    - `containerColor` - kolor tła grupy
    - `containerInactiveColor` - kolor tła nieaktywnej grupy
    - `borderColor` - kolor obramowania aktywnej grupy
    - `borderInactiveColor` - kolor obramowania nieaktywnej grupy
    - `borderWidth` - grubość obramowania grupy
    - `borderInactiveWidth` - grubość obramowania nieaktywnej grupy
    - `leadingIconColor` - kolor ikon grupy - tylko w przypadku jednokolorowych ikon (wszystkie poza BLIK, Google Pay, VISA)
    - `trailingIconColor` - kolor ikon rozwijania / zwijania grupy
    - `titleStyle` - styl tekstu wyświetlającego nazwę aktywnej grupy
    - `titleColor` - kolor tekstu wyświetlającego nazwę aktywnej grupy
    - `titleInactiveStyle` - styl tekstu wyświetlającego nazwę nieaktywnej grupy
    - `titleInactiveColor` - kolor tekstu wyświetlającego nazwę nieaktywnej grupy
    - `subtitleStyle` - styl tekstu opisu aktywnej grupy
    - `subtitleColor` - kolor tekstu opisu aktywnej grupy
    - `expandedCornerRadius`- promień załamania obramowania rozwiniętej grupy
    - `collapsedCornerRadius`- promień załamania obramowania zwiniętej grupy
    - `minCollapsedHeight` - minimalna wysokość zwiniętej grupy
    - `dividerColor` - kolor linii oddzielającej nazwę grupy od kanałów płatności
    - `dividerHeight` - wysokość linii oddzielającej nazwę grupy od kanałów płatności
    - `itemGridStyle` - styl siatki przycisków otwierających kanały płatności:
        - `columns` - liczba kolumn w grupie
        - `cellHeight` - wysokość komórki
        - `radius` - promień załamania komórki
        - `backgroundColor` - kolor tła komórki
        - `borderColor` - kolor obramowania aktywnej komórki
        - `borderInactiveColor` - kolor obramowania nieaktywnej komórki
        - `borderWidth` - grubość obramowania komórki
- `genericGroupGridStyle` - zestaw parametrów stylizujących kanały płatności na widokach `APGenericGroupCompose` i `APGenericGroupView`.

  <figure><img src="../../.gitbook/assets/sdk/android/00_style_generic_grid.jpg" alt="APGenericGroupGridStyle" width="500"><figcaption></figcaption></figure>

    - `columns` - liczba kolumn
    - `cellHeight` - wysokość komórki
    - `radius` - promień załamania komórki
    - `backgroundColor` - kolo tła komórki
    - `checkedBorderColor` - kolor obramowania zaznaczonej komórki
    - `uncheckedBorderColor` - kolor obramowania niezaznaczonej komórki
    - `inactiveBorderColor` - kolor obramowania nieaktywnej komórki

Dodatkowo jako developer możesz zmienić wartość nagłówka na płatności typu BLIK za pomocą metody `Autopay.setBLIKContentHeader(@StringRes value: Int)` przekazując odpowiednie tłumaczenie - w przypadku korzystania z listy, bądź jako parametr `contentHeader` jeśli korzystasz z pojedynczych widoków `APBlikGatewayCompose/APBlikGatewayView`.

### Samodzielna komunikacja z serwisem Autopay

**SDK** udostępnia szereg metod pozwalających na samodzielną obsługę płatności z serwisem **Autopay**. Wszystkie metody muszą być wywołane w osobnym wątku ze względu na komunikację HTTP odbywającą się wewnątrz ich implementacji. Tak samo jak w przypadku korzystania z dedykowanych widoków, na początku **trzeba wykonać inicjalizację całego SDK**.

Wszystkie metody dostępne są z obiektu `Autopay`.

#### Pobieranie pogrupowanej listy kanałów płatności

`public suspend fun getGroupedGatewaysList(): APGroupedGatewayList?`

`public fun getGroupedGatewaysListBlocking(): APGroupedGatewayList?`

Wywołanie tych metod zwraca pogrupowaną i posortowaną listę dostępnych grup i kanałów płatności z API `gatewaylist/v3`. Metody **NIE** filtrują kanałów po walucie, minimalnych i maksymalnych kwotach, stanie ani według żadnych innych kryteriów. Niektóre grupy mogą być puste. Najistotniejszym elementem w dalszej komunikacji z serwisem **Autopay** będzie parametr `APGateway.gatewayId`, który posłuży do rozpoczynania transakcji, a także pozwala na pobranie regulaminów i opłaty konsumenckiej dla danego kanału płatności. Metody wyświetlają log z `IllegalStateException`, jeśli SDK nie zostało prawidłowo zainicjalizowane.

#### Pobieranie listy kanałów płatności

`public suspend fun getGatewaysList(): APGatewayList?`

`public fun getGatewaysListBlocking(): APGatewayList?`

Wywołanie tych metod zwraca listy wszystkich dostępnych grup i kanałów płatności z API `gatewaylist/v3`. Metody **NIE** filtrują, sortują ani grupują zwracanych list. Najistotniejszym elementem w dalszej komunikacji z serwisem **Autopay** będzie parametr `APGateway.gatewayId`, który posłuży do rozpoczynania transakcji, a także pozwala na pobranie regulaminów i opłaty konsumenckiej dla danego kanału płatności. Metody wyświetlają log z `IllegalStateException`, jeśli SDK nie zostało prawidłowo zainicjalizowane.

#### Pobieranie regulaminów

`public suspend fun getRegulationsForGateway(gatewayId: Long): List<APRegulation>?`

`public fun getRegulationsForGatewayBlocking(gatewayId: Long): List<APRegulation>?`

Wywołanie tych metod zwraca listę regulaminów dla wybranego kanału płatności na podstawie jego identyfikatora. Pobieranie regulaminów nie jest wymagane, ale zalecane, ze względu na możliwą wymagalność ich akceptacji, która będzie musiała być przekazana jako parametry w obiekcie przekazywanym do metody rozpoczynającej transakcję w serwisie **Autopay**. Aby uzyskać takie parametry należy dla każdego regulaminu wywołać metodę `fun getPaymentParamsIfNeeded(): Map<String, String>`, która zwraca mapę takich parametrów jako klucz-wartość. Metody wyświetlają log z `IllegalStateException`, jeśli SDK nie zostało prawidłowo zainicjalizowane.

#### Pobieranie opłaty konsumenckiej

`public suspend fun getCustomerFeeForGateway(gatewayId: Long, amount: BigDecimal): APCustomerFee?`

`public fun getCustomerFeeForGatewayBlocking(gatewayId: Long, amount: BigDecimal): APCustomerFee?`

Opcjonalne metody zwracające informację o wymaganej opłacie konsumenckiej i jej odbiorcy. Opłata konsumencka zależna jest od identyfikatora wybranego kanału płatności oraz kwoty transakcji. Nie jest to wymagane w celu rozpoczęcia transakcji, jednak informacja o tej opłacie pojawi się na stronie z adresu przekierowania. Metody wyświetlają log z `IllegalStateException`, jeśli SDK nie zostało prawidłowo zainicjalizowane.

#### Rozpoczynanie transakcji

`public suspend fun makeTransaction(transactionData: APTransactionData): APPreTransaction?`

`public fun makeTransactionBlocking(transactionData: APTransactionData): APPreTransaction?`

Kluczowe metody rozpoczynające transakcję w serwisie **Autopay**. Na podstawie obiektu `transactionData` tworzony jest request pozwalający na dokonanie transakcji. Jedynym wymaganym parametrem tej klasy jest kwota `amount`, a brak podania parametru takiego jak `gatewayId`, będzie skutkować adresem przekierowania(`redirectUrl`), na którym będzie możliwość wyboru kanału płatności.
Istnieje kilka kluczowych parametrów, które są wymagane dla danych kanałów płatności:
- `authorizationCode` - kod BLIK dla kanału BLIK
- `googlePaymentToken` - token transakcji Google Pay otrzymany z SDK Google Pay
- `params` - mapa parametrów w postaci klucz-wartość umożliwiająca przekazanie dodatkowych parametrów do transakcji. 
    - W przypadku regulaminów tu powinny zostać dodane parametry otrzymana dla każdego regulaminu. Przykładowo:
        *"DefaultRegulationAcceptanceTime"* - *"2022-02-22 02:02:02"*
        *"DefaultRegulationAcceptanceState"* - *"ACCEPTED"*
        *"DefaultRegulationAcceptanceID"* - *"123"*
        Lub z prefiksem *Recurring* zamiast *DefaultRegulation* zależnie od typu dostarczonego regulaminu.
    - Dla płatności Google Pay należy dodać parę `"WalletType"` = `"SDK_NATIVE"`
    - Dla płatności kartą z płatnością automatyczną należy dodać parę `"RecurringAction"` - `"INIT_WITH_PAYMENT"`
    - Dla aktywacji karty płatniczej należy dodać parę `"RecurringAction"` - `"INIT_WITHOUT_PAYMENT"` (aktywacja bez obciążenia, kwota 0) lub `"INIT_WITH_REFUND"` (kwota 1.00 zwracana klientowi)

Zwracany obiekt transakcji - `APPreTransaction` - można obsłużyć w taki sam sposób otwierając url `redirectUrl` w dedykowanym widoku `APWebView`. Brak takiego zwracanego parametru lub jego pusta wartość, oznacza, że nie są wymagane dalsze kroki w aplikacji w procesowaniu transakcji, a w dalszym kroku można sprawdzić status transakcji na podstawie parametru `orderId`. Jeśli jednak obiekt posiada wartość parametru `reason`, oznacza to, że tworzenie transakcji się nie powiodło i ta wartość przedstawia powód niepowodzenia. Wartość parametru `reason` można spróbować zmapować na enum `APErrorType`, gdyż w większości przypadków powód niepowodzenia jest odwzorowaniem wartości tego enumeratora. Metody wyświetlają log z `IllegalStateException`, jeśli SDK nie zostało prawidłowo zainicjalizowane.

#### Sprawdzanie statusu transakcji

`public suspend fun checkTransactionStatus(orderId: String): APTransactionStatus?`

`public fun checkTransactionStatusBlocking(orderId: String): APTransactionStatus?`

Metody pozwalające na sprawdzenie statusu transakcji na podstawie jej identyfikatora - `orderId`, otrzymanego przy rozpoczynaniu transakcji jako parametr `APPreTransaction.orderId`. Zwracany obiekt ma listę transakcji przypisanych do zamówienia o podanym identyfikatorze, z których każda ma swój własny status `paymentStatus` lub informacje zwrotną o błędzie w parametrze `paymentStatusDetails`.
