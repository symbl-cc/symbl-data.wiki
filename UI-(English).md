## Localisation of interface

Texts used in interface of the website are discribed in files of localisation: `interface.txt`.
For example, `loc/ru/interface.txt` — Russian interface localisation.

Format of the file `interface.txt`:
```plain
title           : Unicode character table
search          : Character search
find            : Find
example         : Example
example_text    : hammer and sickle
about           : About
```

First — a key of phrase, then a phrase.

To translate interface of website into a new language you have to copy `loc/en/interface.txt` to the folder of the language and translate strings appearing after the colon.

Line breaks are not allowed (if you need a long text - see the next item).
Lines beginning with `#` are comments and been ignored. Blank lines are also ignored.

You can use placeholders in your phrases `%s`. 

For example:
```plain
search_total: Total: %s
```
This phrase shows the number of characters which was found on the search page. `%s` replaces by this number. When you translate phrases like this, you should keep placeholder and put it to the correct part of sentence.


## Block of localisation

Big texts wich need to be translate are stored in folder `blocks`. For example, Russian version of the page "About" is located here: `/loc/ru/blocks/about.txt`.
