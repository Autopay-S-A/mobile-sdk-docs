# Migracja z poprzednich wersji

W pierwszym kroku usuwamy stary framework z sekcji **Framework, Libraries and Embedded Content**.  Dodanbie nowej wersji biblioteki jest możliwe za pomocą SPM lub Cocoapods opisane szczegółowo w sekcji:
[1.1 Instalacja przez Swift Package Manager (SPM)](README.md#id-1.1-instalacja-przez-swift-package-manager-spm) lub 
[1.2 Instalacja przez CocoaPods](README.md#id-1.2-instalacja-przez-cocoapods)

Najważniejsze aspekty migracji:

- Aby użyć SDK należy zaimportować SDK za pomocą `import AutopaySdk`
- Główny obiekt Autopay inicjalizuje się podobnie jak w poprzednim SDK za pomocą APConfig. APConfig przy inicjalizacji dodatkowo wymaga parametru applePayMerchantId, który również powinien być ustawiony w konfiguracji projektu w sekcji capability. Dodatkowe parametry, które pojawiły się w obiekcie APConfig to: `contextPath`,`currencies`, `countryCode`, `defaultRegulationsCode`, `regulationsHidden`, `useWebBlik`. Szczegółowy opis konfiguracji obiektu znajduje się w sekcji [Przygotowanie obiektu APConfig.](README.md#przygotowanie-obiektu-apconfig)
- Widok *APGatewayCategories* został zastąpiony widokami `APGatewayListView` oraz `APGatewayListContainerView`, można używać w zależności od tego czy aplikacja pisana jest z użyciem technologii SwiftUI, czy przy użyciu UIKit. Widoki te prezentują pełną liste grup z wszystkimi kanałami płatności, wyświetlaniem regulaminów i dokonywaniem płatności. Wszystkie widoki są napisane w technologii SwiftUI, *APGatewayListContainerView* oraz jemu podobne są jedynie opakowaniem wiodku SwiftUI do użytku bezpośrednio w UIKit. Opakowanie można również wykonać samodzielnie np korzystając ze sposobu opisanego w artykule: [https://sarunw.com/posts/swiftui-view-as-uiview/](https://sarunw.com/posts/swiftui-view-as-uiview/)
- Widok APTransactionView został zastąpiony widokiem `WebView`.
- Widoki tj.
    - *APApplePayView* zastąpiono `APApplePayGatewayView` oraz `APApplePayGatewayContainerView`
    - *APBlikView* zastąpiono `APBlikGatewayView` oraz `APBlikGatewayContainerView`
    - *APBankTransferGridView* zastąpiono `APGenericGroupView` oraz `APGenericGroupContainerView`
    - *APPaymentCardView* zastąpiono `APCardGatewayView` oraz `APCardGatewayContainerView`
    - *APPaymentCardActivationView* zastąpiono `APCardActivationGatewayView` oraz `APCardActivationGatewayContainerView`
	- *APGatewayCategoriesView* został usunięty, można go zastąpić konkretnym widokiem kanału płatności lub widokiem generycznym `APGenericGatewayView / APGenericGatewayContainerView`.
- Metody obiektu Autopay do bezpośredniej komunikacji z API są typu async i nie mają już callbacków 
- Stylizacja widoków odbywa się za pomocą przekazania obiektu `APStyleManager` jako `environmentObject` w przypadku SwiftUI oraz podczas inicjalizacji widoku w przypadku UIKit
- Proponowany scenariusz użycia SDK:
	1. Skonfigurowanie `APConfig`
	2. Skonfigurowanie `APGatewayBaseViewModelData`
	3. Osadzenie `APGatewayListView`
	4. W przypadku gdy chcemy samodzielnie wykonać zapytanie transakcji przekazujemy do modelu `APGatewayBaseViewModelData` *payTappedCallback* następnie musimy rozpocząć transakcje wywołując `Autopay.startTransaction` przy użyciu transactionData otrzymanego w *payTappedCallback*
	5. Można też pominąć punkt numer 3. przekazując do modelu `APGatewayBaseViewModelData` *paymentViewCallback*, otrzymamy wtedy automatycznie obiekt `APTransaction` nie wywołując `Autopay.startTransaction`. W przypadku gdy chcemy zlecić wykonanie tego zapytania SDK, *payTappedCallback* musi być nil
	6. W odpowiedzi na `Autopay.startTransaction` lub w *paymentViewCallback* (w zależności od wybranego sposobu) otrzymamy obiekt `APTransaction` w którym jest redirectUrl
	7. Wyświetlenie WebView z redirectUrl (jako parametr przyjmuje również transactionCallback)
	8. Po zakończeniu transakcji w *transactionCallback* zostanie zwrócony obiekt `APResult` lub obiekt `APError`. Następnie można rozpoczać sprawdzanie statusu płatności za pomocą `Autopay.getTransactionStatus`
