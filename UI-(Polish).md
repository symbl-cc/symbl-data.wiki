## Tłumaczenie interfejsu

Etykiety interfejsu strony Unicode Table opisane są w pliku `interface.txt` w odpowiednim folderze.
Np.: `loc/pl/interface.txt` dla polskiej wersji interfejsu.

Format pliku `interface.txt`:
```plain
title           : Unicode character table
search          : Character search
find            : Find
example         : Example
example_text    : hammer and sickle
about           : About
```

Wpierw klucz potem tłumaczenie frazy.

By przetłumaczyć interfejs do nowego języka musisz skopiować `loc/en/interface.txt` do odpowiedniego folderu a potem tłumaczyć tekst po dwukropkach.

Łamanie linii (wstawianie znaku końca linii) jest niedozwolone (jeśli musisz wpisać długi tekst, spójrz poniżej).
Linie rozpoczynane `#` to komentarze - są one ignorowane, podobnie jak puste linie.

You can use placeholders in your phrases (e.g. `%s`). 

Na przykład:
```plain
search_total: Total: %s
```
This phrase shows the number of characters that were found on the search page. `%s` is replaced by this number. When you translate phrases like this, you should keep the placeholder and put it to the correct part of the sentence.


## Bloki tłumaczeń

Długie teksty wymagające tłumaczenia przechowywane są w folderze `blocks`. Np., rosyjska wersja strony "About" znajduje się tu: `/loc/ru/blocks/about.txt`.