# Szczegółowy opis klas i metod

## Klasy

### Autopay

Główna klasa SDK. Obiekt pozwala na startowanie transakcji, pobieranie listy kanałów płatności, pobieranie regulaminów, sprawdzanie statusu transakcji oraz pobieraniu opłaty konsumenckiej. Posiada parametr `APConfig` wymagany przy inicjalizacji.

| Publiczny konstruktor |
| --- |
| `init(config: APConfig)` |

#### Publiczne metody
| metoda | opis |
| --- | --- |
| `startTransaction(transactionData: APTransactionData)` | Rozpoczyna transakcję na podstawie zdefiniowanych danych kryjących się pod parametrem *transactionData*. Zwraca dane transakcji. |
| `getGatewayList()` | Zwraca listę grup oraz listę kanałów płatności zdefiniowanych dla skonfigurowanego serwisu |
| `getGroupedGatewayList()` | Zwraca listę grup z kanałami płatności zdefiniowanych dla skonfigurowanego serwisu |
| `getRegulations(gatewayId: Int)` | Zwraca listę regulaminów dla wybranego kanału płatności  identyfikującego się parametrem *gatewayId*. |
| `getCustomerFee(gatewayId: Int, amount: Double)` | Zwraca opłatę konsumencką dla wybranego kanału płatności i zdefiniowanej kwoty transakcji. |
| `getTransactionStatus(orderId: String)` | Odpytuje serwis o status transakcji kryjący się pod identyfikatorem *orderId*. Zwraca dane o statusie transakcji. |
| `class getSdkVersion()` | Zwraca wersję SDK. |

### APConfig
Główna klasa konfiguracyjna SDK. Bez tej klasy nie można wykonać żadnych operacji. Posiada cztery wymagane parametry:

- **token transakcyjny** - uzyskiwany z backendu aplikacji,
- **id serwisu** (`SID`) - przydzielany przez System Płatności Online BM,
- **id akceptanta** - przydzielany przez System Płatności Online BM,
- **typ środowiska** Systemu Płatności Online BM - do wyboru typ produkcyjny lub testowy.

Istnieją również opcjonalne parametry: 

- `contextPath` - służy do ustawiania dedykowanego kontekstu kanału płatności pozwalającego na ostylowanie kanału pod klienta
- `applePayMerchantId` - identyfikator merchanta Apple Pay
- `currencies` - lista obsługiwanych walut (domyślnie tylko `PLN`); zaleca się podanie jednej waluty
- `countryCode` - kod kraju wykorzystywany do płatności **ApplePay**, domyślnie `PL`
- `defaultRegulationsCode` - domyślny kod kraju dla którego zostaną pobrane regulaminy w przypadku gdy dla obecnego języka urządzenia nie jest możliwe pobranie regulaminów, domyślnie `PL`. Dopuszczalne wartości to: PL, EN, DE, CS, ES, FR, IT.
Użycie innych wartości niż PL powinno być potwierdzone w trakcie integracji i powinno zależeć od faktycznego wyboru języka w Serwisie przez Klienta.
- `regulationsHidden ` - steruje możliwością wyświetlania regulaminów na kanałach płatności, domyślnie na wszystkich kanałach regulaminy są widoczne
- `useWebBlik ` - wyłącza możliwość wprowadzania kodu BLIK na ekranie natywnym. W takim przypadku proces wpisywania kodu BLIK jest realizowany w WebView.

#### Publiczny konstruktor
```swift
init(
     token: String,
     serviceId: Int,
     acceptorId: Int,
     applePayMerchantId: String? = nil,
     environment: APEnvironmentEnum,
     contextPath: String? = nil,
     currencies: [String]? = nil,
     countryCode: String? = nil,
     defaultRegulationsCode: String? = nil,
     regulationsHidden: APExcluding? = nil,
     useWebBlik: Bool = false
    )
```

#### Publiczne metody
| metoda | opis |
| --- | --- |
| `setCountryCode(countryCode: String)` | Aktualizuje countryCode wykorzystywane do płatności ApplePay. |
| `setCurrencies(currencies: [String])` | Ustawia listę walut na podstawie której będą pobrane kanały płatności. Domyślnie lista kanałów płatności pobierana jest dla waluty "PLN". Dopuszczalne są jedynie wartości: PLN, EUR, GBP oraz USD.  |
| `setRegulationsHidden(hidden: APExcluding?)` | Steruje możliwością wyświetlania regulaminów na kanałach płatności i grupach. Podając typ kanału płatności lub grupy wyłączamy widoczność regulaminów na wybranym kanale płatności lub całej grupie. |
|`setToken(token: String)`| Aktualizuje token |

### APGatewayBaseViewModelData
Główna klasa konfiguracyjna dla widoków. Posiada dwa wymagane parametry:

- **config** - obiekt konfiguracyjny SDK [APConfig](#apconfig),
- **amount** - kwota transakcji bez opłaty konsumenckiej.

Opcjonalne:

- `summary` — tekst w podsumowaniu płatności; jeśli null lub pusty, podsumowanie nie będzie widoczne, wykorzystywane również do podsumowania płatności w komponencie systemowym ApplePay
- `orderId` - opcjonalny identyfikator transakcji, musi zawierać przynajmniej 1 a maksymalnie 32 znaki z zakresu "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-_", jeśli nie spełni tego kryterium, będzie wygenerowany automatycznie
- `customerEmail` — adres e-mail
- `customerPhone` — numer telefonu klienta
- `customerFirstName` — imię klienta, umożliwia wstępne uzupełnienie imienia w formularzu płatności kartą.
- `customerLastName` — nazwisko klienta, umożliwia wstępne uzupełnienie nazwiska w formularzu płatności kartą.
- `customParams` — tablica indywidualnych parametrów przekazywanych podczas rozpoczęcia transakcji
- `blikContentHeaderTitle` — indywidualne tłumaczenie nagłówka przy płatności Blik. Domyślnie wykorzystywane jest tłumaczenie z SDK.
- `paymentViewCallback` - callback zwracający status płatności lub błąd w przypadku gdy płatność realizowana jest przez SDK
- `payTappedCallback` - callback zwracający dane niezbędne do realizacji płatności przez aplikację, wywoływany jest w momencie kliknięcia przycisku płatności.
- `customerFeeDidUpdatedCallback` — callback wywoływany w momencie zaktualizowania opłaty konsumenckiej.
- `tokenExpiredCallback` - callback wywoływany gdy SDK wykryje wygaśnięty token, zwraca obiekt błędu `APError`.

📌 Ważne: W zależnośći od tego czy zostanie przekazany `payTappedCallback` czy `paymentViewCallback` SDK realizuje różne scenariusze, jeśli planujesz przetwarzać płatność po stronie aplikacji nie przekazuj `paymentViewCallback` do modelu danych oraz adekwatnie jeśli chcesz aby SDK przeprowadziło pełny proces transakcji nie przekazuj `payTappedCallback`.

{% hint style="warning" %}
Jeśli token wygaśnie, należy zablokować interfejs użytkownika, pobrać nowy token, zaktualizować go w obiekcie configuracyjnym `APConfig` metodą `setToken(token: String)`, odblokować interfejs i pozwolić użytkownikowi na kontynuowanie płatności.
{% endhint %}

#### Publiczny konstruktor
```swift
init(
     config: APConfig,
     amount: Double,
     orderId: String? = nil,
     summary: String? = nil,
     customerEmail: String? = nil,
     customerPhone: String? = nil,
     customerFirstName: String? = nil,
     customerLastName: String? = nil,
     paymentViewCallback: APPPaymentViewCallback? = nil,
     payTappedCallback: APPayTappedCallback? = nil,
     customerFeeDidUpdatedCallback: APCustomerFeeDidUpdatedCallback? = nil,
     tokenExpiredCallback: APTokenExpiredCallback? = nil
    )
```

### APStyleManager
Klasa odpowiedzialna za sylizacje widoków, przekazywana jako `enviromentObject` w przypadku implementacji SwiftUI oraz atrybut `styleManager: APStyleManager` w inicjalizatorach w przypadku implementacji UIKit. Obiekt ten zawiera style domyślne oraz kolorystykę przedstawioną w aplikacji demonstracyjnej, tak by użytkownik mógł podmienić tylko to czego potrzebuje.

#### Publiczny konstruktor
```swift
init(
        typography: APTypography = .init(),
        primaryButtonStyle: APButtonStyle = .init(style: .primary),
        secondaryButtonStyle: APButtonStyle = .init(style: .secondary),
        tertiaryButtonStyle: APButtonStyle = .init(style: .tertiary),
        genericGroupGridStyle: APGenericGroupGridStyle = .init(),
        checkboxStyle: APCheckboxStyle = .init(),
        dccPaymentFormStyle: APDCCPaymentFormStyle = .init(),
        dialogStyle: APDialogStyle = .init(),
        loaderStyle: APLoaderStyle = .init(),
        paymentListTileStyle: APPaymentListTileStyle = .init(),
        paymentMethodTitleStyle: APPaymentMethodTitleStyle = .init(),
        paymentSummaryStyle: APPaymentSummaryStyle = .init(),
        radioButtonStyle: APRadioButtonStyle = .init(),
        switchStyle: APSwitchStyle = .init(),
        textInputStyle: APTextInputStyle = .init(),
        errorColor: APColor? = nil,
        footerIconsColor: APColor? = nil,
    ) 
```

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `typography: APTypography` | Zestaw czcionek oraz domyślnym kolorem tekstu |
| `primaryButtonStyle: APButtonStyle` | Zestaw parametrów stylizujacych przycisk główny (wypełniony) w SDK  |
| `secondaryButtonStyle: APButtonStyle ` | Zestaw parametrów stylizujacych przycisk dodatkowy (obramowany) w SDK |
| `tertiaryButtonStyle: APButtonStyle` | Zestaw parametrów stylizujacych przycisk pomocniczy (obramowany) w SDK |
| `genericGroupGridStyle: APGenericGroupGridStyle ` | Zestaw parametrów stylizujacych siatkę kanałów płatności na generycznym ekranie grupy |
| `checkboxStyle: APCheckboxStyle` | Zestaw parametrów stylizujacych widoki typu checkbox |
| `dccPaymentFormStyle: APDCCPaymentFormStyle` | Zestaw parametrów stylizujących okno z formularzem przewalutowania przy płatności kartą |
| `dialogStyle: APDialogStyle` | Zestaw parametrów stylizujących wyświetlane okna w SDK |
| `loaderStyle: APLoaderStyle` | Zestaw parametrów stylizujących widoki ładowania danych |
| `paymentListTileStyle: APPaymentListTileStyle` | Zestaw parametrów stylizujących przycisk oraz siatkę grupy i kanału płatności na liście kanałów płatności i grup |
| `paymentMethodTitleStyle: APPaymentMethodTitleStyle` | Zestaw parametrów stylizujących tytuł kanału płatności, po wybraniu danej formy i rozwinięciu jej szczegółów |
| `paymentSummaryStyle: APPaymentSummaryStyle` | Zestaw parametrów stylizujących etykietę z podsumowaniem płatności |
| `radioButtonStyle: APRadioButtonStyle` | Zestaw parametrów stylizujacych widoki typu radio button |
| `switchStyle: APSwitchStyle` | Zestaw parametrów stylizujacych widoki typu switch |
| `textInputStyle: APTextInputStyle` | Zestaw parametrów stylizujacych widoki wprowadzania danych tekstowych |
| `errorColor: APColor` | Kolor błędów |
| `footerIconsColor: APColor` | Kolor ikon partnerów wystepujący na dole listy kanałów płatności |

### APColor

Reprezentuje wartość koloru w dwóch trybach - jasny ciemny.

| Publiczne konstruktory | opis |
| --- | --- |
| `init(light: Color, dark: Color)` | Przyjmuje jako parametry jasny i ciemny kolor | 
| `init(light: Color)` | Przyjmuje jako parametr tylko jasny kolor, w trybie ciemnym przyjmowany jest kolor jasny | 

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `light: Color` | Kolor w trybie jasnym |
| `dark: Color` | Kolor w trybie ciemnym |

### APTextStyle

Reprezentuje styl tekstu, zawierający czcionkę oraz jej kolor.

| Publiczne konstruktory | opis |
| --- | --- |
| `init(font: UIFont, color: APColor)` | Przyjmuje jako parametry czcionkę oraz parę kolorów dla trybu jasnego i ciemnego | 
| `convenience init(font: UIFont)` | Przyjmuje jako parametr tylko czcionkę, kolor tekstu pozostaje domyślny z SDK | 

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `font: UIFont` | Czcionka |
| `color: APColor` | Para kolorów dla trybu jasnego i ciemnego |

### APTypography

Reprezentuje zestaw styli tekstów wraz z kolorem domyślnym dla każdego stylu. System zakłada użycie biblioteki w 4 rozmiarach - 12, 14, 16, 18, o wadze standardowej (400). Jedynie czcionka o rozmiarze 12 ma swój pogrubiony odpowiednik o wadze 500. Każdy styl tekstu przekazywany jest w postaci parametrów. 

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `labelSmallFont: UIFont` | Czcionka w treściach o rozmiarze 12 (400) |
| `labelMediumFont: UIFont` | Czcionka w treściach o rozmiarze 14 (400) |
| `labelLargeFont: UIFont` | Czcionka w treściach o rozmiarze 16 (400) |
| `labelXLargeFont: UIFont` | Czcionka w treściach o rozmiarze 18 (400) |
| `labelSmallBoldFont: UIFont` | Czcionka w treściach o rozmiarze 12 (500) |
| `defaultTextColor: APColor` | Domyślny kolor tekstu dla wyżej wymienionych czcionek |

### APButtonStyle

Reprezentuje styl przycisków

| Publiczne konstruktory | opis |
| --- | --- |
| `init(style: APButtonStyleType)` | Przyjmuje za parametr typ stylu przycisku i przypisuje domyślne dla niego wartości | 
| `init(containerColor: APColor, containerInactiveColor: APColor, borderColor: APColor, borderInactiveColor: APColor, textStyle: APTextStyle, textInactiveStyle: APTextStyle,  cornerRadius: CGFloat, borderWidth: CGFloat, minHeight: CGFloat)` | Przyjmuje za parametry wszystkie z możliwych atrybutów | 

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `containerColor: APColor` | Kolor tła przycisku |
| `containerInactiveColor: APColor` | Kolor tła przycisku w stanie niekatywnym |
| `borderColor: APColor` | Kolor obramowania przycisku |
| `borderInactiveColor: APColor` | Kolor obramowania przycisku w stanie nieaktywnym |
| `textStyle: APTextStyle` | Czcionka oraz kolor tekstu w przycisku |
| `textInactiveStyle: APTextStyle` | Czcionka oraz kolor tekstu w przycisku w stanie nieaktywnym |
| `cornerRadius: CGFloat` | Zaokrąglenie przycisku, domyślnie .infinity |
| `borderWidth: CGFloat` | Grubość obramowania przycisku |
| `minHeight: CGFloat` | Minimalna wysokość przycisku, domyślnie 48 |

### APGenericGroupGridStyle

Reprezentuje zestaw parametrów stylizujacych siatkę kanałów płatności dowolnej grupy

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `columns: Int` | Liczba kolumn, domyślnie 3 |
| `cellHeight: CGFloat` | Wysokość komórki, domyślnie 80 |
| `radius: CGFloat` | Zaokrąglenie komórki, domyślnie 12 |
| `backgroundColor: APColor` | Kolor tła komórki |
| `checkedBorderColor: APColor` | Kolor obramowania zaznaczonej komórki |
| `uncheckedBorderColor: APColor` | Kolor obramowania odznaczonej komórki |
| `inactiveBorderColor: APColor` | Kolor obramowania komórki w stanie nieaktywnym |

### APCheckboxStyle

Reprezentuje zestaw parametrów stylizujacych widoki typu checkbox

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `checkedColor: APColor` | Kolor wypełnienia zaznaczonego checkboxa|
| `uncheckedColor: APColor` | Kolor obramowania w stanie domyślnym niezaznaczonym |
| `errorColor: APColor` | Kolor obramowania w przypadku błędu spowodowanego niezaznaczeniem checkboxa |

### APDCCPaymentFormStyle

Reprezentuje zestaw parametrów stylizujących okno z formularzem przewalutowania przy płatności kartą

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `selectedBorderColor: APColor` | Kolor obramowania zaznaczonej komórki z walutą |
| `unselectedBorderColor: APColor` | Kolor obramowania odznaczonej komórki z walutą |
| `cellBackgroundColor: APColor` | Kolor tła komórki z walutą |
| `cellRadius: CGFloat` | Zaokrąglenie komórki z walutą, domyślnie 16 |

### APDialogStyle

Reprezentuje zestaw parametrów stylizujących wyświetlane okna w SDK

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `dialogRadius: CGFloat` | Zaokrąglenie okna, domyślnie 16 |
| `dialogBackgroundColor: APColor` | Kolor tła okna |

### APLoaderStyle

Reprezentuje zestaw parametrów stylizujących element sygnalizujący ładowanie danych.

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `size: CGFloat` | Rozmiar elementu ładowania, domyślnie 60 |
| `color: APColor` | Kolor elementu ładowania |

### APPaymentListTileStyle

Reprezentuje zestaw parametrów stylizujących przycisk oraz siatkę grupy i kanału płatności na liście kanałów płatności i grup

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `containerColor: APColor` | Kolor tła |
| `containerInactiveColor: APColor` | Kolor tła w stanie nieaktywnym |
| `borderColor: APColor` | Kolor obramowania |
| `borderInactiveColor: APColor` | Kolor obramowania w stanie nieaktywnym |
| `borderWidth: CGFloat` | Grubość obramowania, domyślnie 1 |
| `borderInactiveWidth: CGFloat` | Grubość obramowania w stanie nieaktywnym, domyślnie 1 |
| `leadingIconColor: APColor` | Kolor ikony po lewej stronie - nie dotyczy ikon wielkolorowych |
| `trailingIconColor: APColor` | Kolor ikony po prawej stronie |
| `titleStyle: APTextStyle` | Czcionka oraz kolor tekstu tytułu |
| `titleInactiveStyle: APTextStyle` | Czcionka oraz kolor tekstu tytułu w stanie nieaktywnym |
| `subtitleStyle: APTextStyle` | Czcionka oraz kolor tekstu opisu grupy po rozwinięciu |
| `expandedCornerRadius: CGFloat` | Zaokrąglenie tła po rowzinięciu grupy, domyślnie 16 |
| `collapsedCornerRadius: CGFloat` | Zaokrąglenie tła w stanie zwiniętym, domyślnie .infinity |
| `minCollapsedHeight: CGFloat` | Minimalna wyskość przycisku w stanie zwiniętym, domyślnie 48 |
| `dividerColor: APColor` | Kolor lini rozdzielającej |
| `dividerHeight: CGFloat` | Wysokość lini rozdzielającej, domyślnie 1 |
| `itemGridStyle: APGroupGridStyle` | Zestaw parametrów siatki kanałów płatności po rozwinięciu grupy |

### APGroupGridStyle

Reprezentuje zestaw parametrów siatki kanałów płatności po rozwinięciu grupy na liście

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `columns: Int` | Liczba kolumn, domyślnie 2 |
| `cellHeight: CGFloat` | Wysokość komórki, domyślnie 80 |
| `radius: CGFloat` | Zaokrąglenie komórki, domyślnie 12 |
| `backgroundColor: APColor` | Kolor tła komórki |
| `borderColor: APColor` | Kolor obramowania komórki |
| `borderInactiveColor: APColor` | Kolor obramowania komórki w stanie nieaktywnym |
| `borderWidth: CGFloat` | Grubość obramowania komórki, domyślnie 1 |

### APPaymentMethodTitleStyle

Reprezentuje zestaw parametrów stylizujących tytuł kanału płatności, po wybraniu danej formy i rozwinięciu jej szczegółów

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `backgroundColor: APColor` | Kolor tła |
| `iconColor: APColor` | Kolor ikon na przycisku - tylko w przypadku Karty płatniczej oraz Przelewów bankowych, pozostałe przyciski mają ikony wielokolorowe odpowiadające ich markom |
| `textStyle: APTextStyle` | Czcionka oraz kolor tekstu tytułu |
| `radius: CGFloat` | Zaokrąglenie tła, domyślnie 16 |

### APPaymentSummaryStyle

Reprezentuje zestaw parametrów stylizujących komponent z podsumowaniem płatności

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `backgroundColor: APColor` | Kolor tła |
| `borderColor: APColor` | Kolor obramowania komponentu |
| `dividerColor: APColor ` | Kolor lini rozdzielającej |
| `borderWidth: CGFloat` | Grubość obramowania komonentu, domyślnie 0 |
| `dividerHeight: CGFloat` | Wysokość lini rozdzielającej, domyślnie 1 |
| `radius: CGFloat` | Zaokrąglenie tła, domyślnie 16 |

### APRadioButtonStyle

Reprezentuje zestaw parametrów stylizujacych widoki typu radio button

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `checkedColor: APColor` | Kolor w stanie zaznaczonym |
| `uncheckedColor: APColor` | Kolor w stanie odznaczonym |

### APSwitchStyle

Reprezentuje zestaw parametrów stylizujacych widoki typu radio button

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `checkedThumbColor: APColor` | Kolor przełącznika w stanie zaznaczonym |
| `uncheckedThumbColor: APColor` | Kolor przełącznika w stanie niezaznaczonym |
| `checkedTrackColor: APColor` | Kolor tła w stanie zaznaczonym |
| `uncheckedTrackColor: APColor` | Kolor tła w stanie niezaznaczonym |
| `checkedBorderColor: APColor` | Kolor obramowania w stanie zaznaczonym |
| `uncheckedBorderColor: APColor` | Kolor obramowania w stanie niezaznaczonym |

### APTextInputStyle

Reprezentuje zestaw parametrów stylizujacych widoki wprowadzania danych tekstowych

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `inputTextStyle: APTextStyle` | Czcionka oraz kolor tekstu wprowadzanego |
| `labelTextStyle: APTextStyle` | Czcionka oraz kolor tekstu etykiety nad widokiem |
| `errorTextStyle: APTextStyle` | Czcionka oraz kolor tekstu błędu pod widokiem |
| `borderInactiveColor: APColor` | Kolor obramowania w stanie domyślnym |
| `borderActiveColor: APColor` | Kolor obramowania w stanie zaznaczonym |
| `borderErrorColor: APColor` | Kolor obramowania w przypadku błędu w formularzu |
| `backgroundColor: APColor` | Kolor tła widoku |
| `trailingIconsColor: APColor` | Kolor ikon dodatkowych |
| `spaceBetweenInputs: CGFloat` | Odległość między polami w formularzu, domyślnie 12 |
| `strokeWidth: CGFloat` | Grubość obramowania pola wprowadzania danych tekstowych, domyślnie 1 |
| `radius: CGFloat` | Zaokrąglenie tła, domyślnie .infinity |

### APTransactionData

Obiekt zawierający wszystkie dane potrzebne do realizacji transakcji.

| Publiczne konstruktory |
| ---|
| `init(amount: String)` |
| `convenience init(amount: String, orderId: String)` |

{% hint style="warning" %}
orderId to opcjonalny identyfikator transakcji, musi zawierać przynajmniej 1 a maksymalnie 32 znaki z zakresu "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-_", jeśli nie spełni tego kryterium, będzie wygenerowany automatycznie.
{% endhint %}

#### Publiczne metody
| metoda | opis |
| --- | --- |
| `getOrderId() -> String` | Zwraca id transakcji. |
| `getParams() -> [String : String]` | Zwraca listę ustawionych parametrów do danych transakcji. |
| `setCustomerEmail(_ customerEmail: String)` | Ustawia adres e-mail klienta. |
| `setCustomerPhone(_ customerPhone: String)` | Ustawia numer telefonu klienta. |
| `setApplePayPaymentToken(_ paymentToken: PKPaymentToken)` | Ustawia payment token dla płatności Apple Pay. |
| `setGatewayId(_ gatewayId: Int)` | Ustawia id kanału płatności, jakim ma być wykonana transakcja. |
| `setRecurringAction(_ recurringAction: APRecurringAction)` | Ustawia typ włączania rekurencji. |
| `addParam(value: String, key: String)` | Dodaje parametr do danych transakcji. |
| `addParams(_ customParams: [String: String])` | Dodaje listę parametrów do danych transakcji. |
| `setBlikCode(_ blikCode: String)` | Dodaje kod blik do płatności Blik. |
| `setRegulations(regulations: [RegulationModel])` | Dodaje regulaminy do transakcji. |

### APProductList

Obiekt listy produktów w koszyku transakcji.

| Publiczne konstruktory |
| --- |
| `init(productList: [APProduct])` |
| `init(product: APProduct)` |

#### Publiczne metody
| metoda | opis |
| --- | --- |
| `addProduct(product: APProduct)` | Dodaje produkt do listy. |

### APProduct

Obiekt produktu w koszyku transakcji. Posiada parametry wymagane: `subAmount` (kwota, jaką trzeba zapłacić za dany produkt) oraz parametr `params` (lista dodatkowych parametrów produktu), lub `param` pojedynczy parametr produktu.

| Publiczne konstruktory |
| ---|
| `init(subAmount: String, param: APParam)` |
| `init(subAmount: String, params: [APParam])` |

#### Publiczne metody
| metoda | opis |
| --- | --- |
| `APProduct addParam(APParam param)` |  |

### APParam

Obiekt parametrów produktu.

| Publiczne konstruktory |
| ---|
| `init(name: String, value: String)` |
| `init(name: String, value: String, additionalAttributes: [String: String])` |

#### Publiczne metody
| metoda | opis |
| --- | --- |
| `addAdditionalAttribute(key: String, value: String)` | Ustawia dodatkowy atrybut parametrowi |

### APTransaction

Obiekt zwracany podczas wykononywania płatności przy pomocy `APGatewayListView` lub aktywacji karty (`APCardActivationGatewayView`) zawarty w callbacku `APPPaymentViewCallback`.

| atrybut | opis |
| --- | --- |
| `orderId: String?` | Identyfikator transakcji. |
| `remoteId: String?` | Unikalny identyfikator transakcji nadany w Systemie BM. |
| `transactionHash: String?` | Hash zwrócony z backendu Autopay. |
| `serviceId: String?` | Identyfikator serwisu obsługującego płatność. |
| `messageId: String?` | Identyfikator wiadomości zwróconej z backendu Autopay |
| `confirmation: APConfirmation?` | Status potwierdzenia przyjęcia zlecenia. |
| `reason: String?` | Powód niedokonania transakcji, jeśli istnieje. Jeśli puste, transakcja się rozpoczęła. |
| `paymentStatus: APPaymentStatus?` | Status transakcji. |
| `status: APPaymentStatus?` | Status transakcji. |
| `redirectUrl: String?` | Url strony do przekierowania w celu dokończenia transakcji. Może być pusty, wtedy transakcja jest w trakcie realizacji i można sprawdzić jej status. |

### APCustomerFee

Obiekt opłaty konsumenckiej 

| Publiczny konstruktor |
| ---|
| `init(customerFee: Double, receiverName: String)` |

| atrybut | opis |
| --- | --- |
| `customerFee: Double` | Kwota opłata konsumenckiej. |
| `receiverName: String` | Odbiorca opłaty konsumenckiej. |

### APGatewayList

Obiekt opisujący grupę oraz dedykowane dla niej kanały płatności.

#### Publiczne metody / atrybuty
| metoda / atrybut | opis |
| --- | --- |
| `groups: [APGatewayGroup]` | Lista obiektów grupy |
| `gateways: [APGateway]` | Lista obiektów kanałów płatności. |

### APGroupedGatewayItem

Obiekt opisujący grupę oraz dedykowane dla niej kanały płatności.

#### Publiczne metody / atrybuty
| metoda / atrybut | opis |
| --- | --- |
| `group: APGatewayGroup` | Obiekt grupy |
| `gateways: [APGateway]` | Lista obiektów kanałów płatności. |

### APGateway

Obiekt opisujący kanał płatności.

#### Publiczne metody / atrybuty
| metoda / atrybut | opis |
| --- | --- |
| `id: UUID` | Unikatowy lokalny idenyfikator obiektu |
| `gatewayId: Int` | Zwraca id kanału płatności. |
| `name: String?` | Pole zawierające nazwę kanału płatności. |
| `gatewayType: APGatewayType` | Pole zawierające typ kanału płatności. |
| `groupType: APGatewayGroupType?` | Opcjonalne pole zawierające typ grupy kanału płatności. Kanał może nie być przypisany do żadnej z grup |
| `bankName: String?` | Opcjonalne pole zawierające nazwę banku |
| `iconUrl: String?` | Opcjonalne pole zawierające link do ikony kanału płatności |
| `state: APGatewayState` | Pole zawierające stan dostępności kanału płatności |
| `statusDate: String?` | Opcjonalne pole zawierające datę pobrania danych kanału płatności z Systemu Płatności Online BM |
| `description: String?` | Opcjonalne pole opisujące szczegółowo kanał płatności (może być z użyciem znaczników HTML) |
| `shortDescription: String?` | Opcjonalne pole zawierające krótki opis kanału płatności |
| `inBalanceAllowed: Bool?` | Informacja czy kanał może być użyty (po uzgodnieniach biznesowych) do zasilania salda przedpłaconego |
| `minValidityTime: Int?` | Opcjonalne pole zawierające minimalny czas ważności transakcji w minutach. Pojawia się dla kanałów gdzie ustalenie statusu płatności trwa dłużej niż zwykle. |
| `order: Int` | Rekomendowana kolejność wyświetlania metody płatności. |
| `currencies: [APCurrency]` | Lista zawierająca waluty dostępne dla kanału płatności, wraz z ograniczeniami kwot. |
| `buttonTitle: String?` | Opcjonalne pole zawierające sugerowany tekst jaki powinien zaprezentować na przycisku "zapłać" po wyborze kanału płatności. |

### APGatewayGroup

Obiekt opisujący grupę kanałów płatności.

#### Publiczne metody / atrybuty
| metoda / atrybut | opis |
| --- | --- |
| `id: UUID` | Unikatowy lokalny idenyfikator obiektu |
| `type: APGatewayGroupType` | Pole zawierające typ grupy. |
| `title: String` | Pole zawierające nazwę kanału płatności. |
| `shortDescription: String?` | Opcjonalne pole zawierające krótki opis grupy |
| `description: String?` | Opcjonalne pole zawierające szczegółowy opis grupy |
| `iconUrl: String?` | Opcjonalne pole zawierające link do ikony grupy |
| `order: Int` | Rekomendowana kolejność wyświetlania grupy. |

### APCurrency

Obiekt zawierająca waluty dostępne dla kanału płatności, wraz z ograniczeniami kwot.

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `currency: String` | Waluta, którą można opłacić tym kanałem. W przypadku dostępności dla danego kanału płatności w wielu walutach |
| `minAmount: Double?` | Opcjonalne pole zawierające minimalną kwotę transakcji, którą można opłacić tym kanałem |
| `maxAmount: Double?` | Opcjonalne pole zawierające maksymalną kwotę transakcji, którą można opłacić tym kanałem. |

### APGatewayItem

Obiekt zawierający wybrany kanał płatności oraz grupę do niego przynależną. Wykorzytywany w `selectedGatewayHandler: @escaping (APGatewayItem?) -> Void` na widoku `APGatewayListView / APGatewayListContainerView` po wyborze kanału płatności oraz w `APPayTappedCallback` który jest wywoływany w momencie kliknięcia przycisku płatności.

#### Publiczne metody / atrybuty
| metoda / atrybut | opis |
| --- | --- |
| `group: APGatewayGroup` | Obiekt grupy |
| `gateway: APGateway` | Obiekt kanałów płatności. |

### APExcluding

Obiekt zawierająca listę typów grup i kanałówm, wykorzystywany do wykluczenia typów płatności z wyświetlania na liście `APGatewayListView` oraz do ukrywania reglaminów dla danego typu przkazywany w obiekcie `APConfig` .

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `groups: [APGatewayGroupType] = []` | Lista typów grup płatności |
| `gateways: [APGatewayType] = []` | Lista typów kanałów płatności |

### APResult

Obiekt zwracany w przypadku otrzymania rezultatu transakcji podczas wykorzystania `WebView` - callback `APPWebViewCallback`.

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `status: APPaymentStatus` | Rezultat transakcji (enum typu `APPaymentStatus`). |

### APError

Obiekt zwracany w przypadku wystąpienia błędu w bibliotece w metodach `throws` lub `async throws` oraz callbackach `APPPaymentViewCallback`, `APPWebViewCallback`.

#### Publiczne atrybuty
| atrybut | opis |
| --- | --- |
| `status: APErrorEnum` | Zwraca błąd, który wystąpił (enum typu `APErrorEnum`). |
| `message: String?` | Zwraca informację tekstową o błędzie. |

### APLog

Klasa służąca do logowania zdarzeń do konsoli.

#### Publiczne metody / atrybuty
| atrybut | opis |
| --- | --- |
| `static SHOW_LOG: Bool` | Ustawia logowanie informacji (włączone - `true`, wyłączone - `false`). |

## Widoki

### APGatewayListView / APGatewayListContainerView

Widok listy kanałów płatności jest rozbudowanym widokiem obsługującym zarówno załadowanie listy kanałów płatności, ich wyświetlanie oraz rozwinięcie szczegółów wybranego kanału płatności wraz z załadowaniem regulaminów, opłaty konsumenckiej oraz dokonaniem płatności. Po dokonaniu płatności widok wraca do stanu załadowanej listy.

Publiczny konstruktor

SwiftUI

```swift
init(
     data: APGatewayBaseViewModelData,
     showSingleItemGroup: Bool = false,
     excludedGateways: APExcluding? = nil,
     selectedGatewayHandler: @escaping (APGatewayItem?) -> Void
   )
```

UIKit

```swift
init(
     data: APGatewayBaseViewModelData,
     showSingleItemGroup: Bool = false,
     styleManager: APStyleManager = .init(),
     excludedGateways: APExcluding? = nil,
     selectedGatewayHandler: @escaping (APGatewayItem?) -> Void,
     sizeChanged: @escaping (CGSize) -> Void
   )
```

#### Opis konstruktora
| atrybut | opis |
| --- | --- |
| `data: APGatewayBaseViewModelData` | Obiekt konfiguracyjny widoku [APGatewayBaseViewModelData](#apgatewaybaseviewmodeldata) |
| `showSingleItemGroup: Bool` | Flaga określająca czy grupy z jednym kanałem płatności mają być wyświetlane jako grupa czy pojedynczy kanał płatności |
| `styleManager: APStyleManager` | W przypadku użycia **APGatewayListContainerView** manager styli domyślnie przyjmuje style zadeklarowane w SDK, w przypadku użycia przy pomocy SwiftUI konieczne jest przekazanie go jako `.enviromentObject(APStyleManager())` |
| `excludedGateways: APExcluding?` | Lista wyłączonych grup oraz kanałów płatności. |
| `selectedGatewayHandler: @escaping (APGatewayItem?) -> Void` | Callback zwracający informacje o wybranym kanale płatności oraz jego grupie, moze zostać wykorzystane do aktualizacji nagłówka w navigation bar |
| `sizeChanged: @escaping (CGSize) -> Void` | Callback wykorzystywany w implementacji UIKit zwracający informacje o rozmiarze widoku |

### APApplePayGatewayView / APApplePayGatewayContainerView

Widok rozwiniętego kanału płatności typu *ApplePay*. Nie zawiera podsumowania płatności.

Publiczny konstruktor

SwiftUI

```swift
init(
     data: APGatewayBaseViewModelData
   )
```

UIKit

```swift
init(
     data: APGatewayBaseViewModelData,
     styleManager: APStyleManager = APStyleManager(),
     sizeChanged: @escaping (CGSize) -> Void
   )
```

#### Opis konstruktora
| atrybut | opis |
| --- | --- |
| `data: APGatewayBaseViewModelData` | Obiekt konfiguracyjny widoku [APGatewayBaseViewModelData](#apgatewaybaseviewmodeldata) |
| `styleManager: APStyleManager` | W przypadku użycia **APApplePayGatewayContainerView** manager styli domyślnie przyjmuje style zadeklarowane w SDK, w przypadku użycia przy pomocy SwiftUI konieczne jest przekazanie go jako `.enviromentObject(APStyleManager())` |
| `sizeChanged: @escaping (CGSize) -> Void` | Callback wykorzystywany w implementacji UIKit zwracający informacje o rozmiarze widoku |

### APBlikGatewayView / APBlikGatewayContainerView

Widok rozwiniętego kanału płatności typu *Blik*. Nie zawiera podsumowania płatności.

Publiczny konstruktor

SwiftUI

```swift
init(
     data: APGatewayBaseViewModelData
   )
```

UIKit

```swift
init(
     data: APGatewayBaseViewModelData,
     styleManager: APStyleManager = APStyleManager(),
     sizeChanged: @escaping (CGSize) -> Void
   )
```
#### Opis konstruktora
| atrybut | opis |
| --- | --- |
| `data: APGatewayBaseViewModelData` | Obiekt konfiguracyjny widoku [APGatewayBaseViewModelData](#apgatewaybaseviewmodeldata) |
| `styleManager: APStyleManager` | W przypadku użycia **APBlikGatewayContainerView** manager styli domyślnie przyjmuje style zadeklarowane w SDK, w przypadku użycia przy pomocy SwiftUI konieczne jest przekazanie go jako `.enviromentObject(APStyleManager())` |
| `sizeChanged: @escaping (CGSize) -> Void` | Callback wykorzystywany w implementacji UIKit zwracający informacje o rozmiarze widoku |

### APCardGatewayView / APCardGatewayContainerView

Widok rozwiniętego kanału płatności typu *Card*. Nie zawiera podsumowania płatności.

Publiczny konstruktor

SwiftUI

```swift
init(
     data: APGatewayBaseViewModelData,
   )
```

UIKit

```swift
init(
     data: APGatewayBaseViewModelData,
     styleManager: APStyleManager = APStyleManager(),
     sizeChanged: @escaping (CGSize) -> Void
   )
```

#### Opis konstruktora
| atrybut | opis |
| --- | --- |
| `data: APGatewayBaseViewModelData` | Obiekt konfiguracyjny widoku [APGatewayBaseViewModelData](#apgatewaybaseviewmodeldata) |
| `styleManager: APStyleManager` | W przypadku użycia **APCardGatewayContainerView** manager styli domyślnie przyjmuje style zadeklarowane w SDK, w przypadku użycia przy pomocy SwiftUI konieczne jest przekazanie go jako `.enviromentObject(APStyleManager())` |
| `sizeChanged: @escaping (CGSize) -> Void` | Callback wykorzystywany w implementacji UIKit zwracający informacje o rozmiarze widoku |

### APGenericGatewayView / APGenericGatewayContainerView

Widok dedykowany dla pozostałych kanałów płatności. Obsługuje kanały płatność które nie mają dedykowanego komponentu. Widok nie zawiera formatek umożliwiających wprowadzenie danych (np pól tekstowych). W celu przekazania dodatkowych parametrów należy wykorzystać pole `customParams` w `APGatewayBaseViewModelData `

📌 Ważne: Natywne metody płatności (Apple Pay, BLIK, Pałatność kartą) nie są obsługiwane przez ten widok i zostaną automatycznie przekierowane do przepływu WebView.

Publiczny konstruktor

SwiftUI

```swift
init(
	  gatewayType: APGatewayType,
     data: APGatewayBaseViewModelData
   )
```

UIKit

```swift
init(
	  gatewayType: APGatewayType,
     data: APGatewayBaseViewModelData,
     styleManager: APStyleManager = APStyleManager(),
     sizeChanged: @escaping (CGSize) -> Void
   )
```
#### Opis konstruktora
| atrybut | opis |
| --- | --- |
| `gatewayType: APGatewayType` | Typ kanału płatności [APGatewayType](#apgatewaytype) |
| `data: APGatewayBaseViewModelData` | Obiekt konfiguracyjny widoku [APGatewayBaseViewModelData](#apgatewaybaseviewmodeldata) |
| `styleManager: APStyleManager` | W przypadku użycia ** APGenericGatewayContainerView** manager styli domyślnie przyjmuje style zadeklarowane w SDK, w przypadku użycia przy pomocy SwiftUI konieczne jest przekazanie go jako `.enviromentObject(APStyleManager())` |
| `sizeChanged: @escaping (CGSize) -> Void` | Callback wykorzystywany w implementacji UIKit zwracający informacje o rozmiarze widoku |

### APGenericGroupView / APGenericGroupContainerView

Generyczny widok grupy z kanałami płatności. Zawiera siatkę kanałów płatności dla wybranej grupy. Po zaznaczeniu kanału pobierana jest opłata konsumencka oraz regulaminy. Widok nie zawiera formatek umożliwiających wprowadzenie danych (np pól tekstowych). W celu przekazania dodatkowych parametrów należy wykorzystać pole `customParams` w `APGatewayBaseViewModelData`.

📌 Ważne: Natywne metody płatności (Apple Pay, BLIK, Pałatność kartą) nie są obsługiwane przez ten widok i zostaną automatycznie przekierowane do przepływu WebView.

Publiczny konstruktor

SwiftUI

```swift
init(
	  groupType: APGatewayGroupType,
	  excludedGateways: APExcluding? = nil,
     data: APGatewayBaseViewModelData
   )
```

UIKit

```swift
init(
	  groupType: APGatewayGroupType,
     data: APGatewayBaseViewModelData,
     excludedGateways: APExcluding? = nil,
     styleManager: APStyleManager = APStyleManager(),
     sizeChanged: @escaping (CGSize) -> Void
   )
```
#### Opis konstruktora
| atrybut | opis |
| --- | --- |
| `groupType: APGatewayGroupType` | Typ grupy z kanałami płatności [APGatewayGroupType](#apgatewaygrouptype) |
| `data: APGatewayBaseViewModelData` | Obiekt konfiguracyjny widoku [APGatewayBaseViewModelData](#apgatewaybaseviewmodeldata) |
| `excludedGateways: APExcluding?` |  Lista wyłączonych kanałów płatności |
| `styleManager: APStyleManager` | W przypadku użycia ** APGenericGroupContainerView ** manager styli domyślnie przyjmuje style zadeklarowane w SDK, w przypadku użycia przy pomocy SwiftUI konieczne jest przekazanie go jako `.enviromentObject(APStyleManager())` |
| `sizeChanged: @escaping (CGSize) -> Void` | Callback wykorzystywany w implementacji UIKit zwracający informacje o rozmiarze widoku |

### APCardActivationGatewayView / APCardActivationGatewayContainerView

Widok przedstawiający formularz aktywacji karty za pomocą serwisu Autopay. Opcjonalne parametry `customerFirstName` i `customerLastName` umożliwiają wstępne uzupełnienie imienia i nazwiska w formularzu.

Parametr `recurringAction` pozwala wybrać typ rekurencji podczas aktywacji karty. Domyślna wartość `.initWithoutPayment` oznacza aktywację bez płatności. Wartość `.initWithRefund` oznacza aktywację z naliczeniem opłaty konsumenckiej, która zostanie zwrócona klientowi.

Parametr `customPayButtonTitle` pozwala ustawić własny tekst przycisku aktywacji. Jeśli nie zostanie przekazany, SDK użyje tekstu zwróconego dla kanału płatności, a w przypadku jego braku — domyślnego tekstu SDK.

Parametr `customActivationFeeText` pozwala ustawić własną informację o opłacie aktywacyjnej niezależnie od wartości `recurringAction`. Jeśli nie zostanie przekazany, dla `.initWithRefund` SDK wyświetli domyślny tekst z kwotą opłaty i walutą, a dla `.initWithoutPayment` informacja o opłacie nie zostanie wyświetlona.

Publiczny konstruktor

SwiftUI

```swift
init(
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
   )
```
UIKit:

```swift
init(
     apConfig: APConfig,
     orderId: String? = nil,
     customParams: [String: String]? = nil,
     recurringAction: APCardActivationRecurringAction = .initWithoutPayment,
     customPayButtonTitle: String? = nil,
     customActivationFeeText: String? = nil,
     customerFirstName: String? = nil,
     customerLastName: String? = nil,
     styleManager: APStyleManager = APStyleManager(),
     payTappedCallback: APPayTappedCallback? = nil,
     paymentViewCallback: APPPaymentViewCallback? = nil,
     tokenExpiredCallback: APTokenExpiredCallback? = nil,
     sizeChanged: @escaping (CGSize) -> Void
   )
```

#### Opis konstruktora
| atrybut | opis |
| --- | --- |
| `apConfig: APConfig` | Obiekt konfiguracyjny [APConfig](#apconfig) |
| `orderId: String?` | opcjonalny identyfikator transakcji, musi zawierać przynajmniej 1 a maksymalnie 32 znaki z zakresu "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-_", jeśli nie spełni tego kryterium, będzie wygenerowany automatycznie |
| `customParams: [String: String]?` | Tablica indywidualnych parametrów przekazywanych podczas rozpoczęcia transakcji |
| `recurringAction: APCardActivationRecurringAction` | Określa sposób inicjacji płatności rekurencyjnych. Domyślnie `.initWithoutPayment` |
| `customPayButtonTitle: String?` | Opcjonalny własny tekst przycisku aktywacji. Ma pierwszeństwo przed tekstem kanału płatności i domyślnym tekstem SDK. |
| `customActivationFeeText: String?` | Opcjonalna własna informacja o opłacie aktywacyjnej, używana niezależnie od wartości `recurringAction`. |
| `customerFirstName: String?` | Imię klienta, umożliwia wstępne uzupełnienie imienia w formularzu aktywacji karty. |
| `customerLastName: String?` | Nazwisko klienta, umożliwia wstępne uzupełnienie nazwiska w formularzu aktywacji karty. |
| `styleManager: APStyleManager` | W przypadku użycia **APCardActivationGatewayContainerView** manager styli domyślnie przyjmuje style zadeklarowane w SDK, w przypadku użycia przy pomocy SwiftUI konieczne jest przekazanie go jako `.enviromentObject(APStyleManager())` |
| `payTappedCallback: APPWebViewCallback` | Callback zwracający dane niezbędne do realizacji akcji przez aplikację, wywoływany jest w momencie kliknięcia przycisku płatności, wykorzystywany w wariancie (I)  |
| `paymentViewCallback: APPPaymentViewCallback?` | Callback wywoływany w momencie zakończenia operacji aktywacji karty płatniczej, wykorzystywany w wariancie (II) |
| `tokenExpiredCallback: APTokenExpiredCallback?` | Callback wywoływany gdy SDK wykryje wygaśnięty token, zwraca obiekt błędu `APError` |
| `sizeChanged: @escaping (CGSize) -> Void` | Callback wykorzystywany w implementacji UIKit zwracający informacje o rozmiarze widoku |

📌 Ważne: W zależnośći od tego czy zostanie przekazany `payTappedCallback` czy `paymentViewCallback` SDK realizuje różne scenariusze, jeśli planujesz przetwarzać transakcje po stronie aplikacji nie przekazuj `paymentViewCallback` do modelu danych oraz adekwatnie jeśli chcesz aby SDK przeprowadziło pełny proces transakcji nie przekazuj `payTappedCallback`.

{% hint style="warning" %}
Jeśli token wygaśnie, należy zablokować interfejs użytkownika, pobrać nowy token, zaktualizować go w obiekcie configuracyjnym `APConfig` metodą `setToken(token: String)`, odblokować interfejs i pozwolić użytkownikowi na kontynuowanie płatności.
{% endhint %}

### WebView / WebViewContainerView

Widok służący do obsługi strony przekierowania po dokonaniu płatności. Wyposażony jest w dodatkowe interfejsy JavaScript’owe i dodatkową metodę aktualizującą url pozwalając na reagowanie na zdarzenia wynikające z serwisu Autopay w trakcie dokończenia transakcji.

Publiczny konstruktor

```swift
init(
     url: URL,
     transactionCallback: @escaping APPWebViewCallback,
     sizeChanged: @escaping (CGSize) -> Void
   )
```
#### Opis konstruktora
| atrybut | opis |
| --- | --- |
| `url: URL ` | URL który ma zostać otwarty w webView np *redirectUrl* |
| `transactionCallback: @escaping APPWebViewCallback` | Callback wywoływany w momencie zakończenia płatności w komponencie WebView. |
| `sizeChanged: @escaping (CGSize) -> Void` | Callback wykorzystywany w implementacji UIKit zwracający informacje o rozmiarze widoku |

## Callbacki

### APPPaymentViewCallback

Callback wywoływany w momencie zakończenia po stronie SDK procesu płatności w komponencie `APGatewayListView`. Możliwa konieczność kontynuowania w WebView w przypadku gdy płatność tego wymaga.

| wartość | opis |
| --- | --- |
| `result: APTransaction?` | Rezultat płatności. |
| `error: APError?` | Błąd płatności. |

### APPWebViewCallback

Callback wywoływany w momencie zakończenia płatności w komponencie WebView. Callback może zwrócić zarówno status jak i bład w postaci nil ponieważ jest to wstępna informacja o statusie transakcji. Dla potwierdzenia rezultatu należy skorzystać z metody `getTransactionStatus(orderId: String)` z klasy `Autopay`

| wartość | opis |
| --- | --- |
| `result: APResult?` | Status płatności. |
| `error: APError?` | Błąd płatności. |

### APPayTappedCallback

Callback wywoływany w momencie kliknięcia przycisku płatności podczas gdy korzystamy z indywidualnych kontrolek, w celu przekazania informacji jaką płatność powinna zeralizować aplikacja.

| wartość | opis |
| --- | --- |
| `gatewayItem: APGatewayItem` | Określa jaki kanał płatności oraz grupa została wybrana. |
| `transactionData: APTransactionData` | Obiekt wymagany do wykonania transakcji. |

### APCustomerFeeDidUpdatedCallback

Callback wywoływany w momencie aktualizacji opłaty konsumenckiej.

| wartość | opis |
| --- | --- |
| `customerFee: APCustomerFee` | Obiekt opłaty konsumenckiej. |
 
### APTokenExpiredCallback

Callback wywoływany w momencie gdy SDK wykryje wygaśnięty token.

| wartość | opis |
| --- | --- |
| `error: APError?` | Obiekt błędu wygaśniętego tokenu |
 
 
## Enumy

### APEnvironmentEnum

 Rodzaj środowiska wymagany podczas inicjalizowania `APConfig`.

| wartość | opis |
| --- | --- |
| `prod` | Adres środowiska produkcyjnego Systemu Płatności Online BM [https://pay.autopay.eu](https://pay.autopay.eu). |
| `dev` | Adres środowiska deweloperskiego Systemu Płatności Online BM [https://testpay.autopay.eu](https://testpay.autopay.eu). |

### APButtonStyleType

Enum reprezentujący styl przycisku wykorzystywany podczas inicjalizowania `APButtonStyle`. Zawiera domyślne wartości dla danego stylu przycisku. 

| Wartość | Opis |
|---|---|
| primary | Reprezentuje przycisk główny (wypełniony) w SDK |
| secondary | Reprezentuje przycisk dodatkowy (obramowany) w SDK |
| tertiary | Reprezentuje przycisk pomocniczy (obramowany) w SDK |

### APErrorEnum

Błąd zwracany przez SDK. Może dotyczyć transakcji, komunikacji z Systemem Płatności Online BM bądź wewnętrznych błędów SDK.

| wartość | wartość z API | opis |
| --- | --- | --- |
| `insufficientStartAmount` |`INSUFFICIENT_START_AMOUNT` | Niedozwolona kwota transakcji |
| `bankDisabled` | `BANK_DISABLED` | Bank z którego próbujesz dokonać transakcji jest obecnie niedostępny. |
| `blockMultipleTransactions` | `BLOCK_MULTIPLE_TRANSACTIONS` | Zablokowano próbę wykonania wielu transakcji z tym samym numerem zamówienia |
| `blockPaidTransactions` | `BLOCK_PAID_TRANSACTIONS` | Transakcja o podanym numerze (orderId) została już opłacona. |
| `outdatedError` | `OUTDATED_ERROR` | Transakcja przeterminowana (czas płatności upłynął). |
| `internalServerError` | `INTERNAL_SERVER_ERROR` | Wewnętrzny błąd serwera |
| `unexpectedError` | `UNEXPECTED_ERROR` | Niespodziewany błąd |
| `unexpectedFormatError` | `UNEXPECTED_FORMAT_ERROR` | Niespodziewany format |
| `errFieldNotFound` | `ERR_FIELD_NOT_FOUND` | Brak wymaganego parametru. |
| `errBadClientSource` | `ERR_BAD_CLIENT_SOURCE` | Błąd ogólny. |
| `nrParametersError` | `NR_PARAMETERS_ERROR` | Błędna liczba parametrów |
| `transactionOutdated` | `TRANSACTION_OUTDATED` | Transakcja nieaktualna |
| `linkValidityTimeOutdated` | `LINK_VALIDITY_TIME_OUTDATED` | Odnośnik do transakcji przekroczył swój czas ważności |
| `transactionValidityTimeOutdated` | `TRANSACTION_VALIDITY_TIME_OUTDATED` | Przekazany czas ważności transakcji jest czasem przeszłym |
| `multiplyTransaction` | `MULTIPLY_TRANSACTION` | Wystąpiła więcej niż jedna transakcja o tym samym identyfikatorze |
| `transactionCanceled` | `TRANSACTION_CANCELED` | Transakcja anulowana |
| `multiplyPaidTransaction` | `MULTIPLY_PAID_TRANSACTION` | Wystąpiła więcej niż jedna opłacona transakcja o tym samym identyfikatorze |
| `bankTemporaryMaintenance` | `BANK_TEMPORARY_MAINTENANCE` | Bank jest tymczasowo niedostępny. Prawdopodobnie z powodu prac konserwacyjnych |
| `startAmountOutOfRange` | `START_AMOUNT_OUT_OF_RANGE` | Początkowa kwota transakcji jest poza dozwolonym zakresem |
| `nonAccountedLimitExceeded` | `NON_ACCOUNTED_LIMIT_EXCEEDED` | Przekroczono limit rozpoczętych transakcji |
| `parsingError` | `PARSING_ERROR` | Błąd parsowania |
| `emptyTransactionError` | `EMPTY_TRANSACTION_ERROR` | Pusta transakcja |
| `notConfirmedError` | `NOT_CONFIRMED_ERROR` | Operacja nie powiodła się. |
| `connectionError` | `CONNECTION_ERROR` | Błąd połączenia internetowego. |
| `generalError` | `GENERAL_ERROR` | Błąd ogólny |
| `ticketUsed` | `TICKET_USED` | Podany kod został już wykorzystany. |
| `wrongTicket` | `WRONG_TICKET` | Podano nieprawidłowy kod. |
| `ticketExpired` | `TICKET_EXPIRED` | Podany kod wygasł. |
| `emptyGatewaysError` | Błąd wewnętrzny | Brak kanałów płatności |
| `invalidUrlError` | Błąd wewnętrzny  | Niepoprwanie skonfigurowany url |
| `paywayNotFound` | `PAYWAY_NOT_FOUND` | Wybrany kanał płatności jest nieaktywny. |

### APRecurringActionEnum

 Pole wymagane dla płatności automatycznych, określające możliwe akcje na płatności automatycznej.

| wartość | opis |
| --- | --- |
| `initWithPayment` | Aktywacja płatności automatycznej wraz z opłatą za towar/usługę. |
| `initWithRefund` | Aktywacja płatności automatycznej, a następnie zwrot wpłaty. |
| `auto` | Płatność cykliczna (obciążenie bez udziału Klienta). |
| `deactivate` | Dezaktywacja płatności automatycznej. |
| `unknown` | Nieznana wartość. |

### APCardActivationRecurringAction

Pole wykorzystywane do określenia sposobu rekurencji w widoku aktywacji karty płatniczej.

| wartość | opis |
| --- | --- |
| `initWithoutPayment` | Aktywacja karty bez pobierania opłaty. |
| `initWithRefund` | Aktywacja karty z pobraniem opłaty, która następnie jest zwracana. |

### APGatewayType

 Typ kanału płatności oparty na polu `gatewayId`. Dostępne typy kanałów płatności są zależne od konfiguracji dla danego serwisu (`serviceId`).

| wartość | opis |
| --- | --- |
| `blik` | Kanał płatności typu BLIK. |
| `card` | Kanał płatności typu karta płatnicza. |
| `autoPaymentCard` | Kanał płatności typu karta płatnicza (z opcją włączenia płatności automatycznej). |
| `otp` | Kanał płatności typu odroczony termin płatności. |
| `masterPass` | Kanał płatności typu Master Pass. |
| `googlePay` | Kanał płatności typu Google Pay. |
| `visaCheckout` | Kanał płatności typu Visa Checkout. |
| `visaMobile` | Kanał płatności typu Visa Mobile. |
| `applePay` | Kanał płatności typu Apple Pay. |
| `undefined(id: Int)` | Niezdefiniowany typ kanału płatności. |

### APGatewayGroupType

 Typ grupy z kanałami płatności. Dostępne typy grup są zależne od konfiguracji dla danego serwisu (`serviceId`).

| wartość | opis |
| --- | --- |
| `card` | Grupa dla kanałów płatności typu karta płatnicza |
| `visa_mobile` | Grupa dla kanałów płatności typu Visa Mobile. |
| `bnpl_blik` | Grupa hybrydowa zawierająca sztuczne grupowania metod z różnych typów stworzone pod konkretne wymagania kluczowych klientów |
| `auto` | Grupa dla kanałów płatności typu automatyczna płatność kartą płatniczą / aktywacja karty płatniczej |
| `installments` | Grupa dla kanałów płatności ratalnych u wybranych dostawców |
| `auto_blik` | Grupa hybrydowa zawierająca sztuczne grupowania metod z różnych typów stworzone pod konkretne wymagania kluczowych klientów  |
| `pbl` | Grupa dla kanałów płatności umożliwających płacenie bezpośrednio z linka z uzupełnionymi danymi płatności |
| `fr` | Grupa dla kanałów płatności z danymi do "szybkiego" przelewu, które użytkownik musi sam wprowadzić we własnym banku aby zrealizować transakcje |
| `bnpl` | Grupa kanałów buy now pay layer - metody płatności umożliwiające dokonanie zakupu bez konieczności płatności w danym momencie |
| `wallet` | Grupa wirtualnych portfeli np. Apple Pay |
| `blik` | Grupa dla kanałów płatności typu BLIK. |
| `apple_pay` | Grupa dla kanału płatności Apple Pay. |
| `google_pay` | Grupa dla kanału płatności Google Pay. |
| `undefined(type: String)` | Niezdefiniowany typ grupy. |

### APGatewayState

Enum reprezentujący stan dostępności kanału.

| Wartość | Opis |
|---|---|
| `enabled` | Kanał dostępny |
| `temporaryDisabled` | Kanał chwilowo niedostępny (np. z powodu prac po stronie banku) |
| `disabled` | Kanał niedostępny (usługa zawieszona na dłuższy okres) |

### APPaymentStatus

Enum reprezentujący rezultat transakcji. 

| Wartość | Opis |
|---|---|
| success | Poprawna autoryzacja transakcji. |
| successMany | Wielokrotnie opłacona transakcja. |
| pending | Transakcja oczekuje na opłacenie. |
| failure | Błąd transakcji. |

### APRequestDataParamKey

Enum typu String reprezentujący klucze parametrów do stworzenia transakcji `APTransactionData`

| Wartość |
|---|
| versionSDK |
| messageId |
| currencies |
| serviceId |
| currency |
| amount |
| gatewayId |
| language |
| orderId |
| customerEmail |
| customerPhone |
| products |
| authorizationCode |
| recurringAcceptanceState |
| recurringAcceptanceId |
| recurringAcceptanceTime |
| recurringAction |
| paymentToken |
| walletType |
| acceptanceIdSuffix |
| acceptanceStateSuffix |
| acceptanceTimeSuffix |

## Wyjątki

### APConfigurationError

Wyjątek informujący o błędnej konfiguracji klasy `Autopay`. Może zostać rzucony w przypadku **niepoprawnych** bądź **pustych argumentów** przesyłach w inicjalizatorach oraz metodach.

| wartość | opis |
| --- | --- |
| `unparsableTokenError` | Nieprawidłowy format tokena. |
| `authorizationEncryptionError` | Problem z autoryzacją requestu. |
| `invalidUrlError` | Niepoprawny url. |
