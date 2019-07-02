Zgodnie z projektem posiadamy 6 rodzajów przycisków.
* Primary Button - przycisk główny
* Secondary Button - przycisk poboczny
* Primary Outline Button - przycisk główny z obramowaniem
* Secondary Outline Button - przycisk poboczny z obramowaniem
* Primary Small Button - mały przycisk główny
* Secondary Small Button - mały przycisk poboczny

***

Użycie danego przycisku następuje po wysłanie odpowiedniego propsa w deklaracji komponentu. Aby zadeklarować użycie przycisku należy w odpowiednim miejscu napisać
`<Button btnValue="Tekst w buttonie" btnClass="btn--właściwość" />`
Gdzie:
* Button - jest to nazwa stała dla każdego rodzaju przycisku. Tak zadeklarowany komponent automatycznie doda się z klasą "btn" przypisaną na sztywno do przycisku.
* btnValue - jest to właściwość której nazwa jest stała i trwale przypisana do komponentu przycisku (nie zmieniamy jej). W tej właściwości wpisujemy wartość którą Button ma pokazać w środku jako tekst ("Tekst w buttonie").
* btnClass - jest to właściwość której nazwa jest stała i trwale przypisana do komponentu przycisku (nie zmieniamy jej). W tej właściwości wpisujemy klasę styli do odpowiadającego w projekcie designu przycisku. Klasy te to:
`btn--primary
 btn--secondary
 btn--primaryOut
 btn--secondaryOut
 btn--primarySmall
 btn--secondarySmall
`

Wszystkie przyciski posiadają swoje ustandaryzowane style i nie wymagają żadnej ingerencji ze strony programistów dlatego zalecane jest nie edytowanie pliku button.scss (src/assets/style/button.scss).

Komponenty przycisków zostały tak zaprojektowane aby nie wymagały żadnej ingerencji ze strony programisty, tyczy się to również właściwości "import". Przyciski są przypisane do komponentów globalnych dlatego jedyna deklaracja wymagana do użycia przycisku jest przedstawiona powyżej.