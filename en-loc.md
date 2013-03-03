## Localisation files

Localisation files are located in separate folders:

 * `loc/ru` — Russian localisation files
 * `loc/en` — English localisation files
 * etc

Format of files (for example `sections.txt`):
```plain
# Sections l19n

control-character  : Control character
basic-latin        : Basic Latin
latin-1-supplement : Latin-1 Supplement
latin-extended-A   : Latin extended A
latin-extended-B   : Latin extended B
ipa-extensions     : IPA Extentions
```

First — section key (see [[Main data files|en-data]]).
Than — translation to a language

Lines begining from `#` are comments and been ingrored. Empty lines are ignored as well.

## Inheritance from English

In the absence of translation any language (for example, in `/loc/ru/sections.txt` no `basic-latin`), the title is taken from the English.

## The list of files with the names of objects

 * `sections.txt` — section names
 * `sets.txt` — sets names
 * `types.txt` — types of sections
 * `languages.txt` — language names
 * `countries.txt` — country names

## The names of characters

The names of characters are located in `symbols` folder, divided into files of 256 characters.

The file format is the same: «hexadecimal character: name»
```plain
2A00 : N-ary circled dot operator
2A01 : N-ary circled plus operator
2A02 : N-ary circled times operator
2A03 : N-ary union operator with dot
2A04 : N-ary union operator with plus
2A05 : N-ary square intersection operator
2A06 : N-ary square union operator
2A07 : Two logical and operator
```

Character with Unicode number `1F25` should located in `symbols/1F00.txt`.

Также в этом файле могут указываться синонимы, отделённые от заголовка двоеточием:
```
00A9 : Знак авторского права : копирайт, copyright
```

Заголовком символа `00A9` будет «Знак авторского права».
Строка же "Копирайт, (с)" является списком синонимов и используется в [[поиске|ru-search]].

## Описание разделов

Текстовые описания разделов (выводится на странице раздела) находится в каталоге `sections`.
Каждому разделу свой файл.
Например, `loc/de/sections/cyrillic.txt` - описание кириллицы на немецком языке.

## Описания символов

Аналогично описаниям разделов.

`loc/ru/symbols-desc/0185.txt` — описание символа с шестнадцатиричным кодом `0185` на русском языке.

## Остальное

Кроме того, в каталогах локализаций присутствуют файлы, описанные на других страницах

 * [[Перевод интерфейса|ru-ui]]
 * [[Настройки поиска|ru-search]]
