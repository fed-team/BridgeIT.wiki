Zgodnie z projektem posiadamy 6 rodzajów przycisków.
* (Primary) Primary Button - przycisk główny
* (Secondary) Secondary Button - przycisk poboczny
* (PrimaryOut) Primary Outline Button - przycisk główny z obramowaniem
* (SecondaryOut) Secondary Outline Button - przycisk poboczny z obramowaniem
* (PrimarySmall) Primary Small Button - mały przycisk główny
* (SecondarySmall) Secondary Small Button - mały przycisk poboczny
***


Wszystkie przyciski posiadają swoje ustandaryzowane style i nie wymagają żadnej ingerencji ze strony programistów dlatego zalecane jest nie edytowanie pliku button.scss (src/assets/style/button.scss).

Dostępna edycja jest jedynie na poziomie wypełnienia przycisku tekstem. Należy zrobić to poprzez wysłanie propsa w trakcie deklaracji komponentu przycisku w komponencie w którym chcemy go umieścić np:

<Primary btnValue="tekst w buttonie" /> Gdzie:

* Primary - jest to zarezerwowana dla danego typu przycisku nazwa (pełna lista wyżej)
* btnValue - jest to nazwa propsa wysyłanego do komponentu przycisku i jest to nazwa stała używana w każdym typie przycisku
* "tekst w buttonie" - tutaj wpisujemy frazę na którą jest zapotrzebowanie w zadaniu np. "Zarejestruj się"

Komponenty przycisków zostały tak zaprojektowane aby nie wymagały żadnej ingerencji ze strony programisty, tyczy się to również właściwości "import". Przyciski są przypisane do komponentów globalnych dlatego jedyna deklaracja wymagana do użycia przycisku jest przedstawiona powyżej.