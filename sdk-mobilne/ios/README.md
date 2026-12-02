---
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# iOS

## 1. Przygotowanie projektu - wymagana konfiguracja

SDK dystrybuowane jest w formie xcframework za pomocą SPM lub cocoa pods. Wspiera projekty napisane w Swift, dla systemu iOS 15.0 lub wyższego. SDK jest kompatybilne z projektami budowanymi w Xcode wersji 16 lub wyższej.

### Zanim zaczniesz
Instrukcja dodania SDK do aplikacji iOS przez **Swift Package Manager** oraz **CocoaPods** i **dwóch wariantów** biblioteki:

- `AutopaySdk` – wariant pełny (z OCR)
- `AutopaySdkWithoutOCR` – wariant bez OCR

**Repozytorium:** `https://github.com/Autopay-S-A/autopay-sdk-pay-ios`

---

### 1.1 Instalacja przez Swift Package Manager (SPM)

#### 1.1.1 Dodanie przez UI Xcode
1. Otwórz projekt → **File** → **Add Package Dependencies…**
2. Wklej URL repozytorium: `https://github.com/Autopay-S-A/autopay-sdk-pay-ios`
3. Wybierz regułę wersji (np. **Exact** `4.1.0` lub **Up to Next…** od tej wersji).
4. Z listy produktów zaznacz **jeden**:
   - `AutopaySdk`
   - `AutopaySdkWithoutOCR`
5. Zatwierdź.

#### 1.1.2 Dodanie przez Packages.swift
W pliku **Package.swift** dodaj nowe dependencies

```swift
dependencies: [
    .package(url: "https://github.com/Autopay-S-A/autopay-sdk-pay-ios", .upToNextMajor(from: "4.1.0"))
]
```

---

### 1.2 Instalacja przez CocoaPods

Wybierz **jeden** wariant SDK (lub użyj różnych w odrębnych targetach):

```ruby
platform :ios, '15.0'
use_frameworks!

target 'YourAppTarget' do
  # Wariant pełny (z OCR):
  pod 'AutopaySdk', :git => 'https://github.com/Autopay-S-A/autopay-sdk-pay-ios

  # — ALBO — wariant bez OCR:
  # pod 'AutopaySdkWithoutOCR', :git => 'https://github.com/Autopay-S-A/autopay-sdk-pay-ios'
end
```

Instalacja:
```ruby
pod deintegrate
rm -rf Pods Podfile.lock
pod install
```

---

### 1.3 Import w kodzie
**Swift:**

```swift
import AutopaySdk               // lub import AutopaySdkWithoutOCR
```

### 1.4 Wybór wariantu SDK
- **`AutopaySdk`** – pełny (z OCR, korzysta z Vision/VisionKit).
- **`AutopaySdkWithoutOCR`** – lżejszy, bez OCR.
- W jednym **targetcie** aplikacji używaj **jednego** wariantu.

---

### 1.5 Uprawnienia, capabilities i manifest prywatności

- **Apple Pay / PassKit** – włącz Capability **Apple Pay** oraz skonfiguruj **Merchant ID** w `*.entitlements`.
- **Kamera** – wymagane jest dodanie do `Info.plist` klucza:  
  `NSCameraUsageDescription` z opisem powodu użycia kamery. SDK wymaga dostępu do kamery w celu realizacji niektórych metod płatności oraz do odczytywania danych z karty (OCR)
- **Privacy manifest (`PrivacyInfo.xcprivacy`)** – plik jest dołączony w `.framework` SDK i zostanie wbudowany automatycznie (SPM i CocoaPods).  
  Jeśli aplikacja używa dodatkowych „Required Reason APIs”, dołącz **własny** manifest.

📌 Ważne: Klucz `NSCameraUsageDescription` jest wymagany niezależnie od wariantu integracji SDK. Jego brak może zakłócić działanie zarówno SDK jak i aplikacji mobilnej.

---

### 1.6 Aktualizacja wersji
- **SPM:** `File → Packages → Update to Latest Package Versions` lub ręcznie zmień wersję w panelu pakietów.
- **CocoaPods:** `pod update AutopaySdk` (lub `AutopaySdkWithoutOCR`).

---

## 2. Tutorial - przykładowa implementacja

Poniższy tutorial opisuje sposób integracji biblioteki w wariancie z wykorzystaniem tokenu transakcyjnego uzyskanego z backendu aplikacji (Wariant 2). Zalecany jest wariant mieszany – z użyciem `WebView` i tworzeniem transakcji po stronie backendu. Aplikacja otrzymuje jedynie link do kontynuacji, który następnie jest ładowany w komponencie [WebView](#webview-webviewcontainerview).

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

### Przygotowanie obiektu APConfig

Do poprawnego działania **SDK** w większości klas niezbędne jest przekazanie obiektu `APConfig` zainicjalizowanego specjalnym **tokenem transakcyjnym** do bezpośredniej komunikacji SDK z Systemem Płatności Online BM, **numerem serwisu**, **numerem akceptanta** przydzielonymi przez System Płatności Online BM, **typem środowiska** Systemu Płatności Online BM oraz opcjonalnie **identyfikatorem Merchant Apple Pay**.

Wymagane pola:

- `token`
- `serviceId`
- `acceptorId`
- `environmentType` - `APEnvironmentEnum.dev` lub `APEnvironmentEnum.prod`, w zalezności od środowiska (sandbox lub produkcjne)

Opcjonalne pola:

- `contextPath` - ścieżka endpointu inicjującego transakcję, domyślnie `/payment`
- `applePayMerchantId` — identyfikator merchanta Apple Pay
- `currencies` — lista obsługiwanych walut (domyślnie tylko `PLN`); zaleca się podanie jednej waluty
- `countryCode` - kod kraju wykorzystywany do płatności **ApplePay**, domyślnie `PL`
- `defaultRegulationsCode` - domyślny kod kraju dla którego zostaną pobrane regulaminy w przypadku gdy dla obecnego języka urządzenia nie jest możliwe pobranie regulaminów, domyślnie `PL`. Dopuszczalne wartości to: PL, EN, DE, CS, ES, FR, IT.
Użycie innych wartości niż PL powinno być potwierdzone w trakcie integracji i powinno zależeć od faktycznego wyboru języka w Serwisie przez Klienta.
- `regulationsHidden ` - steruje możliwością wyświetlania regulaminów na kanałach płatności oraz całych grupach, domyślnie na wszystkich kanałach i grupach regulaminy są widoczne
- `useWebBlik ` - wyłącza możliwość wprowadzania kodu BLIK na ekranie natywnym. W takim przypadku proces wpisywania kodu BLIK jest realizowany w WebView.

Dodatkowo klasa `APConfig` posiada następujące metody aktualizujące: 

- `setCurrencies(currencies: [String])` przyjmująca listę obsługujących walut
- `setCountryCode(countryCode: String)` przyjmująca kod kraju
- `setRegulationsHidden(hidden: APExcluding?)` - przyjmuje model z typami grup płatności oraz typami kanałów płatności na których sekcja ragulaminów zostanie ukryta
- `setToken(token: String)` - aktualizuje token

{% hint style="warning" %}
Token transakcyjny ma ograniczony czas ważności, tym samym przed każdym użyciem metody z klasy `Autopay` zalecane jest pobranie z backendu aplikacji nowego tokenu transakcyjnego.
{% endhint %}

```Swift
    APConfig(
            token: String,
            serviceId: Int,
            acceptorId: Int,
            applePayMerchantId: String?,
            environment: APEnvironmentEnum,
            contextPath: String?,
            currencies: [String]?,
            countryCode: String?,
            defaultRegulationsCode: String? = nil,
            regulationsHidden: APExcluding? = nil,
            useWebBlik: Bool = false
    )
```

### Przygotowanie obiektu APGatewayBaseViewModelData

Obiekt niezbędny przy wykorzystywaniu widoku takiego jak `APGatewayListView` lub indywidualnych widoków płatności.

Wymagane:

- `config` — obiekt konfiguracyjny - [Przygotowanie obiektu APConfig.](#przygotowanie-obiektu-apconfig)
- `amount` — kwota transakcji bez opłaty konsumenckiej

Opcjonalne:

- `summary` — tekst w podsumowaniu płatności; jeśli null lub pusty, podsumowanie nie będzie widoczne, wykorzystywane również do podsumowania płatności ApplePay
- `orderId` — opcjonalny identyfikator transakcji, musi zawierać przynajmniej 1 a maksymalnie 32 znaki z zakresu "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-_", jeśli nie spełni tego kryterium, będzie wygenerowany automatycznie
- `customerEmail` — adres e-mail klienta
- `customerPhone` — numer telefonu klienta
- `customerFirstName` — imię klienta, umożliwia wstępne uzupełnienie imienia w formularzu płatności kartą.
- `customerLastName` — nazwisko klienta, umożliwia wstępne uzupełnienie nazwiska w formularzu płatności kartą.
- `blikContentHeaderTitle` — indywidualne tłumaczenie nagłówka przy płatności Blik. Domyślnie wykorzystywane jest tłumaczenie z SDK.
- `customParams` - tablica indywidualnych parametrów przekazywanych podczas rozpoczęcia transakcji
- `paymentViewCallback` - callback zwracający status płatności lub błąd w przypadku gdy płatność realizowana jest przez SDK
- `payTappedCallback` - callback zwracający dane niezbędne do realizacji płatności przez aplikację, wywoływany jest w momencie kliknięcia przycisku płatności.
- `customerFeeDidUpdatedCallback` — callback wywoływany w momencie zaktualizowania opłaty konsumenckiej.
- `tokenExpiredCallback` - callback wywoływany gdy SDK wykryje wygaśnięty token, zwraca obiekt błędu `APError`.

```Swift
    APGatewayBaseViewModelData(
            config: APConfig,
            amount: Double,
            orderId: String? = nil,
            summary: String?,
            customerEmail: String?,
            customerPhone: String?,
            customerFirstName: String? = nil,
       	  customerLastName: String? = nil,
            customParams: [String: String]? = nil,
            paymentViewCallback: APPPaymentViewCallback?,
            payTappedCallback: APPayTappedCallback?,
            customerFeeDidUpdatedCallback: APCustomerFeeDidUpdatedCallback?,
            tokenExpiredCallback: APTokenExpiredCallback?
        )
```

{% hint style="warning" %}
Jeśli token wygaśnie, należy zablokować interfejs użytkownika, pobrać nowy token, zaktualizować go w obiekcie configuracyjnym `APConfig` metodą `setToken(token: String)`, odblokować interfejs i pozwolić użytkownikowi na kontynuowanie płatności.
{% endhint %}

📌 Ważne: W zależnośći od tego czy zostanie przekazany `payTappedCallback` czy `paymentViewCallback` SDK realizuje różne scenariusze, jeśli planujesz przetwarzać płatność po stronie aplikacji nie przekazuj `paymentViewCallback` do modelu danych oraz adekwatnie jeśli chcesz aby SDK przeprowadziło pełny proces transakcji nie przekazuj `payTappedCallback`.

### Informacje ogólne

Poniżej przedstawiono podstawowe użycie **SDK Autopay** z wykorzystaniem udostępnionych widoków. Przykładową implementację można znaleźć w aplikacji demonstracyjnej [https://github.com/Autopay-S-A/autopay-sdk-pay-ios](https://github.com/Autopay-S-A/autopay-sdk-pay-ios/tree/main/DemoAutopaySdk).

Widoki:

- nie zawierają tła — należy je nadać nadrzędnemu widokowi,
- nie posiadają marginesów ani paddingów — należy dodać je samodzielnie.
- nie posiadają navigation bara

📌 **Zalecenie:** opakować widok w scrollowalny komponent, aby uniknąć zasłaniania widoku przez klawiaturę lub brak miejsca na ekranie urządzenia.

📌 **Ważne:**
W przypadku osadzenia dowolnego wiodku pochodzącego z SDK przy użyciu SwiftUI należy przekazać obiekt styli `APStyleManager` jako `enviromentObject`.

### Lista kanałów płatności

Za wyświetlanie rozbudowanego widoku listy kanałów płatności odpowiadają klasy `APGatewayListView` oraz `APGatewayListContainerView` w zależności, czy korzystasz w swojej aplikacji z `SwiftUI` czy `UIKit`. 
Widoki te obsługują pobieranie i wyświetlanie dostępnych grup oraz kanałów płatności. Po wyborze kanału płatności, SDK wykonuje zapytanie o kwotę opłaty konsumenckiej oraz o odpowiednie regulaminy. Wysokość opłaty konsumenckiej jest zależna od modelu biznesowego jaki został ustalony dla merchanta.

{% tabs %}
{% tab title="APGatewayListView / APGatewayListContainerView" %}
```SwiftUI
    APGatewayListView(
        data: APGatewayBaseViewModelData,
        showSingleItemGroup: Bool = false,
        excludedGateways: APExcluding? = nil,
        selectedGatewayHandler: @escaping (APGatewayItem?) -> Void
    ).environmentObject(APStyleManager)
```
{% endtab %}

{% tab title="APGatewayListView / APGatewayListContainerView" %}
```UIKit
    APGatewayListContainerView(
        data: APGatewayBaseViewModelData,
        showSingleItemGroup: Bool = false,
        styleManager: APStyleManager = .init(),
        excludedGateways: APExcluding? = nil,
        selectedGatewayHandler: @escaping (APGatewayItem?) -> Void,
        sizeChanged: @escaping (CGSize) -> Void
    )
```
{% endtab %}
{% endtabs %}

<figure><img src="../../.gitbook/assets/sdk/ios/00_gateway_list.jpg" alt="Lista form płatności" width="300"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/sdk/ios/00_gateway_list_expanded.jpg" alt="Lista form płatności rozwinięte" width="300"><figcaption></figcaption></figure>

Parametry widoku:

Wymagane:

- `data` — obiekt konfiguracyjny widoku - [Przygotowanie obiektu APGatewayBaseViewModelData.](#przygotowanie-obiektu-apgatewaybaseviewmodeldata)
- `selectedGatewayHandler` — callback zwracający informacje o wybranym kanale płatności oraz jego grupie, moze zostać wykorzystane do aktualizacji nagłówka w navigation bar

Opcjonalne:

- `styleManager` — W przypadku użycia **APGatewayListContainerView** manager styli domyślnie przyjmuje style zadeklarowane w SDK, w przypadku użycia przy pomocy SwiftUI konieczne jest przekazanie go jako `.enviromentObject(APStyleManager())`
- `excludedGateways` — lista wyłączonych grup oraz kanałów płatności (domyślnie wszystkie są włączone)
- `showSingleItemGroup` - przy wartości `true` wyświetla rozwijalną grupe niezależnie od tego czy jest tam tylko jeden kanał. Domyślna wartość `false` konwertuje jedno kanałową grupę bezpośrednio w kanał płatności.

📌 **Zalecenie:** opakować widok w scrollowalny komponent, aby uniknąć zasłaniania widoku przez klawiaturę lub brak miejsca na ekranie urządzenia.

### Podsumowanie płatności

<figure><img src="../../.gitbook/assets/sdk/ios/00_payment_summary_collapsed.png" alt="Podsumowanie płatności zwinięte" width="321"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/sdk/ios/00_payment_summary_expanded.png" alt="Podsumowanie płatności rozwinięte" width="322"><figcaption></figcaption></figure>

Jeśli `summary` zawiera wartość, widok wyświetli nagłówek z kwotą. Po rozwinięciu grupy kanałów, jeśli pobrane regulaminy dla kanału płatności posiadają parametr `serviceModel` o wartości `PAYER`, pobierana i dodawana jest kwota opłaty konsumenckiej, aktualizująca sumę.

**Wyjątek:**
Dla **Przelewu bankowego** opłata konsumencka i regulaminy ładowane są dopiero po wyborze banku.

### Regulaminy

<figure><img src="../../.gitbook/assets/sdk/ios/00_regulations_content.png" alt="Regulaminy" width="322"><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/sdk/ios/00_regulations_links.png" alt="Regulaminy - linki" width="322"><figcaption></figcaption></figure>

- SDK automatycznie pobiera i prezentuje użytkownikowi zestaw dokumentów regulaminowych odpowiednich dla wybranego kanału płatności.
- Wymagane regulaminy posiadają checkboxy - brak zgody blokuje transakcję
- Długie zgody można rozwinąć przyciskiem „Zobacz więcej”
- Możliwość wyświetlenia pełnych treści regulaminów (przycisk „Zapoznaj się z treścią”)

W celu ukrycia sekcji regulaminów przekazujemy odpowiednią wartość w polu `regulationsHidden` przy inicjalizacji obiektu konfiguracyjnego `APConfig` lub wywołujemy `setRegulationsHidden` na tym obiekcie. Podając typ kanału płatności lub grupy wyłączamy widoczność regulaminów na wybranym kanale płatności / całej grupie. Umożliwia to merchantowi wyświetlenie regulaminów w innym miejscu aplikacji.

### Grupy kanłów płatności

Wyświetlane są na podstawie danych z REST API, ale można je ograniczyć parametrem `excludedGateways`. Grupy z jednym kanałem płatności domyślnie konwertowane są bezpośrednio na kanał płatności (nie tworzy się rozwijalna grupa), zachowanie to można zmienić parametrem `showSingleItemGroup`.

{% hint style="warning" %}
SDK ustawia kolejność ich wyświetlania na podstawie pola `order` zwracanego przez REST API.
{% endhint %}

Każdy kanał w grupie po wybraniu zawiera przycisk „Zmień formę płatności”, prowadzący z powrotem do listy wszystkich grup. Widoki zawierają także regulaminy i przycisk rozpoczęcia transakcji (aktywny tylko po spełnieniu wszystkich warunków).

#### Płatności Blika

<figure><img src="../../.gitbook/assets/sdk/ios/00_gateway_blik.png" alt="Formularz płatności BLIK" width="300"><figcaption></figcaption></figure>

- Wymagane jest wprowadzenie 6-cyfrowego kodu BLIK. Wyjątkiem jest sytuacja, gdy włączona jest opcja useWebBlik — wtedy kod jest wprowadzany w WebView.
- Przycisk aktywuje się po wpisaniu ostatniej cyfry oraz po zaakcpetowaniu wymaganych regulaminów jeśli takie istnieją

#### Karta płatnicza / Płatność automatyczna

<figure><img src="../../.gitbook/assets/sdk/ios/00_gateway_card.png" alt="Formularz płatności kartą płatniczą" width="300"><figcaption></figcaption></figure>

- Nazwa zależy od konfiguracji: „Karta płatnicza” lub „Karta płatnicza - płatność automatyczna”
- Możliwa aktywacja płatności automatycznej przy pomocy przełącznika
- Wszystkie pola formularza są wymagane
- Wariant z OCR'em umożliwia skanowanie karty (kamera)
- Poprawne wypełnienie aktywuje przycisk płatności
- Formatka kartowa spełnia wymagania PCI DSS i gwarantuje, że żadne wrażliwe dane kartowe nie trafiają do backendu ani aplikacji Merchanta.
- Możliwość wstępnego uzupełnienia imienia i nazwiska klienta w polach formularza

Po poprawnym wypełnieniu formularza przycisk rozpoczynania płatności zmieni stan na aktywny.

#### Apple Pay

<figure><img src="../../.gitbook/assets/sdk/ios/00_gateway_apple_pay.png" alt="Formularz płatności Apple Pay" width="300"><figcaption></figcaption></figure>

- Wymagane `merchantId` w `APConfig` oraz włączone capability opisane w [1.5 Uprawnienia, capabilities i manifest prywatności](#id-1.5-uprawnienia-capabilities-i-manifest-prywatnosci)
- SDK samodzielnie wykrywa dostępność usługi
- Przycisk otwiera interfejs płatności Apple Pay

#### Pozostałe kanały płatności

Do wyświetlenia pozostałych form płatności wykorzystywany jest widok `APGenericGatewayView`. 

<figure><img src="../../.gitbook/assets/sdk/ios/00_gateway_generic.jpg" alt="Formularz pozostałych płatności" width="300"><figcaption></figcaption></figure>

### WebView / WebViewContainerView

SDK zawiera własną implementację `WKWebView` w postaci klasy `WebView` oraz `WebViewContainerView ` dla implementacji UIKIt

{% tabs %}
{% tab title="WebView / WebContainerView" %}
```SwiftUI
    WebView(
        url: URL,
        transactionCallback: (_ result: APResult?, _ error: APError?) -> Void
    )
```
{% endtab %}

{% tab title="WebView / WebContainerView" %}
```UIKit
    WebViewContainerView(
        url: URL,
        transactionCallback: (_ result: APResult?, _ error: APError?) -> Void
    )
```
{% endtab %}
{% endtabs %}

- `url` — URL który ma zostać otwarty w webView
- `transactionCallback` — callback zwracający status transakcji lub błąd. Callback może zwrócić zarówno status jak i bład w postaci nil ponieważ jest to wstępna informacja o statusie transakcji. Dla potwierdzenia rezultatu należy skorzystać z metody `getTransactionStatus(orderId: String)` z klasy `Autopay`

**Zalecane użycie**: do obsługi `redirectUrl` 

### Kompletny przykład poprawnie zintegrowanej biblioteki

1. Inicjalizacja niezbędnych danych do wyświetlania widoku w viewModelu:

{% tabs %}
{% tab title="Konfiguracja danych" %}
```SwiftUI
import AutopaySdk
import Combine
import SwiftUI

@MainActor
class PaymentContentViewModel: ObservableObject {
    @Published var redirectUrl: URL? = nil
    @Published var shouldShowPaymentStatus: Bool = false
    @Published var shouldShowWebView: Bool = false
    @Published var navigationTitle: LocalizedStringKey = "demo_list_title"
    @Published var styleManager: APStyleManager = APStyleManager()
    
    private var orderId: String?
    private var error: APError?
    private var subscriptions = Set<AnyCancellable>()

    init() {
        setupBinding()
    }
    
    var viewData: APGatewayBaseViewModelData {
        return APGatewayBaseViewModelData(
            config: SdkConfigManager.shared.config,
            amount: Double(SdkConfigManager.shared.param(for: .price).replacingOccurrences(of: ",", with: ".")) ?? 29.00,
            summary: SdkConfigManager.shared.param(for: .paymentSummary),
            customerEmail: SdkConfigManager.shared.param(for: .email),
            paymentViewCallback: { [weak self] result, error in
                self?.transactionCompleted(result: result, error: error)
            },
            tokenExpiredCallback: { error in
                // Display progress, refresh token, update it by using:
                // config.setToken(token: "new_token_here")
                // And let user use retry button or pay button
            }
        )
    }

    var paymentStatusViewModel: PaymentStatusViewModel? {
        if let error {
            return .init(orderId: nil, titleKey: error.message, imageName: APPaymentStatus.failure.imageName)
        }
        guard let orderId else {
            return nil
        }
        return .init(orderId: orderId)
    }

    func transactionCompleted(result: AutopaySdk.APTransaction?, error: APError?) {
        clearState()
        guard let result = result else {
            if let error {
                self.error = error
                shouldShowPaymentStatus = true
            }
            return
        }
        if let redirectUrl = result.redirectUrl, let url = URL(string: redirectUrl) {
            self.redirectUrl = url
        }

        orderId = result.orderId

        if redirectUrl == nil {
            shouldShowPaymentStatus = true
        }
    }

    func webViewCompleted(result _: APResult?, error: APError?) {
        redirectUrl = nil
        if let error {
            self.error = error
        }
        DispatchQueue.main.asyncAfter(deadline: .now() + 0.3) {
            self.shouldShowPaymentStatus = true
        }
    }

    func setSelectedPayment(_ gatewayItem: APGatewayItem?) {
        navigationTitle = gatewayItem?.group.title ?? "demo_list_title"
    }

    private func setupBinding() {
        $redirectUrl.sink { [weak self] url in
            self?.shouldShowWebView = url != nil
        }.store(in: &subscriptions)
    }

    func clearState() {
        orderId = nil
        redirectUrl = nil
        error = nil
    }
}
```
{% endtab %}

{% tab title="Konfiguracja danych" %}
```UIKit
import Foundation
import Combine
import AutopaySdk

@MainActor
final class PaymentContentViewModelUIKit {

    @Published var redirectUrl: URL? = nil
    @Published var shouldShowWebView: Bool = false
    @Published var shouldShowPaymentStatus: Bool = false
    @Published var navigationTitle: String = "demo_list_title"

    var orderId: String?
    var error: APError?

    var viewData: APGatewayBaseViewModelData {
        APGatewayBaseViewModelData(
            config: SdkConfigManager.shared.config,
            amount: Double(
                SdkConfigManager.shared.param(for: .price)
                    .replacingOccurrences(of: ",", with: ".")
            ) ?? 29.00,
            summary: SdkConfigManager.shared.param(for: .paymentSummary),
            customerEmail: SdkConfigManager.shared.param(for: .email),
            paymentViewCallback: { [weak self] result, error in
                self?.transactionCompleted(result: result, error: error)
            },
            tokenExpiredCallback: { error in
                // Display progress, refresh token, update it by using:
                // config.setToken(token: "new_token_here")
                // And let user use retry button or pay button
            }
        )
    }

    func webViewCompleted(result: APTransaction?, error: APError?) {
        if let error {
            self.error = error
        }
        self.shouldShowWebView = false
        self.redirectUrl = nil
        self.shouldShowPaymentStatus = true
    }

    func transactionCompleted(result: APTransaction?, error: APError?) {
        if let error {
            self.error = error
            self.shouldShowPaymentStatus = true
            self.shouldShowWebView = false
            self.redirectUrl = nil
            return
        }
        if let redirect = result?.redirectUrl, let url = URL(string: redirect) {
            self.redirectUrl = url
            self.shouldShowWebView = true
        } else {
            self.shouldShowPaymentStatus = true
            self.shouldShowWebView = false
            self.redirectUrl = nil
        }
    }

    func setSelectedPayment(_ gatewayItem: APGatewayItem?) {
        navigationTitle = gatewayItem?.group.title ?? "demo_list_title"
    }
}
```
{% endtab %}
{% endtabs %}

2. Konfiguracja widoku wraz z obsługą **redirectUrl** w **WebView**:

{% tabs %}
{% tab title="Konfiguracja widoku" %}
```SwiftUI
import AutopaySdk
import SwiftUI

struct PaymentContentView: View {
    @EnvironmentObject private var colorManager: ColorManager
    @StateObject private var viewModel: PaymentContentViewModel = .init()

    var body: some View {
        VStack {
            content
            webViewNavigationLink
        }
        .background(colorManager.neutralLightColor)
        .fullScreenCover(
            isPresented: $viewModel.shouldShowPaymentStatus,
            content: {
                if let viewModel = viewModel.paymentStatusViewModel {
                    PaymentStatusView(viewModel: viewModel, isPresented: $viewModel.shouldShowPaymentStatus) {
                        self.viewModel.redirectUrl = nil
                    }
                }
            }
        )
        .navigationTitle(viewModel.navigationTitle)
    }
    
    @ViewBuilder
    var content: some View {
        if #available(iOS 17.0, *) {
            ScrollView {
                paymentView
            }
            .contentMargins(.bottom, 48)
        } else {
            ScrollView {
                paymentView
            }
            .safeAreaInset(edge: .bottom) {
                Spacer()
                    .frame(height: 48)
            }
        }
    }
    
    var paymentView: some View {
        APGatewayListView(
            data: viewModel.viewData) { viewModel.setSelectedPayment($0) }
            .background(.white)
            .environmentObject(viewModel.styleManager)
    }
    
    var webViewNavigationLink: some View {
        NavigationLink(
            destination: webView,
            isActive: $viewModel.shouldShowWebView
        ) {}
            .accessibilityHidden(true)
    }

    var webView: some View {
        RedirectWebView(url: viewModel.redirectUrl) { result, error in
            viewModel.webViewCompleted(result: result, error: error)
        }
    }
}

struct RedirectWebView: View {
    @State var url: URL?
    var transactionCallback: (APResult?, APError?) -> Void

    var body: some View {
        Group {
            if let url {
                WebView(
                    url: url,
                    transactionCallback: transactionCallback
                )
                .navigationBarTitleDisplayMode(.inline)
            }
        }
    }
}

```
{% endtab %}

{% tab title="Konfiguracja widoku" %}
```UIKit
import UIKit
import Combine
import AutopaySdk

final class PaymentContentViewController: UIViewController {

    let viewModel = PaymentContentViewModelUIKit()
    private var gatewayContainerView: APGatewayListContainerView!
    private var gatewayHeightConstraint: NSLayoutConstraint!
    private var bag = Set<AnyCancellable>()

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .systemBackground
        gatewayContainerView = APGatewayListContainerView(
            data: viewModel.viewData,
            selectedGatewayHandler: { [weak self] group in
                self?.viewModel.setSelectedPayment(group)
            },
            sizeChanged: { [weak self] size in
                guard let self else { return }
                self.gatewayHeightConstraint.constant = size.height
                UIView.animate(withDuration: 0.25) {
                    self.view.layoutIfNeeded()
                }
            }
        )
        view.addSubview(gatewayContainerView)
        gatewayContainerView.translatesAutoresizingMaskIntoConstraints = false
        gatewayHeightConstraint = gatewayContainerView.heightAnchor.constraint(equalToConstant: 0)
        NSLayoutConstraint.activate([
            gatewayContainerView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
            gatewayContainerView.leadingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.leadingAnchor),
            gatewayContainerView.trailingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.trailingAnchor),
            gatewayHeightConstraint
        ])
        bindViewModel()

    }

    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)
        gatewayContainerView.attach(to: self)
    }

    private func bindViewModel() {
        viewModel.$navigationTitle
            .receive(on: RunLoop.main)
            .sink { [weak self] key in
                self?.title = NSLocalizedString(key, comment: "")
            }
            .store(in: &bag)

        viewModel.$redirectUrl
            .combineLatest(viewModel.$shouldShowWebView)
            .receive(on: RunLoop.main)
            .sink { [weak self] url, shouldShow in
                guard let self, shouldShow, let url else { return }
                self.openRedirect(url)
            }
            .store(in: &bag)

        viewModel.$shouldShowPaymentStatus
            .removeDuplicates()
            .receive(on: RunLoop.main)
            .sink { [weak self] show in
                guard let self, show else { return }
                self.presentPaymentStatus()
            }
            .store(in: &bag)
    }

    private func openRedirect(_ url: URL) {
        let redirectVC = RedirectWebViewController(
            url: url,
            transactionCallback: { [weak self] result, error in
                self?.viewModel.webViewCompleted(result: result as? APTransaction, error: error)
            }
        )
        navigationController?.pushViewController(redirectVC, animated: true)
    }

    private func presentPaymentStatus() {
        let alert = UIAlertController(
            title: "Status płatności",
            message: viewModel.error?.localizedDescription ?? "Zakończono",
            preferredStyle: .alert
        )
        alert.addAction(UIAlertAction(title: "OK", style: .default) { [weak self] _ in
            self?.viewModel.clearState()
        })
        present(alert, animated: true)
    }
}

public final class RedirectWebViewController: UIViewController {

    private let url: URL
    private let transactionCallback: APPWebViewCallback
    private var webContainer: WebViewContainerView!

    public init(url: URL, transactionCallback: @escaping APPWebViewCallback) {
        self.url = url
        self.transactionCallback = transactionCallback
        super.init(nibName: nil, bundle: nil)
    }

    required init?(coder: NSCoder) { nil }

    public override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .systemBackground

        webContainer = WebViewContainerView(
            url: url,
            transactionCallback: transactionCallback
        )

        view.addSubview(webContainer)
        webContainer.translatesAutoresizingMaskIntoConstraints = false
        NSLayoutConstraint.activate([
            webContainer.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
            webContainer.leadingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.leadingAnchor),
            webContainer.trailingAnchor.constraint(equalTo: view.safeAreaLayoutGuide.trailingAnchor),
            webContainer.bottomAnchor.constraint(equalTo: view.safeAreaLayoutGuide.bottomAnchor)
        ])
    }

    public override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)
        webContainer.attach(to: self)
    }
}
```
{% endtab %}
{% endtabs %}

## 3. Funkcjonalności zaawansowane

### Kontynuacja transakcji z linku

Oprócz startu transakcji bezpośrednio z aplikacji mobilnej, istnieje również możliwość kontynuacji transakcji na podstawie adresu **URL** otrzymanego z backendu aplikacji. W takim przypadku wykorzystywany jest widok `WebView` lub `WebViewContainerView` w przypadku UIKit, który posiada specjalnie przygotowane `WKWebView`.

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
Aplikacja za pośrednictwem SDK wyświetla listę z kanałami płatności, lub indywidalny kanał.
{% endstep %}

{% step %}
Aplikacja mobilna przesyła do backendu partnera dane transakcyjne (możliwe parametry: PaymentToken, AuthorizationCode, GatewayId, RegulationParams, WalletType), zwrócone przez natywny widok SDK po kliknięciu przez użytkownika przycisku "Zapłać".
{% endstep %}

{% step %}
Backend partnera wykonuje odpytanie o przedtransakcję do backendu Autopay, dla otrzymanych od aplikacji mobilnej parametrów transakcji.
{% endstep %}

{% step %}
W rezultacie żądania rozpoczęcia transakcji, backend partnera dostaje w zależności od kanału płatności:
* Link do kontynuacji transakcji (PBL, Fast Transfer, Google Pay, Aktywacja i płatność kartą)
* Wstępne informacje o statusie transakcji (Blik, Apple Pay)
{% endstep %}

{% step %}
Backend aplikacji przekazuje link do kontynuacji transakcji do aplikacji mobilnej jako odpowiedź na informację o potrzebie rozpoczęcia transakcji.
{% endstep %}

{% step %}
Aplikacja uruchamia link do kontynuacji transakcji poprzez załadowanie go do SDK.
{% endstep %}

{% step %}
Status transakcji zostaje przesłany do backendu partnera jako ITN (zob. [Powiadomienia ITN](../../bramka-platnosci-online/powiadomienia/itn.md)).
{% endstep %}
{% endstepper %}

```Swift
import AutopaySdk
import SwiftUI

struct TransactionView: View {
    ...
    var paymentView: some View {
        APGatewayListView(
            data: APGatewayBaseViewModelData(
                config: SdkConfigManager.shared.config,
                amount: Double(SdkConfigManager.shared.param(for: .price).replacingOccurrences(of: ",", with: ".")) ?? 29.00,
                summary: SdkConfigManager.shared.param(for: .paymentSummary),
                customerEmail: SdkConfigManager.shared.param(for: .email),
                payTappedCallback: { paymentGroup, gateway, transactionData in
                    viewModel.processTransacton(paymentGroup: paymentGroup, gateway: gateway, transactionData: transactionData)
                },
                tokenExpiredCallback: { error in
                    // Display progress, refresh token, update it by using:
                    // config.setToken(token: "new_token_here")
                    // And let user use retry button or pay button
               }
            )) { viewModel.setSelectedPayment($0) }
            .background(.white)
            .environmentObject(viewModel.styleManager)
    }
    ...
}

class TransactionViewModel: ObservableObject {
    ...
    func processTransaction(paymentGroup: APGatewayGroup, gateway: APGateway, transactionData: APTransactionData) {
        Task {
            do {
                let data = try await Autopay(config: SdkConfigManager.shared.config).startTransaction(transactionData: transactionData)
                transactionCompleted(result: data, error: nil)
            } catch {
                transactionCompleted(result: nil, error: error as? APError)
            }
        }
    }
    ...
}
```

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
Aplikacja uruchamia link do kontynuacji transakcji poprzez załadowanie go do SDK.
{% endstep %}

{% step %}
Status transakcji zostaje przesłany do backendu partnera jako ITN (zob. [Powiadomienia ITN](../../bramka-platnosci-online/powiadomienia/itn.md)).
{% endstep %}
{% endstepper %}

Aplikacja ma również możliwość samodzielnie odpytać o status transakcji poprzez wykorzystanie metody `getTransactionStatus()` z klasy `Autopay` (Otrzymany status jest równoznaczny z ITN’ami). Do tego celu potrzebuje `orderId` procesowanej transakcji (może go otrzymać wraz z linkiem do kontynuacji transakcji od swojego backendu).

```Swift
import AutopaySdk
import SwiftUI

struct TransactionView: View {
    @State var url: URL?
    @StateObject private var viewModel: TransactionViewModel = TransactionViewModel()
    
    var body: some View {
        Group {
            if let url = viewModel.url {
                WebView(url: url) { result, error in
                    if let result {
                        viewModel.checkStatus(result: result)
                    } else {
                        // handle error
                    }
                }
            }
        }
    }
}

class TransactionViewModel: ObservableObject {
    @Published var url: URL?
    private var orderId: String = "TestID"

    func checkStatus(result: APResult?) {
        Task {
            do {
                let status = try await Autopay(config: SdkConfigManager.shared.config).getTransactionStatus(orderId: orderId)
            } catch {
                // handle error
            }
        }
    }
}
```

### Aktywacja karty płatniczej

<figure><img src="../../.gitbook/assets/sdk/ios/00_gateway_card_activation.png" alt="Formularz aktywacji karty płatniczej" width="300"><figcaption></figcaption></figure>

{% tabs %}
{% tab title="APCardActivationGatewayView / APCardActivationGatewayContainerView" %}
```SwiftUI
    APCardActivationGatewayView(
        apConfig: APConfig,
        orderId: String? = nil,
        customParams: [String: String]? = nil,
        recurringAction: APCardActivationRecurringAction = .initWithoutPayment,
        customPayButtonTitle: String? = nil,
        customActivationFeeText: String? = nil,
        customerFirstName: String? = nil,
        customerLastName: String? = nil,
        payTappedCallback: APPayTappedCallback? = nil,
        paymentViewCallback: APPPaymentViewCallback? = nil,
        tokenExpiredCallback: APTokenExpiredCallback? = nil
    ).environmentObject(APStyleManager)
```
{% endtab %}

{% tab title="APCardActivationGatewayView / APCardActivationGatewayContainerView" %}
```UIKit
    APCardActivationGatewayContainerView(
        apConfig: APConfig,
        orderId: String? = nil,
        customParams: [String: String]? = nil,
        recurringAction: APCardActivationRecurringAction = .initWithoutPayment,
        customPayButtonTitle: String? = nil,
        customActivationFeeText: String? = nil,
        customerFirstName: String? = nil,
        customerLastName: String? = nil,
        styleManager: APStyleManager = .init(),
        payTappedCallback: APPayTappedCallback? = nil,
        paymentViewCallback: APPPaymentViewCallback? = nil,
        tokenExpiredCallback: APTokenExpiredCallback? = nil,
        sizeChanged: @escaping (CGSize) -> Void
    )
```
{% endtab %}
{% endtabs %}

**SDK** udostępnia widok pozwalający na dokonanie aktywacji karty płatniczej. Występuje tutaj zarówno wersja dla SwiftUI **APCardActivationGatewayView**, jak i implementacja dla aplikacji wykorzystujących widoki UIKit **APCardActivationGatewayContainerView**.

📌 **Zalecenie:** opakować widok w scrollowalny komponent, aby uniknąć zasłaniania widoku przez klawiaturę lub brak miejsca na ekranie urządzenia.

- Wszystkie pola formularza są obowiązkowe.
- Niepoprawne uzupełnienie skutkuje pokazaniem błędu przy danym polu.
- Jeśli używany wariant SDK zawiera OCR – pojawi się ikona aparatu umożliwiająca odczyt danych karty.
- Po poprawnym wypełnieniu formularza, przycisk aktywacji staje się aktywny.
- Sposób inicjacji płatności rekurencyjnych można określić za pomocą parametru `recurringAction` typu `APCardActivationRecurringAction`. Domyślnie aktywacja karty odbywa się bez pobierania opłaty (`initWithoutPayment`).
- Opcjonalny parametr `customPayButtonTitle` pozwala zastąpić domyślny tekst przycisku aktywacji.
- Opcjonalny parametr `customActivationFeeText` pozwala zastąpić domyślną informację o opłacie aktywacyjnej. Własny tekst jest używany niezależnie od wartości `recurringAction`.
- Opcjonalne parametry `customerFirstName` i `customerLastName` umożliwiają wstępne uzupełnienie imienia i nazwiska w formularzu.

📌 Ważne: W zależnośći od tego czy zostanie przekazany `payTappedCallback` czy `paymentViewCallback` SDK realizuje różne scenariusze, jeśli planujesz przetwarzać transakcje po stronie aplikacji nie przekazuj `paymentViewCallback` do modelu danych oraz adekwatnie jeśli chcesz aby SDK przeprowadziło pełny proces transakcji nie przekazuj `payTappedCallback`.

### Samodzielna komunikacja z serwisem Autopay

**SDK** udostępnia szereg metod pozwalających na samodzielną obsługę płatności z serwisem **Autopay**. Tak samo jak w przypadku korzystania z dedykowanych widoków, na początku trzeba przygotować obiekt konfiguracyjny `APConfig` a następnie przekazać go podczas inicjalizacji klasy `Autopay`.

```Swift
    Autopay(
        config: APConfig
    )
```

Wszystkie metody dostępne są z obiektu *Autopay*.

#### Pobieranie listy kanałów płatności

Swift

`func getGatewayList() async throws -> APGatewayList` 

Wywołanie tej metody zwraca w rezultacie listę dostępnych kanałów płatności oraz grup w podanej konfiguracji. Najistotniejszym elementem w dalszej komunikacji z serwisem **Autopay** będzie parametr **APGateway**.*gatewayId*, który posłuży do rozpoczynania transakcji, a także pozwala na pobranie regulaminów i opłaty konsumenckiej dla danego kanału płatności.

📌 Ważne: Zwracane kanały nie są filtrowane ani sortowane, zalecane jest odfiltrować kanały niezgodne dla danej waluty, kwoty i kanały niekatywne oraz posortować zgodnie z polem `order`.

#### Pobieranie pogrupowanej listy kanałów płatności

Swift

`func getGroupedGatewayList() async throws -> [APGroupedGatewayItem]` 

Wywołanie tej metody zwraca w rezultacie listę dostępnych kanałów płatności oraz grup w podanej konfiguracji. Zwracana jest lista obiektów w pogrupowanej strukturze grupa i kanały płatności do niej przynależne. Zakres danych zwracanych w tej metodzie jest taki sam jak w przypadku metody `getGatewayList() -> APGatewayList`.

📌 Ważne: Zwracane kanały są posortowoane po polu `order` zarówno grupy jak i kanały płatności znajdujące się pod nią, ale nie są wykonywane żadne operacje filtrowania, zalecane jest odfiltrować kanały niezgodne dla danej waluty i kwoty oraz kanały nieaktywne.

#### Pobieranie regulaminów

Swift

`func getRegulations(gatewayId: Int) async throws -> APRegulations`

Wywołanie tej metody zwraca listę regulaminów dla wybranego kanału płatności na podstawie jego identyfikatora. Pobieranie regulaminów nie jest wymagane, ale zalecane, ze względu na możliwą wymagalność ich akceptacji, która będzie musiała być przekazana jako parametry w obiekcie przekazywanym do metody rozpoczynającej transakcję w serwisie **Autopay**.

#### Pobieranie opłaty konsumenckiej

Swift

`func getCustomerFee(gatewayId: Int, amount: Double) async throws -> APCustomerFee`

Opcjonalna metoda zwracająca informację o wymaganej opłacie konsumenckiej i jej odbiorcy. Opłata konsumencka zależna jest od identyfikatora wybranego kanału płatności oraz kwoty transakcji. Nie jest to wymagane w celu rozpoczęcia transakcji, jednak informacja o tej opłacie pojawi się na stronie z adresu przekierowania z obiektu transakcji. 

#### Rozpoczynanie transakcji

Swift

`func startTransaction(transactionData: APTransactionData) async throws -> APTransaction`

Kluczowa metoda rozpoczynająca transakcję w serwisie **Autopay**. Na podstawie obiektu *transactionData* tworzony jest request pozwalający na dokonanie transakcji. 
Jedynym wymaganym parametrem tej klasy jest kwota *amount*, a brak uzupełnienia parametru takiego jak *gatewayId*, będzie skutkować adresem przekierowania, na którym będzie możliwość wyboru kanału płatności.
Dodatkowo istnieje opcjonalny parametr orderId jest to identyfikator transakcji, musi on zawierać przynajmniej 1 a maksymalnie 32 znaki z zakresu "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-_", jeśli nie spełni tego kryterium lub nie jest podany, będzie wygenerowany automatycznie przez SDK.

Istnieje kilka kluczowych metod, które aktualizują parametry obiektu, niektóre z nich są wymagane dla poszczególnych kanałów płatności:

**Funkcje ogólne**

- `func setCustomerEmail(_ customerEmail: String)` - adres email klienta
- `func setCustomerPhone(_ customerPhone: String)` - numer telefonu klienta
- `func setGatewayId(_ gatewayId: String)` - id kanału płatności (domyślnie 0)
- `func setProductList(_ products: APProductList)` - lista produktów
- `func setRegulations(regulations: [APRegulations])` - przekazywanie listy regulaminów ze stanami akceptacji
- `func addParam(value: String, key: String)` - dodwanie parametrów reqestu na podstawie dostępnych w `APRequestDataParamKey` lub customowych

**Apple Pay**

- `func setApplePayPaymentToken(_ paymentToken: PKPaymentToken)` - token transakcji Apple Pay otrzymany z PassKit

**Blik**

- `func setBlikCode(_ blikCode: String)` - kod BLIK

**Płatność kartą**

- `func setRecurringAction(_ recurringAction: APRecurringActionEnum)` 

Dla płatności kartą z płatnością automatyczną należy dodać **recurringAction** - `initWithPayment`

Dla aktywacji karty płatniczej należy ustawić **recurringAction** na `initWithoutPayment` (aktywacja bez płatności) lub `initWithRefund` (aktywacja z pobraniem wpłaty, która następnie zostanie zwrócona klientowi).

W rezutacie do wykonanej transakcji otrzymamy obiekt **APTransaction** - można go obsłużyć otwierając url *redirectUrl* w dedykowanym widoku *WebView*. Brak takiego zwracanego parametru lub jego pusta wartość, oznacza, że w dalszym kroku można sprawdzić status transakcji na podstawie parametru *orderId*.

****

#### Sprawdzanie statusu transakcji

Swift

`func getTransactionStatus(orderId: String) async throws -> APTransactionStatus`

Metoda pozwala na sprawdzenie statusu transakcji na podstawie jej identyfikatora - orderId, otrzymanego przy rozpoczynaniu transakcji jako parametr **APTransaction**.*orderId*. Zwracany obiekt `APTransactionStatus` określa status transakcji dla danego *orderId*.

### Indywidualne kanały płatności

**Autopay SDK** umożliwia użycia dedykowanych kanałów płatności, zamiast pełnej listy z grupami kanałów. Dla każdego kanału dostępne są oddzielne komponenty.

| **Kanał płatności** | **SwiftUI** | **UIKit** |
|---|---|---|
| BLIK | APBlikGatewayView | APBlikPaymentContainerView |
| Karty | APCardGatewayView | APCardGatewayContainerView |
| Apple Pay | APApplePayGatewayView | APApplePayGatewayContainerView |
| Pozostałe kanały | APGenericGatewayView | APGenericGatewayContainerView |

Wszystkie komponenty należy zainicjalizować przy pomocy obiektu `APGatewayBaseViewModelData`. 

W przypadku `APGenericGatewayView / APGenericGatewayContainerView` dodatkowym wymaganym parametrem jest `gatewayType: APGatewayType` określający typ kanału. 

{% hint style="warning" %}
Natywne kanały płatności (Apple Pay, BLIK, Pałatność kartą) nie są obsługiwane przez ten widok i zostaną automatycznie przekierowane do przepływu WebView.
{% endhint %}

📌 **Ważne:**
W przypadku osadzenia dowolnego wiodku pochodzącego z SDK przy użyciu SwiftUI należy przekazać obiekt styli `APStyleManager` jako `enviromentObject`.

Przykładowa implementacja dla BLIK jako indywidualny kanał płatności:

{% tabs %}
{% tab title="APBlikGatewayView / APBlikGatewayContainerView" %}
```SwiftUI
        APBlikGatewayView(
            data: APGatewayBaseViewModelData(
                config: APConfig,
                amount: Double,
                orderId: String?,
                summary: String?,
                customerEmail: String?,
                customerPhone: String?,
                customParams: [String: String]?,
                paymentViewCallback: APPPaymentViewCallback?,
                payTappedCallback: APPayTappedCallback?,
                customerFeeDidUpdatedCallback: APCustomerFeeDidUpdatedCallback?,
                tokenExpiredCallback: APTokenExpiredCallback?
            )
        ).environmentObject(APStyleManager)
```
{% endtab %}

{% tab title="APBlikGatewayView / APBlikGatewayContainerView" %}
```UIKit
        APBlikGatewayContainerView(
            data: APGatewayBaseViewModelData(
                config: APConfig,
                amount: Double,
                orderId: String?,
                summary: String?,
                customerEmail: String?,
                customerPhone: String?,
                customParams: [String: String]?,
                paymentViewCallback: APPPaymentViewCallback?,
                payTappedCallback: APPayTappedCallback?,
                customerFeeDidUpdatedCallback: APCustomerFeeDidUpdatedCallback?,
                tokenExpiredCallback: APTokenExpiredCallback?
            ),
            styleManager: APStyleManager = .init(),
            sizeChanged: @escaping (CGSize) -> Void
        )
```
{% endtab %}
{% endtabs %}

### Indywidualny widok grupy

**Autopay SDK** umożliwia użycia dedykowanego ekranu `APGenericGroupView / APGenericGroupContainerView` dla całej grupy kanałów płatności, zamiast pełnej listy z wszystkimi grupami lub indywidualnym kanałem płatności. Można wykorzystać ten ekarn w przypadku wyświetlenia listy banków.

Komponenty należy zainicjalizować przy pomocy obiektu `APGatewayBaseViewModelData` oraz przekazując typ oczekiwanej grupy `groupType: APGatewayGroupType`. Jeśli zachodzi potrzeba wykluczenia jakiegoś kanału płatności należy w polu `excludedGateways` przekazać odpowiedni typ gateway.

{% hint style="warning" %}
Natywne kanały płatności (Apple Pay, BLIK, Pałatność kartą) nie są obsługiwane przez ten widok i zostaną automatycznie przekierowane do przepływu WebView.
{% endhint %}

📌 **Ważne:**
W przypadku osadzenia dowolnego wiodku pochodzącego z SDK przy użyciu SwiftUI należy przekazać obiekt styli `APStyleManager` jako `enviromentObject`.

<figure><img src="../../.gitbook/assets/sdk/ios/00_generic_group.png" alt="Widok generyczny grupy" width="300"><figcaption></figcaption></figure>

Przykładowa implementacja dla grupy kanałów płatności typu wallet:

{% tabs %}
{% tab title="APGenericGroupView / APGenericGroupContainerView" %}
```SwiftUI
        APGenericGroupView(
            groupType: APGatewayGroupType,
            excludedGateways: APExcluding? = nil,
            data: APGatewayBaseViewModelData(
                config: APConfig,
                amount: Double,
                orderId: String?,
                summary: String?,
                customerEmail: String?,
                customerPhone: String?,
                customerFirstName: String? = nil,
                customerLastName: String? = nil,
                customParams: [String: String]?,
                paymentViewCallback: APPPaymentViewCallback?,
                payTappedCallback: APPayTappedCallback?,
                customerFeeDidUpdatedCallback: APCustomerFeeDidUpdatedCallback?,
                tokenExpiredCallback: APTokenExpiredCallback?
            )
        ).environmentObject(APStyleManager)
```
{% endtab %}

{% tab title="APGenericGroupView / APGenericGroupContainerView" %}
```UIKit
        APGenericGroupContainerView(
            groupType: APGatewayGroupType,
            excludedGateways: APExcluding? = nil,
            data: APGatewayBaseViewModelData(
                config: APConfig,
                amount: Double,
                orderId: String?,
                summary: String?,
                customerEmail: String?,
                customerPhone: String?,
                customerFirstName: String? = nil,
        		   customerLastName: String? = nil,
                customParams: [String: String]?,
                paymentViewCallback: APPPaymentViewCallback?,
                payTappedCallback: APPayTappedCallback?,
                customerFeeDidUpdatedCallback: APCustomerFeeDidUpdatedCallback?,
                tokenExpiredCallback: APTokenExpiredCallback?
            ),
            styleManager: APStyleManager = .init(),
            sizeChanged: @escaping (CGSize) -> Void
        )
```
{% endtab %}
{% endtabs %}

## 4. Personalizacja widoków

### Manager styli

**SDK** umożliwa szereg globalnych personalizacji widoków, które udostępnia. Służy do tego metoda **APStyleManager** przekazywany jako `enviromentObject` w przypadku implementacji SwiftUI oraz atrybut `styleManager: APStyleManager` w inicjalizatorach w przypadku implementacji UIKit. Obiekt ten zawiera style domyślne oraz kolorystykę przedstawioną w aplikacji demonstracyjnej, tak by użytkownik mógł podmienić tylko to czego potrzebuje.

{% tabs %}
{% tab title="APStyleManager" %}
```SwiftUI
import AutopaySdk
import SwiftUI

class PaymentViewModel: ObservableObject {
    
    lazy var styleManager: APStyleManager = {
        let styleManager = APStyleManager()
        styleManager.typography.labelLargeFont = .systemFont(ofSize: 12)
        styleManager.primaryButtonStyle.containerColor = APColor(light: .blue, dark: .yellow)
        return styleManager
    }()
    
    lazy var config: APGatewayBaseViewModelData = {
        return APGatewayBaseViewModelData(
            config: SdkConfigManager.shared.config,
            amount: 20.00,
            summary: "Test",
            customerEmail: "test@email.com",
            customerPhone: "+48555555555") { result, error in
                // process result
            } customerFeeDidUpdatedCallback: { customerFee in
                // process update customerFee
            }

    }()
}

struct PaymentView: View {
    
    @StateObject private var viewModel: PaymentViewModel = .init()
    
    var body: some View {
        APGatewayListView(
            data: viewModel.config,
            excludedGateways: APExcluding(gateways: [.applePay])) { gateway in
                // did select gateway
            }
            .background(.white)
            .environmentObject(viewModel.styleManager)
    }
}
```
{% endtab %}

{% tab title="APStyleManager" %}
```UIKit
import AutopaySdk
import UIKit

class PaymentViewModel {
    
    lazy var styleManager: APStyleManager = {
        let styleManager = APStyleManager()
        styleManager.typography.labelLargeFont = .systemFont(ofSize: 12)
        styleManager.primaryButtonStyle.containerColor = APColor(light: .blue, dark: .yellow)
        return styleManager
    }()
    
    lazy var config: APGatewayBaseViewModelData = {
        return APGatewayBaseViewModelData(
            config: SdkConfigManager.shared.config,
            amount: 20.00,
            summary: "Test",
            customerEmail: "test@email.com",
            customerPhone: "+48555555555") { result, error in
                // process result
            } customerFeeDidUpdatedCallback: { customerFee in
                // process update customerFee
            }

    }()
}

class PaymentViewController: UIViewController {
    
    private var viewModel: PaymentViewModel = .init()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        setupPaymentView()
    }
    
    private func setupPaymentView() {
        let gatewayListView = APGatewayListContainerView(
            data: viewModel.config,
            styleManager: viewModel.styleManager,
            excludedGateways: APExcluding(gateways: [.applePay])) { gateway in
                // did select gateway
            }
        view.addSubview(gatewayListView)
        NSLayoutConstraint.activate([
            gatewayListView.leadingAnchor.constraint(equalTo: view.leadingAnchor, constant: 16),
            gatewayListView.trailingAnchor.constraint(equalTo: view.trailingAnchor, constant: -16),
            gatewayListView.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor, constant: 16)
        ])
        
        gatewayListView.attach(to: self)

    }
}
```
{% endtab %}
{% endtabs %}

Klasa ta zawiera zestaw klas grupujących personalizację odpowiednich widoków oraz kilka ogólnych parametrów. W przypadku ustawiania kolorów dla danych elementów korzystamy z klasy **APColor** przyjmującą 2 parametry: `light` - wymagany kolor dla trybu jasnego, a także `dark` będący kolorem używanym w trakcie korzystania z ciemnego trybu w systemie. Kolor dla trybu ciemnego jest opcjonalny, jeśli nie zostanie podany, brana jest wartość koloru dla trybu jasnego. W przypadku styli tekstów korzystamy z klasy **APTextStyle** przyjmującej 2 parametry `font` - czcionka oraz `color` - klasa **APColor** określająca kolor tekstu.

W klasie **APStyleManager** możemy dostarczyć personalizację poszczególnych elementów:

- typography - zestaw czcionek oraz domyślnym kolorem tekstu.
    - labelSmallFont - rozmiar 12, standardowa (400)
    - labelMediumFont - rozmiar 14, standardowa (400)
    - labelLargeFont - rozmiar 16, standardowa (400)
    - labelXLargeFont - rozmiar 18, standardowa (400)
    - labelSmallBoldFont - rozmiar 12, pogrubiona (500)
    - defaultTextColor - domyślny kolor tekstu
- primaryButtonStyle - zestaw parametrów stylizujacych przycisk główny (wypełniony) w SDK, używany w większości ekranów np. jako przycisk płatności lub innej głównej akcji. 
    - containerColor - kolor wypełnienia przycisku
    - inactiveContainerColor - kolor wypełnienia przycisku w stanie zablokowanym
    - textStyle - czcionka i kolor treści przycisku (czcionka w rozmiarze 18, waga standardowa (400))
    - textInactiveStyle - czcionka i kolor treści przycisku w stanie zablokowanym (czcionka w rozmiarze 18, waga standardowa (400))
    - borderColor - kolor obramowania przycisku
    - inactiveBorderColor - kolor obramowania przycisku w stanie zablokowanym
    - borderWidth - grubość obramowania
    - radius - promień zaokąglenia przycisku
    - minHeight - minimalna wysokość przycisku
- secondaryButtonStyle - zestaw parametrów stylizujacych przycisk dodatkowy (obramowany) w SDK, użwany w dialogu z odnośnikami do Regulaminów, dialogu przewalutowania
    - containerColor - kolor wypełnienia przycisku
    - inactiveContainerColor - kolor wypełnienia przycisku w stanie zablokowanym
    - textStyle - czcionka i kolor treści przycisku (czcionka w rozmiarze 18, waga standardowa (400))
    - textInactiveStyle - czcionka i kolor treści przycisku w stanie zablokowanym (czcionka w rozmiarze 18, waga standardowa (400))
    - borderColor - kolor obramowania przycisku
    - inactiveBorderColor - kolor obramowania przycisku w stanie zablokowanym
    - borderWidth - grubość obramowania
    - radius - promień zaokąglenia przycisku
    - minHeight - minimalna wysokość przycisku
- tertiaryButtonStyle - zestaw parametrów stylizujacych przycisk pomocniczny (obramowany) w SDK, używany w sekcji regulaminów
    - containerColor - kolor wypełnienia przycisku
    - inactiveContainerColor - kolor wypełnienia przycisku w stanie zablokowanym
    - textStyle - czcionka i kolor treści przycisku (czcionka w rozmiarze 12, waga standardowa (400))
    - textInactiveStyle - czcionka i kolor treści przycisku w stanie zablokowanym (czcionka w rozmiarze 12, waga standardowa (400))
    - borderColor - kolor obramowania przycisku
    - inactiveBorderColor - kolor obramowania przycisku w stanie zablokowanym
    - borderWidth - grubość obramowania
    - radius - promień zaokąglenia przycisku
    - minHeight - minimalna wysokość przycisku
- genericGroupGridStyle - zestaw parametrów stylizujacych siatkę kanałów płatności na generycznym ekranie grupy
    - columns - liczba kolumn w siatce kanałów płatności
    - cellHeight - wysokość komórki z ikoną kanału płatności
    - radius - promień załamania obramowania komórki
    - backgroundColor - kolor wypełnienia komórki wewnątrz obramowania
    - checkedBorderColor - kolor obramowania zaznaczonej komórki
    - uncheckedBorderColor - kolor obramowania komórki gdy nie jest zaznaczony
    - inactiveBorderColor - kolor obramowania komórki w stanie nieaktywnym
- checkboxStyle - zestaw parametrów stylizujacych widoki typu checkbox
    - checkedColor - kolor wypełnienia zaznaczonego checkboxa
    - uncheckedColor - kolor obramowania w stanie domyślnym niezaznaczonym
    - errorColor - kolor obramowania w przpadku błędu spowodowanego niezaznaczeniem checkboxa
- dccPaymentFormStyle - zestaw parametrów stylizujących okno z formularzem przewalutowania przy płatności kartą
    - selectedBorderColor - kolor obramowania etykiety zaznaczonej waluty
    - unselectedBorderColor - kolor obramowania etykiety niezaznaczonej waluty
    - cellRadius - promień załamania obrammowania etykiety z walutą
    - cellBackgroundColor - kolor wypełnienia etykiety z walutą wewnątrz obramowania
- dialogStyle - zestaw parametrów stylizujących wyświetlane okna w SDK
    - dialogRadius - zaokrąglenie okna
    - dialogBackgroundColor - kolor okna
- loaderStyle - zestaw parametrów stylizujących widoki ładowania danych
    - color - kolor loadera
    - size - rozmiar loadera
- paymentListTileStyle - zestaw parametrów stylizujących rozwijalny przycisk grupy oraz kanału płatności na liście.
    - containerColor - kolor wypełnienia przycisku
    - containerInactiveColor - kolor wypełnienia przycisku w stanie zablokowanym
    - borderColor - kolor obramowania przycisku
    - inactiveBorderColor - kolor obramowania przycisku w stanie zablokowanym
    - borderWidth - grubość obramowania
    - borderInactiveWidth - grubość obramowania w stanie zablokowanym
    - leadingIconColor - kolor ikon na przycisku po lewej - tylko w przypadku ikon jednokolorowych, ikony wielokolorowe pozostają w kolorystyce odpowiadającej ich markom
    - trailingIconColor - kolor ikon na przycisku po prawej
    - titleStyle - czcionka i kolor treści przycisku (czcionka w rozmiarze 16, waga standardowa (400))
    - titleInactiveStyle - czcionka i kolor treści przycisku w stanie zablokowanym (czcionka w rozmiarze 16, waga standardowa (400))
    - subtitleStyle - czcionka i kolor opisu grypy po rozwinięciu (czcionka w rozmiarze 14, waga standardowa (400))
    - expandedCornerRadius - promień zaokąglenia przycisku w stanie rozwiniętym
    - collapsedCornerRadius - promień zaokąglenia przycisku w stanie zwiniętym
    - minCollapsedHeight - minimalna wysokość przycisku w stanie zwiniętym
    - dividerColor - kolor separatora pomiędzy elementem grupy a kanałami płatności
    - dividerHeight - wysokść separatora pomiędzy elementem grupy a kanałami płatności
    - itemGridStyle - zestaw parametrów siatki kanałów płatności po rozwinięciu grupy
    	- columns - ilość wyświetlanych kolumn
    	- cellHeight - wysokość komórki z kanałem płatności
    	- cornerRadius - promień zaokąglenia komórki z kanałem płatności
    	- backgroundColor - kolor tła komórki z kanałem płatności
    	- borderColor - kolor obramowania komórki z kanałem płatności
    	- borderInactiveColor - kolor obramowania komórki z kanałem płatności w stanie nieaktywnym
    	- borderWidth grubość obramowania komórki z kanałem płatności
- paymentMethodTitleStyle - zestaw parametrów stylizujących tytuł kanału płatności, po wybraniu danej formy i rozwinięciu jej szczegółów
    - backgroundColor - kolor tła
    - iconColor - kolor ikon na przycisku - tylko w przypadku Karty płatniczej oraz Przelewów bankowych, pozostałe przyciski mają ikony wielokolorowe odpowiadające ich markom
    - textStyle - kolor i styl tekstu elementu (czcionka w rozmiarze 16, waga standardowa (400))
    - radius - promień załamania tła
- radioButtonStyle - zestaw parametrów stylizujacych widoki typu radio button
    - checkedColor - kolor w stanie zaznaczonym
    - uncheckedColor - kolor w stanie odznaczonym
- switchStyle - zestaw parametrów stylizujacych widoki typu switch
    - checkedThumbColor - kolor przełącznika w stanie zaznaczonym
    - uncheckedThumbColor - kolor przełącznika w stanie niezaznaczonym
    - checkedTrackColor - kolor tła w stanie zaznaczonym
    - uncheckedTrackColor - kolor tła w stanie niezaznaczonym
    - checkedBorderColor - kolor obramowania w stanie zaznaczonym
    - uncheckedBorderColor - kolor obramowania w stanie niezaznaczonym
- paymentSummaryStyle - zestaw parametrów stylizujących etykietę z podsumowaniem płatności
    - backgroundColor - kolor tła etykiety
    - borderColor - kolor obramowania etykiety
    - borderWidth - grubość obramowania etykiety
    - dividerColor - kolor separatora w etykiecie
    - dividerHeight - grubość separatora w etykiecie
    - radius - promień załamania obramowania etykiety
- textInputStyle - zestaw parametrów stylizujacych widoki wprowadzania danych tekstowych
    - inputTextStyle - kolor i czcionka tekstu wprowadzanego (czcionka w rozmiarze 16, waga standardowa (400))
    - labelTextStyle - kolor i styl tekstu etykiety nad widokiem (czcionka w rozmiarze 14, waga standardowa (400))
    - errorTextStyle - kolor i styl tekstu błędu pod widokiem (czcionka w rozmiarze 14, waga standardowa (400))
    - borderInactiveColor - kolor obramowania w stanie domyślnym
    - borderActiveColor - kolor obramowania w stanie zaznaczonym
    - borderErrorColor - kolor obramowania w przypadku błędu w formularzu
    - backgroundColor - kolor tła wewnatrz obramowania
    - trailingIconsColor - kolor ikon dodatkowych
    - radius - promień załamania obramowania
    - strokeWidth - grubość obramowania
    - spaceBetweenInputs - odległość między polami w formularzu
- errorColor - kolor błędów
- footerIconsColor - kolor ikon partnerów wystepujący na dole listy kanałów płatności

Dodatkowo jako developer możesz zmienić wartość nagłówka na płatności typu BLIK przekazując odpowiednie tłumaczenie do obiektu *APGatewayBaseViewModelData*: **blikContentHeaderTitle**.

### Przykładowe personalizacje 

##### Typografia

Przykład zmiany czcionek na inną wagę oraz rozmiar, wraz ze zmianą koloru czcionki

```Swift
    let styleManager = APStyleManager()
    styleManager.typography.labelSmallFont = .systemFont(ofSize: 10, weight: .light)
    styleManager.typography.labelMediumFont = .systemFont(ofSize: 13, weight: .light)
    styleManager.typography.labelLargeFont = .systemFont(ofSize: 15, weight: .light)
    styleManager.typography.labelXLargeFont = .systemFont(ofSize: 20, weight: .light)
    styleManager.typography.labelSmallBoldFont = .systemFont(ofSize: 10, weight: .heavy)
    styleManager.typography.defaultTextColor = APColor(light: .brown, dark: .yellow)
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_font.png" alt="Style typografia" width="300"><figcaption></figcaption></figure>

##### Przycisk główny

Przykład zmiany parametrów głównego przycisku.

```Swift
    let styleManager = APStyleManager()
    styleManager.primaryButtonStyle.containerColor = APColor(light: .orange)
    styleManager.primaryButtonStyle.containerInactiveColor = APColor(light: .orange.opacity(0.4))
    styleManager.primaryButtonStyle.borderColor = APColor(light: .blue)
    styleManager.primaryButtonStyle.borderInactiveColor = APColor(light: .blue.opacity(0.4))
    styleManager.primaryButtonStyle.borderWidth = 1
    styleManager.primaryButtonStyle.cornerRadius = 15
    styleManager.primaryButtonStyle.textStyle = APTextStyle(
        font: .systemFont(ofSize: 20, weight: .heavy),
        color: APColor(light: .gray)
    )
    styleManager.primaryButtonStyle.textInactiveStyle = APTextStyle(
        font: .systemFont(ofSize: 20, weight: .heavy),
        color: APColor(light: .gray.opacity(0.4))
    )
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_button_1.png" alt="Style przycisk główny" width="310"><figcaption></figcaption></figure>

##### Przycisk dodatkowy

Przykład zmiany parametrów dodatkowego przycisku.

```Swift
    let styleManager = APStyleManager()
    styleManager.secondaryButtonStyle.containerColor = APColor(light: .gray)
    styleManager.secondaryButtonStyle.containerInactiveColor = APColor(light: .gray.opacity(0.4))
    styleManager.secondaryButtonStyle.borderColor = APColor(light: .orange)
    styleManager.secondaryButtonStyle.borderInactiveColor = APColor(light: .orange.opacity(0.4))
    styleManager.secondaryButtonStyle.cornerRadius = 15
    styleManager.secondaryButtonStyle.textStyle = APTextStyle(
        font: .systemFont(ofSize: 20, weight: .heavy),
        color: APColor(light: .orange)
    )
    styleManager.secondaryButtonStyle.textInactiveStyle = APTextStyle(
        font: .systemFont(ofSize: 20, weight: .heavy),
        color: APColor(light: .orange.opacity(0.4))
    )
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_button_2.png" alt="Style przycisk dodatkowy" width="286"><figcaption></figcaption></figure>

##### Przycisk pomocniczy

Przykład zmiany parametrów pomocniczego przycisku.

```Swift
    let styleManager = APStyleManager()
    styleManager.tertiaryButtonStyle.containerColor = APColor(light: .gray)
    styleManager.tertiaryButtonStyle.containerInactiveColor = APColor(light: .gray.opacity(0.4))
    styleManager.tertiaryButtonStyle.borderColor = APColor(light: .orange)
    styleManager.tertiaryButtonStyle.borderInactiveColor = APColor(light: .orange.opacity(0.4))
    styleManager.tertiaryButtonStyle.cornerRadius = 15
    styleManager.tertiaryButtonStyle.textStyle = APTextStyle(
        font: .systemFont(ofSize: 15, weight: .light),
        color: APColor(light: .orange)
    )
    styleManager.tertiaryButtonStyle.textInactiveStyle = APTextStyle(
        font: .systemFont(ofSize: 15, weight: .light),
        color: APColor(light: .orange.opacity(0.4))
    )
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_button_3.png" alt="Style przycisk pomocniczy" width="186"><figcaption></figcaption></figure>

##### Generyczna grupa

Przykład zmiany parametrów generycznego widoku grupy.

```Swift
    let styleManager = APStyleManager()
    styleManager.genericGroupGridStyle.columns = 2
    styleManager.genericGroupGridStyle.cellHeight = 120
    styleManager.genericGroupGridStyle.radius = 30
    styleManager.genericGroupGridStyle.backgroundColor = APColor(light: .gray)
    styleManager.genericGroupGridStyle.checkedBorderColor = APColor(light: .orange)
    styleManager.genericGroupGridStyle.uncheckedBorderColor = APColor(light: .black)
    styleManager.genericGroupGridStyle.inactiveBorderColor = APColor(light: .brown)
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_generic_grid.png" alt="Style siatka banków" width="300"><figcaption></figcaption></figure>

##### Checkbox

Przykład zmiany parametrów siatki banków na grupie Przelewy bankowe

```Swift
    let styleManager = APStyleManager()
    styleManager.checkboxStyle.checkedColor = APColor(light: .orange)
    styleManager.checkboxStyle.uncheckedColor = APColor(light: .gray)
    styleManager.checkboxStyle.errorColor = APColor(light: .red)
```

![Style chceckbox on](../../.gitbook/assets/sdk/ios/00_style_checkbox_on.png)
![Style chceckbox off](../../.gitbook/assets/sdk/ios/00_style_checkbox_off.png)

##### Formularzem przewalutowania

Przykład zmiany parametrów okna z formularzem przewalutowania przy płatności kartą

```Swift
    let styleManager = APStyleManager()
    styleManager.dccPaymentFormStyle.cellBackgroundColor = APColor(light: .gray.opacity(0.3))
    styleManager.dccPaymentFormStyle.selectedBorderColor = APColor(light: .orange)
    styleManager.dccPaymentFormStyle.unselectedBorderColor = APColor(light: .orange.opacity(0.4))
    styleManager.dccPaymentFormStyle.cellRadius = 5
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_dcc.png" alt="Style dcc" width="315"><figcaption></figcaption></figure>

##### Okna dialogu

Przykład zmiany parametrów okna dialogu

```Swift
    let styleManager = APStyleManager()
    styleManager.dialogStyle.dialogBackgroundColor = APColor(light: .white)
    styleManager.dialogStyle.dialogRadius = 5
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_dialog.png" alt="Style dialog" width="319"><figcaption></figcaption></figure>

##### Loader

Przykład zmiany parametrów komponentu ładowania danych

```Swift
    let styleManager = APStyleManager()
    styleManager.loaderStyle.size = 30
    styleManager.loaderStyle.color = APColor(light: .orange)
```

![Style loader](../../.gitbook/assets/sdk/ios/00_style_loader.png)

##### Przycisków kanału płatności i grupy na liście

Przykład zmiany parametrów przycisków na liście kanałów płatności i grup

```Swift
    let styleManager = APStyleManager()
    styleManager.paymentListTileStyle.containerColor = APColor(light: .gray)
    styleManager.paymentListTileStyle.containerInactiveColor = APColor(light: .gray.opacity(0.4))
    styleManager.paymentListTileStyle.borderColor = APColor(light: .black)
    styleManager.paymentListTileStyle.borderInactiveColor = APColor(light: .brown)
    styleManager.paymentListTileStyle.titleStyle = APTextStyle(
        font: .systemFont(ofSize: 20, weight: .heavy),
        color: APColor(light: .black)
    )
    styleManager.paymentListTileStyle.titleInactiveStyle = APTextStyle(
        font: .systemFont(ofSize: 20, weight: .light),
        color: APColor(light: .black.opacity(0.4))
    )
    styleManager.paymentListTileStyle.subtitleStyle = APTextStyle(
        font: .systemFont(ofSize: 15, weight: .light),
        color: APColor(light: .black)
    )
    styleManager.paymentListTileStyle.expandedCornerRadius = 30
    styleManager.paymentListTileStyle.collapsedCornerRadius = 10
    styleManager.paymentListTileStyle.minCollapsedHeight = 80
    styleManager.paymentListTileStyle.dividerHeight = 3
    styleManager.paymentListTileStyle.dividerColor = APColor(light: .orange)
    styleManager.paymentListTileStyle.itemGridStyle.columns = 1
    styleManager.paymentListTileStyle.itemGridStyle.cellHeight = 120
    styleManager.paymentListTileStyle.itemGridStyle.cornerRadius = 5
    styleManager.paymentListTileStyle.itemGridStyle.backgroundColor = APColor(light: .gray)
    styleManager.paymentListTileStyle.itemGridStyle.borderColor = APColor(light: .black)
    styleManager.paymentListTileStyle.itemGridStyle.borderInactiveColor = APColor(light: .gray.opacity(0.4))
    styleManager.paymentListTileStyle.itemGridStyle.borderWidth = 2
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_button_payment.png" alt="Style przycisk kanału i grupy" width="300"><figcaption></figcaption></figure>

##### Tytułu kanału płatności

Przykład zmiany parametrów tytułu kanału płatności po wybraniu danej formy i rozwinięciu jej szczegółów

```Swift
    let styleManager = APStyleManager()
    styleManager.paymentMethodTitleStyle.backgroundColor = APColor(light: .gray)
    styleManager.paymentMethodTitleStyle.iconColor = APColor(light: .orange)
    styleManager.paymentMethodTitleStyle.radius = 15
    styleManager.paymentMethodTitleStyle.textStyle = APTextStyle(
        font: .systemFont(ofSize: 20, weight: .heavy),
        color: APColor(light: .orange)
    )
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_payment_title.png" alt="Style tytuł kanału" width="306"><figcaption></figcaption></figure>

##### Podsumowanie płatności

Przykład zmiany parametrów komponentu z podsumowaniem płatności

```Swift
    let styleManager = APStyleManager()
    styleManager.paymentSummaryStyle.backgroundColor = APColor(light: .white)
    styleManager.paymentSummaryStyle.borderColor = APColor(light: .orange)
    styleManager.paymentSummaryStyle.borderWidth = 2
    styleManager.paymentSummaryStyle.radius = 5
    styleManager.paymentSummaryStyle.dividerColor = APColor(light: .orange)
    styleManager.paymentSummaryStyle.dividerHeight = 2
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_summary.png" alt="Style podsumowanie" width="314"><figcaption></figcaption></figure>

##### RadioButton

Przykład zmiany parametrów komponentu typu radio button 

```Swift
    let styleManager = APStyleManager()
    styleManager.radioButtonStyle.checkedColor = APColor(light: .orange)
    styleManager.radioButtonStyle.uncheckedColor = APColor(light: .gray)
```

![Style radioButton on](../../.gitbook/assets/sdk/ios/00_style_radio_on.png)
![Style radioButton off](../../.gitbook/assets/sdk/ios/00_style_radio_off.png)

##### Switch / Toggle

Przykład zmiany parametrów komponentu typu switch / toggle

```Swift
    let styleManager = APStyleManager()
    styleManager.switchStyle.checkedThumbColor = APColor(light: .orange)
    styleManager.switchStyle.uncheckedThumbColor = APColor(light: .gray)
    styleManager.switchStyle.checkedTrackColor = APColor(light: .black)
    styleManager.switchStyle.uncheckedTrackColor = APColor(light: .gray)
    styleManager.switchStyle.checkedBorderColor = APColor(light: .orange)
    styleManager.switchStyle.uncheckedBorderColor = APColor(light: .orange.opacity(0.4))
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_switch.png" alt="Style switch" width="248"><figcaption></figcaption></figure>

##### Pole tekstowe

Przykład zmiany parametrów pola tekstowego do wprowadzania danych

```Swift
    let styleManager = APStyleManager()
    styleManager.textInputStyle.inputTextStyle = APTextStyle(
            font: .systemFont(ofSize: 20, weight: .heavy),
            color: APColor(light: .blue)
        )
    styleManager.textInputStyle.labelTextStyle = APTextStyle(
            font: .systemFont(ofSize: 15, weight: .heavy),
            color: APColor(light: .blue)
        )
    styleManager.textInputStyle.errorTextStyle = APTextStyle(
            font: .systemFont(ofSize: 12, weight: .heavy),
            color: APColor(light: .red)
        )
    styleManager.textInputStyle.backgroundColor = APColor(light: .gray)
    styleManager.textInputStyle.borderActiveColor = APColor(light: .orange)
    styleManager.textInputStyle.borderInactiveColor = APColor(light: .orange.opacity(0.4))
    styleManager.textInputStyle.borderErrorColor = APColor(light: .red)
    styleManager.textInputStyle.trailingIconsColor = APColor(light: .orange)
    styleManager.textInputStyle.radius = 5
    styleManager.textInputStyle.spaceBetweenInputs = 25
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_input.png" alt="Style pola tekstowego" width="316"><figcaption></figcaption></figure>

##### Stopka logo partnerów

Przykład zmiany koloru ikon stopki z logo partnerów

```Swift
    let styleManager = APStyleManager()
    styleManager.footerIconsColor = APColor(light: .orange)
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_footer.png" alt="Style stopki" width="296"><figcaption></figcaption></figure>

##### Kolor błędu

Przykład zmiany koloru ikon błędu

```Swift
    let styleManager = APStyleManager()
    styleManager.errorColor = APColor(light: .black)
```

<figure><img src="../../.gitbook/assets/sdk/ios/00_style_error.png" alt="Style stopki" width="294"><figcaption></figcaption></figure>