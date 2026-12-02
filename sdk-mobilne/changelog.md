# Historia zmian SDK

Zmiany w kolejnych wersjach Autopay SDK dla Androida i iOS, od najnowszej. Przy przejściu między wersjami głównymi zajrzyj też do migracji: [Android](android/migracja-z-poprzednich-wersji.md), [iOS](ios/migracja.md).

{% tabs %}
{% tab title="Android" %}
### v4.1.1 (30.11.2026)

- Aktywacja karty: nowy parametr `recurringActionType` (`APCardActivationRecurringAction`: `INIT_WITHOUT_PAYMENT` – domyślny, `INIT_WITH_REFUND`). Zmiana domyślnego zachowania: aktywacja domyślnie bez obciążenia - kwota 0.
- Aktywacja karty: nowe parametry `customPayButtonTitle` i `customActivationFeeText`.
- Nowe parametry `customerFirstName` / `customerLastName` w `APGatewayListCompose/View`, `APCardGatewayCompose/View`, `APGenericGatewayCompose/View`, `APCardActivationCompose/View`, które wstępnie wypełniają pola imienia i nazwiska w formularzu karty.
- Dodano model `APCardActivationRecurringAction`.
- Pole `orderId` dopuszcza znaki `_` i `-`; przy niepoprawnej wartości SDK generuje nowy identyfikator i loguje błąd przy włączonym `enableLogging`.
- Przycisk Google Pay zastąpiony oficjalnym przyciskiem z biblioteki Google (`com.google.pay.button:compose-pay-button`).
- Aktualizacja biblioteki `Jackson` do 2.21.7 (usunięcie podatności bezpieczeństwa).

### v4.1.0 (01.09.2026)

Integracja z nową wersją API listy kanałów płatności - `gatewaylist/v3`. Wydanie wprowadza zmiany niekompatybilne wstecz: modele danych, widoki i konfiguracja zostały dostosowane do struktury odpowiedzi API v3, a GUI prezentuje kanały płatności w grupach definiowanych po stronie backendu.

#### Najważniejsze zmiany
- Grupowanie kanałów płatności - kanały są prezentowane w GUI w ramach grup definiowanych po stronie backendu.
- Dane pobierane z API - nazwy grup i kanałów, ikony kanałów, opisy oraz teksty przycisku płatności pochodzą z API (z wyjątkiem Google Pay). Jeśli tekst przycisku jest pusty, SDK użyje tekstu z lokalnych tłumaczeń.
- Limity kwot - kanał może definiować minimalną i maksymalną obsługiwaną kwotę dla danej waluty. Kanały, które nie obsługują podanej kwoty płatności, są ukrywane w GUI.
- Stan kanału płatności - kanały tymczasowo wyłączone są prezentowane jako nieaktywne, a kanały wyłączone na stałe nie są wyświetlane.
- Widok generyczny - kanały bez natywnych widoków w SDK (natywne: płatność kartą, BLIK, Google Pay) są obsługiwane przez ten widok.
- Nowy sposób wykluczania kanałów i grup płatności z GUI - oparty na modelu `APExcluding`.
- Parametry dodatkowe - wszystkie widoki przyjmują opcjonalne `customParams`, dołączane do requestów płatności.

#### Migracja
| Usunięte | Zamiennik |
| --- | --- |
| `APGatewayPaymentGroup` | `APGatewayGroupType` |
| `APBankGatewayCompose` / `APBankGatewayView` | `APGenericGroupCompose` / `APGenericGroupView` |
| `APVisaGatewayCompose` / `APVisaGatewayView` | `APGenericGatewayCompose` / `APGenericGatewayView` |
| `APGatewayButtonStyle` | `APPaymentListTileStyle` |
| `APBankGridStyle` | `APGenericGroupGridStyle` |
| `setBankContentHeader` | nagłówek pobierany bezpośrednio z API |
| `visibleGateways` | `excludedGateways` (model `APExcluding`) |

#### Modele
Dodane
- `APExcluding` - pozwala na wykluczenie kanałów i/lub grup płatności.
- `APGatewayGroup` – reprezentuje grupę płatności.
- `APGatewayGroupType` – reprezentuje typ grupy płatności.
- `APGatewayState` – reprezentuje stan kanału płatności.
- `APGatewayList` - zawiera listę kanałów i grup płatności.
- `APGroupedGatewayList` – zawiera listę grup płatności wraz z przypisanymi do nich kanałami.

Zmienione
- `APCurrency` - dodano opcjonalne pola `minAmount` oraz `maxAmount`.
- `APGateway` - zaktualizowano strukturę modelu, aby odpowiadała odpowiedzi API v3.
- `APGatewayType` - `enum` zastąpiony `sealed class`; identyfikacja typu odbywa się na podstawie `gatewayId`.
- `APSdkState` - zaktualizowano strukturę modelu, aby odpowiadała GUI z grupami płatności

Usunięte
- `APGatewayPaymentGroup` - zastąpiony przez `APGatewayGroupType`.

#### Callbacki
- `onPaymentStateChange` - zmieniony zwracany model `APSdkState`.

#### Konfiguracja
- `setRegulationsHidden` - przyjmuje teraz model `APExcluding`.
- `setBankContentHeader` - usunięto; nagłówek pobierany bezpośrednio z API.

#### Widoki
- Wszystkie widoki przyjmują teraz opcjonalne dodatkowe parametry, które będą dodawane do requestów płatności - `customParams`

Zmienione:
- `APGatewayListCompose` / `APGatewayListView`:
	- Dodano `showSingleItemGroup` - określa czy kliknięcie w grupę zawierającą jeden kanał ma ją rozwijać, czy przenosić użytkownika bezpośrednio na ekran płatności.
	- `visibleGateways` zastąpiono przez `excludedGateways` - przyjmuje teraz model `APExcluding`.
	
Dodane:
- `APGenericGroupCompose` / `APGenericGroupView` - pozwalają umieścić dowolną grupę kanałów płatniczych (wskazaną przez `APGatewayGroupType`). Widok nie obsługuje natywnych metod płatności: Google Pay, BLIK i płatności kartą.
- `APGenericGatewayCompose` / `APGenericGatewayView` - pozwalają umieścić generyczne kanały płatnicze (wskazane przez `APGatewayType`).

Usunięte:
- `APBankGatewayCompose` / `APBankGatewayView` - zastąpione przez `APGenericGroupCompose` / `APGenericGroupView`
- `APVisaGatewayCompose` / `APVisaGatewayView` - zastąpione przez `APGenericGatewayCompose` / `APGenericGatewayView`

#### Style (`AutopayUIStyle`)
- `APGatewayButtonStyle` został zastąpiony przez `APPaymentListTileStyle`.
- Dodano `APGenericGroupGridStyle`.
- Dodano `APGroupGridStyle`.
- Usunięto `APBankGridStyle`.

#### Autopay API
- `getGatewaysList()`
	- zwraca obiekt `APGatewayList` zawierający grupy oraz kanały płatności;
	- zwracana struktura odpowiada odpowiedzi API v3;
	- **nie wykonuje** filtrowania, sortowania ani grupowania.
- `getGroupedGatewaysList()`
	- zwraca listę `APGroupedGatewayList`;
	- przypisuje kanały płatności do odpowiednich grup;
	- sortuje wynik według pola `order`;
	- **nie filtruje** grup ani kanałów względem: waluty, obsługiwanej kwoty, stanu, posiadania nazwy, posiadania przypisanego typu grupy, czy innych ograniczeń;
	- zwrócona lista może zawierać puste grupy.

### v4.0.7 (21.08.2026)

- Naprawiono wpisywanie tekstu przy logowaniu do Google Pay w WebView (regresja w nowych wersjach Android WebView).
- Włączono natywną płatność Google Pay w WebView.
- Naprawiono błąd duplikacji klas występujący przy próbie integracji z niektórymi innymi bibliotekami.

### v4.0.6 (29.07.2026)

- Naprawiono nieprawidłową treść parametrów wysyłanych przy aktywacji płatności atuomatycznej.
- Naprawiono wysyłanie parametrów przy aktywacji karty.
- Usunięto typ pól tekstowych password w BLIK i płatności kartą.

### v4.0.5 (17.06.2026)

- Dodano parametr konfiguracyjny `useWebBlik` w `AutopayConfig` umożliwiający wprowadzanie kodu BLIK w WebView.
- Bugfix: pole `orderId` - dopuszczalna długość to teraz 1–32 znaki

### v4.0.4 (03.04.2026)

- Bugfix: poprawka crasha z v4.0.3 w przypadku korzystania z WebView bez użycia `Autopay.init`

### v4.0.3 (31.03.2026)

- WebView w przypadku stron wymagających dostępu do aparatu poprosi użytkownika o nadanie dostępu
- WebView w przypadku adresów stron których URL nie zaczyna się od "http" potraktuje taki URL jako deeplink i spróbuje uruchomić `Intent.ACTION_VIEW` z takim URLem.

### v4.0.2 (23.03.2026)

- Zmieniono sposób ustalania kwoty do aktywacji karty płatniczej: usunięto pobieranie opłaty konsumenckiej i zastąpiono to stałą wartością 1.00 
- Dodanie parametru `Currency` dla końcówki płatności `\payment`, parametr przyjmuje wartość zgodną z pierwszą wartością w `AutopayConfig.Builder().currencies()`

### v4.0.1 (02.03.2026)

- Przywrócenie metody `extractPaymentTokenFromGooglePayPaymentToken()` do nowej klasy `PreTransactionUtils`

### v4.0.0 (19.12.2025)

- Przepisano całą bibliotekę przy pomocy Jetpack Compose
- Zastąpiono publikację biblioteki poprzez .aar na wstrzykiwanie zależności poprzez Maven'a
- Zaleca się przejrzenie dokumentacji i zapoznanie się z nową wersją biblioteki
- Usunięto metodę samodzielnej transakcji z kartą płatniczą
- Podniesiono minimalne wspierane wersje: wersja systemu Android >= 8.0, Java min 11, Android Gradle Plugin min. 8.12.0, Gradle min. 9.0
- Zmianie uległy klucze i wartości tłumaczeń na inne języki

<details>

<summary>Wersje 3.x</summary>

**v3.9.4 (30.09.2024)**

- Poprawione i uporządkowane mapowanie błędów zwracanych z systemu na odpowiednie ENUM wraz z mapowaniem komunikatów błędów
- APTransactionCallback.onTransactionResult nigdy już nie zwraca `null`. Domyślna wartość: `PENDING`. Rezultat `APResult` oznaczony jako `NonNull`
- Blik: Usunięcie komunikatu z pytaniem o zamknięcie strony www
- Podniesienie poziomu targetSDK i compileSDK do 34

**v3.9.3 (27.05.2024)**

- Wyświetlanie kwoty prowizji

**v3.9.2 (11.04.2024)**

- Usunięcie niektórych zduplikowanych klas
- Poprawka na brak wyświetlającego się komunikatu w przypadku wyłączonego NFC

**v3.9.1 (29.02.2024)**

- poprawne treści przycisków w zależności od rodzaju płatności

**v3.9.0 (29.01.2024)**

- utworzono natywny widok kanału płatności typu VISA MOBILE
- poprawiono wyświetlanie regulaminów
- poprawiono bład `CONNECTION_ERROR`
- Usprawnienie bezpieczeństwa `WebView`

**v3.7.0 (7.04.2023)**

- wsparcia dla niektórych parametrów requestu GooglePay: 'totalPriceLabel', 'totalPriceStatus', 'countryCode' i 'totalPrice'
- nowe obowiązkowe ('amount') i opcjonalne ('totalPriceLabel', 'totalPriceStatus') argumenty w metodzie 'showGooglePayLayout' w klasie 'Autopay'
- możliwość ustawienia 'countryCode' innego niż "PL" dla transakcji GooglePay za pomocą metody 'setMerchantCountryCode' w klasie 'APConfig'
- nowe metody ustawienia parametrów GooglePay w klasie 'APGatewayCategoriesView': 'setGooglePayAmount', 'setGooglePayTotalPriceLabel', 'setGooglePayTotalPriceStatus'
- nowy obowiązkowy argument 'amount' dla metody 'setData' w klasie 'GooglePayView'
- nowe metody ustawiania parametrów w klasie 'GooglePayView': 'setTotalPriceLabel', 'setTotalPriceStatus'

**v3.6.3 (18.10.2022)**

- pełne wsparcie AndroidX (Sprawdź skecję `Migracje` w dokumentacji)
- akutalizacja target sdk do wersji 33
- poprawka do wklejania kodu BLIK z schowka

**v3.6.2 (13.04.2021)**

- dodano parametr `WalletType` do mapy parametrów zwracanych przez metodę `onPayClick(APGateway gateway, Map<String, String> params)` w interfejsie `APPaymentCardViewCallback`

**v3.6.1 (22.03.2021)**

- podmiana ikonki Google Pay

**v3.6.0 (23.11.2020)**

- zaimplementowano regulaminy dla wszystkich form płatności
- do klasy `APConfig` dodano metodę `setGatewayCurrencies(List<String> currencies)`, która umożliwia wyświetlanie kanałow płatności dostępnych tylko w danej walucie/walutach
- wszystkie klasy widoków dziedziczące z `APPaymentMethodView` rozszerzono o metodę `hideRegulations`, służącą do ukrycia regulaminów z danego widoku płatności
- do klas widoków dodano metody `setRegulationTextColor`, `setRegulationLinksColor`, `setRegulationTextSize`,`setRegulationMoreLessTextSize` oraz odpowiadające im atrybuty
 służące do stylizacji regulaminów

------------------------------------------------------------------------------------

**v3.4.6 (10.07.2020)**

- poprawki procesu płatności kartą

**v3.4.5 (02.03.2020)**

- aktualizacja certyfikatu dla środowiska testowego

**v3.4.4 (30.01.2020)**

- klasy `APPaymentCardView` i `APPaymentCardActivationView` rozszerzono o metodę `setNameSectionVisibility`, pozwalającą na ustawianie widoczności imienia i nazwiska właściciela karty 
- dodano możliwość ustawiania własnego orderId dla transakcji (nowy konstruktor w klasie  `APTransactionDataBuilder`)
- do klasy `APTransactionData` dodano statyczną metodę `extractPaymentTokenFromGooglePayPaymentToken`, pomocną w przypadku implementacji płatności Google Pay w mieszanym wariancie integracji SDK  
- dodano klasę `APLanguage`, pozwalającą na ustawienie domyślnego języka regulaminów
- poprawiono angielską wersję tekstu informującego o potrzebie włączenia nfc podczas sczytywania danych karty

------------------------------------------------------------------------------------

**v3.4.0 (10.09.2019)**

- dodano automatyczne odczytywanie danych z kart płatniczych z użyciem OCR i NFC

------------------------------------------------------------------------------------

**v3.3.0 (23.05.2019)**

- dodano automatyczne rozpoznawanie kart płatniczych MasterCard, których numery zaczynają się od 2
- dodano logotypy operatora płatności oraz certyfikatów bezpieczeństwa na każdym widoku
- dodano możliwość ustawiania atrybutu `merchantId` w klasie `APConfig` (wartość otrzymywana od Google podczas rejestracji aplikacji w konsoli Google Pay, wymagana do wykonywania płatności na środowisku produkcyjnym z wykorzystaniem Google Pay'a)
- naprawiono problem z cashowaniem ikon na liście przelewów bankowych

------------------------------------------------------------------------------------

**v3.2.818 (26.04.2019)**

- dodano obsługę timeout'ów przy wchodzeniu na WebView
- naprawiono błąd uniemożliwiający pobranie listy kanałów płatności na telefonach z systemem < Android 8.0

------------------------------------------------------------------------------------

**v3.2.777 (10.04.2019)**

- zmieniono parametry callbacków widoków - zwracają obiekt typu `APGateway` oraz listę parametrów potrzebnych do zainicjalizowania transakcji
- dodano regulaminy do płatności automatycznych kartą

------------------------------------------------------------------------------------

**v3.1.748 (14.03.2019)**

- poprawiono obsługę Google Pay'a w `APTransactionView`
- naprawio problemy z klawiaturą podczas wpisywania kodu BLIK
- dodano możliwość cofania się w `APTransactionView` (dodano metody `canGoBack()` i `goBack()`)

------------------------------------------------------------------------------------

**v3.1.740 (06.03.2019)**

- dodano możliwość stylowania pól formularza kartowego poprzez ustawianie atrybutu `textInputLayout` w stylach aplikacji (dotyczy tylko AndroidX)
- zastąpiono metodę `setCodeCellColor()` w klasie `APBlikView` metodą `setCellBackgroundColor()`
- dodano trzy nowe metody do klasy `APBlikView`: `setCursorDrawable()`, `setCellBackgroundDrawable()`, `setCellPadding()`

------------------------------------------------------------------------------------

**v3.1.731 (01.03.2019)**

- utworzono natywne widoki dla kanałów płatności typu karta płatnicza
- dodano kanał płatności Google Pay (szczegółowy opis w dokumentacji w punktach 3 i 4)
- połączono funkcjonalności karty płatniczej i karty płatniczej z płatnością automatyczną w jeden widok (`APPaymentCardView` - szczegółowy opis w dokumentacji w punktach 3 i 4)
- dodano możliwość aktywacji karty (`APPaymentCardActivationView`)
- dodano wsparcie trybu ciemnego (dark mode) poprzez obsługę flagi `AppCompatDelegate.getDefaultNightMode()`
- rozszerzono klasę `APTransactionData` oraz odpowiadający jej budowniczy (`APTransactionDataBuilder`) o parametry `paymentToken` i `googlePayPaymentToken`
- dodano nowe zdarzenie typu `APEvent` (CONTENT_LOADED) informujące o załadowaniu danych na stronie w WebView
- rozszerzono konstruktor obiektu `APConfig` o nowy parametr typu `String: acceptorId` - wymagany do płatności z wykorzystaniem Google Pay)

------------------------------------------------------------------------------------

**v3.0.0 (15.01.2019)**

- usunięto wszystkie widoki rozszerzające klasę `Activity`
- usunięto natywny widok kanału płatności typu Szybki Przelew (obecnie dane do szybkiego przelewu są wyświetlane w `WebView`, tak jak PBL)
- utworzono natywny widok listy kategorii kanałów płatności
- utworzono natywny widok kanału płatności typu BLIK
- dodano parametr `VersionSDK` do wszystkich zapytań wykonywanych przez SDK (również tych w WebView)
- wprowadzono możliwość stylowania natywnych widoków
- usprawniono obsługę obrotu ekranu
- dodano obsługę większej ilości zdarzeń w `WebView`
- naprawiono liczne błędy występujące w `WebView`
- ulepszono tłumaczenia na Angielski i Niemiecki
- usunięto wsparcie dla systemów starszych niż Android 5
- poprawiono wsparcie dla Androida 8 i 9
- zmieniono nazwy wielu klas (dodano przedrostek `AP`)
- ujednolicono rezultaty transakcji zwracane przez SDK

</details>
{% endtab %}

{% tab title="iOS" %}
<!-- TODO: uzupełnić datę wydania iOS 4.1.1 (w changelogu źródłowym: XX.XX.2026). -->

### v4.1.1

- Zmieniono domyślny typ rekurencji podczas aktywacji karty z `INIT_WITH_REFUND` na `INIT_WITHOUT_PAYMENT`.
- Rozszerzono inicjalizator `APCardActivationGatewayView` o opcjonalny parametr `recurringAction: APCardActivationRecurringAction = .initWithoutPayment`, umożliwiający wybór typu rekurencji.
- Dodano opcjonalne parametry `customPayButtonTitle` i `customActivationFeeText` do inicjalizatorów `APCardActivationGatewayView` oraz `APCardActivationGatewayContainerView`, umożliwiające ustawienie własnego tekstu przycisku i informacji o opłacie aktywacyjnej.
- Dodano opcjonalne parametry `customerFirstName` i `customerLastName` do inicjalizatora `APCardActivationGatewayView` oraz `APGatewayBaseViewModelData`, umożliwiające wstępne uzupełnienie imienia i nazwiska w formularzu aktywacji karty oraz w formularzu płatności kartą.

### v4.1.0 (03.09.2026)

#### Modele
- **`APCurrency`**
  - Dodano pola `minAmount` oraz `maxAmount`.
- **`APGateway`**
  - Zaktualizowano strukturę modelu, aby odpowiadała odpowiedzi API v3.
- **`APGatewayType`**
  - Identyfikacja typu odbywa się teraz na podstawie `gatewayId`.
- **`APGatewayPaymentGroup`**
  - Model został usunięty.
  - We wszystkich miejscach został zastąpiony przez `APGatewayGroupType`.
- **`APGatewayBaseViewModelData`**
	- Dodano`customParams: [String: String]?`
		- Parametry przekazywane wyłącznie podczas inicjalizacji ViewModelu.
		- Nie mogą być modyfikowane po jego utworzeniu.
	- Usunięto `bankContentHeaderTitle `
		- Nagłówek pobierany jest bezpośrednio z API.
 
#### Konfiguracja
- **`APConfig`**
  - Parametr `regulationsHidden` przyjmuje teraz model `APExcluding`.
  - `APExcluding` umożliwia wykluczenie:
    - grup płatności,
    - kanałów płatności.
    
#### Style
- **`APButtonStyle`**
  - Usunięto `paymentButton` (`APButtonStyleType`).
  - Dodano `paymentListTileStyle` (`APPaymentListTileStyle`).
- **`APBankGridStyle`**
  - Zastąpiono przez `APGenericGroupGridStyle`.
- **`APStyleManager`**
  - `bankGridStyle` → `genericGroupGridStyle`
  - `paymentMethodButtonStyle` → `paymentListTileStyle`

#### Callbacki
- **`APPayTappedCallback`**
  - Zwraca teraz `APGatewayItem` zawierający grupę oraz gateway zamiast `APGatewayPaymentGroup` i `APGateway`.

#### Widoki
- **`APGatewayListContainerView` / `APGatewayListView`**
	- Dodano `showSingleItemGroup`
		- Parametr określa czy grupy z jednym kanałem mają być rozwijane czy kierować bezpośrednio na ekran płatności.
	- Zmieniono `excludedGatewayPaymentGroups` na `excludedGateways`
		- Przyjmuje teraz `APExcluding`
	- Zmieniono `selectedPaymentGroupHandler` na `selectedGatewayHandler`
		- Zwraca teraz `APGatewayItem`
- **`APBankTransferGatewayContainerView` / `APBankTransferGatewayView`**
	- Widok został usunięty. Zastąpiono go przez `APGenericGroupView` / `APGenericGroupContainerView`
	- `APGenericGroupView` obsługuje dowolną grupę płatności (`APGatewayGroupType`).
	- Natywne metody płatności Apple Pay, BLIK, płatność kartą nie są obsługiwane przez ten widok i zostaną automatycznie przekierowane do przepływu WebView.
- **`APVisaGatewayContainerView` / `APVisaGatewayView`**
	- Widok został usunięty. Zastąpiono go przez `APGenericGatewayView` / `APGenericGatewayContainerView`
	- `APGenericGroupView` obsługuje dowolny kanał płatności (`APGatewayType`).
	- Natywne metody płatności Apple Pay, BLIK, płatność kartą nie są obsługiwane przez ten widok i zostaną automatycznie przekierowane do przepływu WebView.

#### Nowe modele
Dodano następujące modele:

- `APGatewayGroup` – reprezentuje grupę płatności.
- `APGatewayGroupType` – reprezentuje typ grupy płatności.
- `APGatewayState` – reprezentuje stan kanału płatności.
- `APGatewayList` – zawiera:
  - `[APGatewayGroup]`,
  - `[APGateway]`.
- `APGroupedGatewayItem` – zawiera grupę płatności wraz z przypisanymi do niej kanałami.

#### Autopay API
- **`getGatewayList()`**
	- Metoda zwraca teraz obiekt `APGatewayList`, zawierający grupy płatności oraz kanały płatności.
	- Metoda **nie wykonuje** filtrowania, sortowania i grupowania.
	- Zwracana struktura odpowiada odpowiedzi API v3.
- **`getGroupedGatewayList()`**
	- Nową metoda zwracającą listę `APGroupedGatewayItem`.
	- Grupuje kanały płatności do odpowiednich grup,
	- Zwraca wynik posortowany względem pola `order`,
	- Metoda **nie filtruje** grup i kanałów względem waluty, stanu czy innych ograniczeń.

### v4.0.6 (28.07.2026)

- Naprawiono nieprawidłową treść parametrów wysyłanych przy aktywacji płatności atuomatycznej.

### v4.0.5 (29.06.2026)

- Dodano brakujący prametr inicjalizatora `sizeChanged: @escaping (CGSize) -> Void` w  `APCardActivationGatewayContainerView`
- Dodano parametr konfiguracyjny `useWebBlik` w `APConfig` umożliwiający wprowadzanie kodu BLIK w WebView.
- Zakończenie wsparcia dla Objective-C

### v4.0.4 (19.05.2026)

- Dodano możliwość przekazania parametru orderId do  `APCardActivationGatewayView`, `APCardActivationGatewayContainerView` oraz `APGatewayBaseViewModelData`. Parametr orderId musi zawierać przynajmniej 1 a maksynalnie 32 znaki z podanego zakresu "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz", jeśli nie spełni tego kryterium, będzie zastąpione wygenerowanym automatycznie przez SDK.

### v4.0.3 (27.03.2026)

- Dodano obsługę dostępu do kamery wewnątrz WKWebView.  
  ⚠️ Wymagana zmiana po stronie integrującego: klucz `NSCameraUsageDescription` w `Info.plist` niezależnie od wariantu biblioteki.
- `APCardActivationGatewayView`, `APCardActivationGatewayContainerView` – parametr inicjalizatora `doneTappedCallback: APPWebViewCallback?` zmieniono na `paymentViewCallback: APPPaymentViewCallback?`

### v4.0.2 (23.03.2026)

- Zmieniono sposób ustalania kwoty do aktywacji karty płatniczej: usunięto pobieranie opłaty konsumenckiej i zastąpiono to stałą wartością 1.00 
- Dodanie parametru `Currency` dla końcówki płatności `\payment`, parametr przyjmuje wartość zgodną z wartością w `APConfig`

### v4.0.0 (19.12.2025)

- Przepisano całą bibliotekę przy pomocy SwiftUI
- Usunięto widoki storyboard oraz xib
- Wszystkie formy płatności są teraz samodzielne - nie oczekują na przekazanie danych do wyświetlenia widoku.
- Zaktualizowano zarządzenie stylami poprzez dodanie `APStyleManager`
- Dodano możliwość integracji z biblioteką za pomocą SPM lub CocoaPods
- Zaleca się przejrzenie dokumentacji i zapoznanie się z nową wersją biblioteki
- Dla implementacji Objective-C klasę Autopay zastąpiono klasą AutopayObjC
- Podniesiono minimalne wspierane wersje systemu iOS >= 15.0

<details>

<summary>Wersje 3.x</summary>

**v3.9.4 (30.09.2024)**

- Poprawione i uporządkowane mapowanie błędów zwracanych z systemu na odpowiednie ENUM wraz z mapowaniem komunikatów błędów
- transactionDidFinish(with result: APResult?) Domyślna zwracana wartość: `PENDING`

**v3.9.3 (16.08.2024)**

- Wyświetlanie kwoty prowizji
- poprawiono obsługę wyświetlania błędów

**v3.9.2 (11.04.2024)**

- dodanie manifestu prywatności Apple
- wsparcie dla symulatorów arm64

**v3.9.1 (29.02.2024)**

- poprawne treści buttonów w zależności od rodzaju płatności

**v3.9.0 (29.01.2024)**

- utworzono natywny widok kanału płatności typu VISA MOBILE
- poprawiono wyświetlanie regulaminów

**v3.8.0 (18.10.2023)**

- poprawiono zapętlenie odpytań o certyfikaty, gdy nie ma poprawnej w odpowiedzi
- rebranding - dostosowanie do nowej domeny

**v3.6.3 (31.10.2022)**

- dodano obsługę tagów w regulaminach
- poprawiono walidację pól w widoku karty płatniczej
- dodano wersję biblioteki bez OCR wspierającą procesory Apple Silicon

**v3.6.2 (08.04.2021)**

- dodano parametr `WalletType` do słownika parametrów zwracanych przez metodę `paymentCardPayDidClick(with gateway: APGateway, and params: [String: String])`

**v3.6.1 (17.12.2020)**

- poprawiono przekazywanie parametrów w delegacie `APApplePayViewDelegate`

**v3.6.0 (23.11.2020)**

- zaimplementowano regulaminy dla wszystkich form płatności

- dodano zmienną `globalHeaderTextStyle` do klasy `APPaymentMethodView` służącą do ustawiania stylu dla headerów form płatności

- dodano zmienną `regulationTextStyle` do klasy `APPaymentMethodView` służącą do ustawiania stylu dla regulaminów form płatności

- dodano metodę `set(_ partnerScrollView: UIScrollView)` do klasy `APBankTransferGridView`, dzięki której możliwe jest automatyczne skrolowanie na ekranie listy banków

- dodano metodę `setGatewayCurrencies(currencies: [String])` do klasy `APConfig`, która umożliwia wyświetlenie kanałów płatności dostępnych tylko w danej walucie/walutach

- wszystkie klasy widoków dziedziczące z `APPaymentMethodView` rozszerzono o metodę `hideRegulations`, służącą do ukrycia regulacji z danego widoku płatności.

**v3.5.0 (21.09.2020)**

- zmiany wizualne widoków płatności

- usunięto możliwość zmiany koloru separatora na liście kanałów płatności

- dodano zmienną `borderColor` służącą do ustawiania koloru obramowania kanału płatności

**v3.4.7 (14.07.2020)**

- poprawki do procesu płatności kartą

**v3.4.6 (10.07.2020)**

- poprawki do procesu płatności kartą

**v3.4.5 (02.03.2020)**

- aktualizacja certyfikatu dla środowiska testowego

**v3.4.4 (28.02.2020)**

- klasy `APPaymentCardView` i `APPaymentCardActivationView` rozszerzono o flagę `isNameSectionVisible`, pozwalającą na ustawianie widoczności imienia i nazwiska właściciela karty 
- dodano możliwość ustawiania własnego orderId dla transakcji (nowy konstruktor w klasie  `APTransactionData`)

------------------------------------------------------------------------------------

**v3.4.3 (31.10.2019)**

- naprawiono crash-a występującego na ekranie OCR w iOS 13

------------------------------------------------------------------------------------

**v3.4.2 (25.09.2019)**

- dodano obsługę Dark Mode w iOS 13

------------------------------------------------------------------------------------

**v3.4.1 (17.09.2019)**

- naprawiono skanowanie kart płatniczych przy pomocy aparatu (OCR) w iOS 13

------------------------------------------------------------------------------------

**v3.4.0 (10.09.2019)**

- dodano skanowanie kart płatniczych przy pomocy aparatu (OCR)
- poprawiono wprowadzanie numeru karty płatniczej
- dodano stylowanie dla aktywnych pól tekstowych wraz z ich etykietami

------------------------------------------------------------------------------------

**v3.3.1 (15.06.2019)**

- poprawiono proces aktywacji karty na urządzeniu z ustawionym 12 godzinnym formatem daty 

------------------------------------------------------------------------------------

**v3.3.0 (23.05.2019)**

- dodano automatyczne rozpoznawanie kart płatniczych MasterCard, których numery zaczynają się od 2
- dodano logotypy operatora płatności oraz certyfikatów bezpieczeństwa na każdym widoku

------------------------------------------------------------------------------------

**v3.2.1071 (26.04.2019)**

- dodano obsługę timeout'ów przy wchodzeniu na WebView

------------------------------------------------------------------------------------

**v3.2.985 (10.04.2019)**

- dodano możliwość płatności przy użyciu Apple Pay 
- w widoku `APGatewayCategoriesView` dodano sekcję Apple Pay
- rozszerzono klasę `APTransactionData` o metodę `setApplePayPaymentToken`, wykorzystywaną przy płatnościach Apple Pay
- zmieniono parametry callbacków widoków - zwracają obiekt typu `APGateway` oraz listę parametrów potrzebnych do zainicjalizowania transakcji
- dodano regulaminy do płatności automatycznych kartą
- nawigacja po polach formularzy z poziomu klawiatury systemowej

------------------------------------------------------------------------------------

**v3.1.1 (06.03.2019)**

- poprawiono obsługę Google Pay'a w `APTransactionView`

------------------------------------------------------------------------------------

**v3.1 (01.03.2019)**

- utworzono natywne widoki dla kanałów płatności typu karta płatnicza
- połączono funkcjonalności karty płatniczej i karty płatniczej z płatnością automatyczną w jeden widok (`APPaymentCardView` - szczegółowy opis w dokumentacji w punktach 3 i 4)
- dodano możliwość aktywacji karty (`APPaymentCardActivationView`)
- rozszerzono klasę `APTransactionData`  o parametr `paymentToken`, wykorzystywany przy płatnościach kartowych
- dodano nowe zdarzenie typu `APEvent` (contentLoaded) informujące o załadowaniu danych na stronie w WebView
- rozszerzono inicjalizator obiektu `APConfig` o nowy parametr typu `String: acceptorId`
- dodano klasy `APGlobalStyle`, `APGlobalTextFieldStyle` i `APLayerStyle`, służące do stylizacji
- w klasie `APBlikView` dodano pole `globalTextfieldStyle`, usunięto możliwość stylowania loadera poprzez ustawienie własnego UIActivityIndicatorView. Zamiast tego loader przyjmuje kolor ustawiony poprzez zmienną `globalColor`

------------------------------------------------------------------------------------

**v3.0.0 (15.01.2019)**

- usunięto wszystkie widoki rozszerzające klasę `ViewController`
- usunięto natywny widok kanału płatności typu Szybki Przelew (obecnie dane do szybkiego przelewu są wyświetlane w `WebView`, tak jak PBL)
- utworzono natywny widok listy kategorii kanałów płatności
- utworzono natywny widok kanału płatności typu BLIK
- dodano parametr `VersionSDK` do wszystkich zapytań wykonywanych przez SDK (również tych w WebView)
- wprowadzono możliwość stylowania natywnych widoków
- usprawniono obsługę obrotu ekranu
- dodano obsługę większej ilości zdarzeń w `WebView`
- naprawiono liczne błędy występujące w `WebView`
- ulepszono tłumaczenia na Angielski i Niemiecki
- zmieniono nazwy wielu klas (dodano przedrostek `AP`)
- ujednolicono rezultaty transakcji zwracane przez SDK

</details>
{% endtab %}
{% endtabs %}
