# Wizja projektu

## Autorzy:
* Jakub Kos
* Mateusz Najdek
* Kevin Pietrzyk

## Gry:
* Hexahedral 
* Coil
* Tower Building

## Wizja
Głównym celem naszego projektu jest stworzenie gier w formie działających komponentów z wcześniej zaimplementowanym serwerem w oparciu o wspólnie ustalony interfejs komunikacji. Komunikacja między wcześniej wspomnianymi częściami całego systemu odbywać się będzie przy pomocy strony webowej, będącej frontendem dla wcześniej wspomnianego serwera, na którym znajdować się będą docelowo zaimplementowane gry.

### Hexahedral 

Pierwszy z komponentów będzie obsługiwał komunikację z grą hexahedral https://github.com/mminer/hexahedral . Hexahedral jest grą logiczną, która polega na schowaniu określonych klocków przy użyciu ograniczonych kroków. Gra będzie zwracać output czy udało się przejść dany poziom, w odpowiednim czasie, a wynik zostanie przesłany do serwera. Poziomy trudności będą zależne od wieku gracza i będą modyfikować wielkość planszy:
 * Easy - 2x2 3x3
 * Medium - 4x4
 * Hard - 5x5

Wynik = <liczba punktów> - <ilość prób> * 5 + <pozostały czas>%

Zmiany w scenariuszu:
- za zrobienie zagadki 10 pkt
- na zagadkę przeznaczona będzie określona ilość czasu
- ilość prób rozwiązania zagadki obniży liczbę punktów

Zmiany w grafice:
- tło białe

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

### Tower Building

Trzeci z komponentów będzie obsługiwał komunikację z grą Tower Building
https://github.com/iamkun/tower_game, która jest grą typu zręcznościowego, gdzie użytkownik stara się upuścić kolejne elementy wieży w odpowiednim czasie, tak aby każdy kolejno upuszczany spadł prawidłowo na poprzednio upuszczony, budując w ten sposób jak najwyższą wieże.

Maksymalną liczbę punktów do zdobycia będzie 1000 (co odpowiada wysokości wieży na maksymalnie 40 pięter).
25 punktów za prawidłowo upuszczony element wieży.
50 punktów za perfekcyjnie upuszczony element wieży.

Wynik = <liczba punktów> / 1000

Zmiany w scenariuszu:
- zmiana ilości dostępnych pomyłek (tak zwanych żyć)

Zmiany w grafice:
- ewentualne białe tło
- przetłumaczenie i przerobienie komponentów gry z chińskiego na angielski


