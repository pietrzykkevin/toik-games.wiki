# Wizja projektu

## Autorzy:
* Jakub Kos
* Mateusz Najdek
* Kevin Pietrzyk

## Gry:
* Breaklock
* React simon-says

## Wizja
Głównym celem naszego projektu jest stworzenie gier w formie działających komponentów z wcześniej zaimplementowanym serwerem w oparciu o wspólnie ustalony interfejs komunikacji. Komunikacja między wcześniej wspomnianymi częściami całego systemu odbywać się będzie przy pomocy strony webowej, będącej frontendem dla wcześniej wspomnianego serwera, na którym znajdować się będą docelowo zaimplementowane gry.

### Breaklock

Pierwszy z komponentów będzie obsługiwał komunikację z grą Breaklock https://github.com/maxwellito/breaklock . Breaklock jest połączeniem gry Mastermind i Androidowej blokady ekranu opartej na wzorcu. Gra będzie zwracać output czy udało się przejść dany poziom, w odpowiednim czasie, a wynik zostanie przesłany do serwera. Poziomy trudności będą modyfikować ilość punktów we wzorcu:
 * Easy - 4 punkty
 * Medium - 5 punktów
 * Hard - 6 punktów

### React simon-says

Drugi z komponentów będzie obsługiwał komunikację z grą React simon-says
https://github.com/weslleyaraujo/react-simon-says, gdzie użytkownik będzie naśladował wybierany w poprawnej kolejności ciąg przycisków. Ciąg przycisków jest w każdej rundzie taki sam powiększony się o 1 na końcu.  W zależności od wieku, będzie większa ilość kolejnych rund, które trzeba pokonać by wygrać grę.

 * [0-10] - 13 rund
 * [11-16] - 18 rund
 * [16+] - 25 rund
