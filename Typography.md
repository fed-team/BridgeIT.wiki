Czcionki i ich wielkości zostały ustandaryzowane i główną jednostką z którą będziemy pracować przy czcionkach i tekstach jest rem.

Wielkość czcionki na stałe przypisana do projektu wynosi 10px (62.5%) aby ułatwić pracę innym programistom używająć jednostki REM.

Dla przykładu, gdy w projekcie mamy aby dany paragraf posiadał wielkość 20px w font-size dodajemy 2rem (2 * 10px).
1rem symbolizują bazową wartość wielkości czcionki jaką jest 10px. Inne przykłady:
* 1.5rem = 15px
* 2.4rem = 24px
* 30rem = 300px

***

W projekcie posiadamy dwie główne czcionki
* Poppins
* Roboto

Do całego projektu globalnie przypisana jest czcionka Poppins, dlatego jeżeli w projekcie będzie ona wykorzystana, w kodzie nie trzeba jej dodatkowo implementować. Dopiero gdy projekt wymaga użycia czcionki Roboto, dopiero wtedy do danego elementu dodajemy `font-family: "Roboto", sans-serif;`