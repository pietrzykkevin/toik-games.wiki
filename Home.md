# Wizja projektu

## Autorzy:
* Jakub Kos
* Mateusz Najdek
* Kevin Pietrzyk

## Gry:
* Breaklock
* Coil

## Wizja
Głównym celem naszego projektu jest stworzenie gier w formie działających komponentów z wcześniej zaimplementowanym serwerem w oparciu o wspólnie ustalony interfejs komunikacji. Komunikacja między wcześniej wspomnianymi częściami całego systemu odbywać się będzie przy pomocy strony webowej, będącej frontendem dla wcześniej wspomnianego serwera, na którym znajdować się będą docelowo zaimplementowane gry.

### Breaklock

Pierwszy z komponentów będzie obsługiwał komunikację z grą Breaklock https://github.com/maxwellito/breaklock . Breaklock jest połączeniem gry Mastermind i Androidowej blokady ekranu opartej na wzorcu. Gra będzie zwracać output czy udało się przejść dany poziom, w odpowiednim czasie, a wynik zostanie przesłany do serwera. Poziomy trudności będą modyfikować ilość punktów we wzorcu:
 * Easy - 4 punkty
 * Medium - 5 punktów
 * Hard - 6 punktów

### Coil

Drugi z komponentów będzie obsługiwał komunikację z grą Coil
https://github.com/leereilly/Coil, gdzie użytkownik będzie starał się zamknąć wszystkie niebieskie kule zanim wybuchnął a zarazem unikał zamknięcia czerwonych kul.

Maksymalną liczbę punktów do zdobycia będzie 150 (w czasie rozgrywki pojawi się 50 niebieskich kul w różnych odstępach czasu).
Po 1 punkcie dostaje się za zamknięcie jednej niebieskiej kuli.
Za zamknięcie czerwonej kuli dostaje się -3 punkty.

Wynik = <liczba punktów> / 150

Zmiany w scenariuszu:
- zamknięcie niebieskiej kuli daje 1 punkt
- zamknięcie czerwonej kuli daje -3 punkty
- brak bonusów za zamknięcie większej ilości niebieskich kul naraz
- brak bonusów za zamknięcie paru kul niebieskich pod rząd
- brak bonusów za zamknięci kuli w stanie 'tykającej bomby'

Zmiany w grafice:
- tło białe
- wyświetlanie wyniku odpowiadającej podanej punktacji




