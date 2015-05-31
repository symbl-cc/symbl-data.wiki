## Wyszukiwarka na stronie

Naszą wyszukiwarkę zasila [Sphinx](http://sphinxsearch.com), który indeksuje zawartość naszej bazy danych.

Można wyszukiwać po: 
* tytule (w bieżącym języku i po angielsku)
* sekcji
* kodach: dziesiątkowym i szesnastkowym
* zestawach znaków, do których dany znak należy
* innych danych

Dalszemu dostosowaniu wyszukiwania służą dodatkowo pliki:

## `entities.txt` oraz `specs.txt`

Obydwa te pliki są opisane w [[głównych danych|Data-(English)]]. Z ich pomocą, możesz wyszukiwać po encjach HTML (np. [`&amp;beta;`](http://unicode-table.com/en/search/?q=%26beta%3B)) jak i po znakach kontrolnych (np. [`\t`](http://unicode-table.com/en/search/?q=\t)).

## Synonimy znaków

W ([[tłumaczeniach|Localisation-(English)]], sekcja "Nazwy znaków") możesz podać synonimy dla każdego znaku:

```plain
00A9 : Copyright : (с)
2122 : Trade mark sign : tm
```

## Word forms and lists of stop words

W katalogu z tłumaczeniami jest podkatalog `morph` z plikami `wordforms.txt` oraz `stopwords.txt`.

Format tychże opisany jest w anglojęzycznej dokumentacji do Sphinxa:
* [wordforms](http://sphinxsearch.com/docs/2.0.6/conf-wordforms.html)
* [stopwords](http://sphinxsearch.com/docs/2.0.6/conf-stopwords.html)

Np. `loc/ru/morph/wordforms.txt`:
```plain
phone > telephon
```