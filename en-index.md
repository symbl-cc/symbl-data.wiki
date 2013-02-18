## Data and unicode-table.com localisation

This is repository of [Unicode Character Table](http://unicode-table.com/en/).

You can help our project with one of the following ways:

 * Translate it to any language
 * Fix bugs
 * Specify and add current data
 * Add new interesting [symbol sets](http://unicode-table.com/ru/sets/)
 * Write articles about symbols, sections, languages and countries
 * Improve website search
 * Or donate :)

## How to make changes

If you know git and have an account on github.com, you can [fork a repo](https://help.github.com/articles/fork-a-repo), make changes and sent `pull request`.

If you have not heard all this words you can easily download [last archive](https://github.com/unicode-table/unicode-table-data/archive/master.zip), make changes and sent to: info@unicode-table.com

In case you want to make rather big work it is better to discuss before with us: info@unicode-table.com.

## Style editing

All data is stored in plain text files. Please note the following requirements:

 * Encoding: UTF-8 (necessarily «without BOM»)
 * Newline (EOL): in a Unix style (one symbol «\n» instead of two as a Windows). See a settings of your text editor.
 * Use 4 Spaces insted of Tab.
 * Try to avoid extra blank lines and spaces at the end.
 * Follow the format of source files.

## Data structure

Repo has two data folders:
`data` — main data files;
`loc` — localisation files.

For example, section «Cyrillic» use a range from `0400` to `04FF`, belong to alphbets and used in a three languages: Russian, Ukranian, Bulgarian. Such data as «range», «type», «languages» и «countries» defined once in a file `data/sections.txt`.

The name of the section in a different languages: «кириллица» (Russian), «cyrillic» (English), «kyrillisch» (Deutch) and descriptions stored in a folder with localisation. 
* `loc/ru/sections.txt` — Rissan localisation,
* `loc/en/sections.txt` — English localisation,
* and so on.

## Localisation files

Each language version corresponds special folder in `loc`: `loc/ru`, `loc/en`, `loc/de`.

If you want to translate website to any language (for example French), you have to create `loc/fr` and put down translations of all files from `loc/en`.

The website uses the following principle: if some data have no translation on a current language, you will show English translation.

## Files formats

 * [[Main data files|ru-data]]
 * [[Localisation files|ru-loc]]
 * [[Interface translation|ru-ui]]
 * [[Search settings|ru-search]]
