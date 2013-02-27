## Files with main data

Files are located in folder `data`:

 * `sections.txt` — Unicode table section
 * `sets.txt` — symbols sets
 * `entities.txt` — mnemonics (e.g. `&copy;`)
 * `types.txt` — sections types (alphabet, abugida)
 * `languages.txt` — sections languages
 * `countries.txt` — sections countries
 * `specs.txt` — control characters (e.g. `\n`)

These files are only for common data (language independent).
All names and descriptions are located in [[localization files|ru-loc]].

## Format of files

For example file `sections.txt`:
```plain
# Sections params

[greek-coptic]
	diap            : 0370:03FF
	type            : alphabet
	languages       : greek, coptic
	countries       : greece

[cyrillic]
	diap            : 0400:04FF
	type            : alphabet
	languages       : russian, ukrainian, bulgarian
	countries       : russia, ukraine, bulgaria, serbia, macedonia, moldova
```

Lines which begin from `#` are comments and been ingrored. Empty lines are ignored as well.

For example two objects: greek alphabet (greek-coptic) and cyrillic.

Section description begin from section key (`cyrillic`) wich is in square brackets.
Then the list of characteristics in the form of “characteristic : value”.

The key of object is used in a several purposes:

 * To link to this object from other files (for example, localisation files).
 * Yo use it as URL. For example: http://unicode-table.com/en/sections/cyrillic/

The key should be unique and consist of lowercase latin characters, numerals or hyphens.

The list of arguments depends on the content. Arguments can be mandatory or optional. The value can be a string or a list of comma-separated values ​​(russian, ukrainian, bulgarian).

Please note, that we  use keys instead of names of counties that can be different in various languages. The keys are defined in the files `languages.txt` and `countries.txt`.

## Sections: `sections.txt`

Arguments:

 * `diap` — the diapason (range) of values in `0370:03FF`. The diapasons of the different sections should not intersect.
 * `type` — type (alphabet, abugida). Corresponds to the type of `types.txt`. Not Required.
 * `languages` — list of language that use. Corresponds to the languages of `languages.txt`. Not Required.
 * `countries` — list of countries that use. Corresponds to the countries of `countries.txt`. Not Required.

## Sets: `sets.txt`

Used for pages http://unicode-table.com/sets/

Arguments:

 * `set` — list of characters from a set

Example:
```plain
[set-abcdef]
    set : a, b, c, d, e, f
```

## Types (`types.txt`)

At the moment arguments are not defined.
So just specified the list of keys.

```plain
[abjad]

[abugida]

[alphabet]
```

## Languages (`languages.txt`)
Similarly `type` have no arguments.

## Countries (`countries.txt`)

Arguments:

 * `map` — coordinates of a point on the map (on a section page). Format `110:75` (`x:y`)

## HTML-entities (`entities.txt`)

For Example, `&copy;` — copyright sign.

The file has a simple format:
```plain
copy     : 169
ordf     : 170
laquo    : 171
not      : 172
```

First — the sequence name (without `&` and `;`). Than — decimal code of character.

At the moment used in a search: http://unicode-table.com/en/search/?q=%26copy%3B

## Control characters (`specs.txt`)

Characters like `\n`, `\t` etc.
The file format is similar to `entities.txt`:

```plain
0: 0
a: 7
b: 8
t: 9
n: 10
v: 11
f: 12
r: 13
```

First — the sequence of characters without slash. Than — decimal code of character.
At the moment used in a search.

## Adding new objects

Please note that you can only refer to existing objects.
For example you want `cyrillic` refers to `lang-unknown`:

```plain
[cyrillic]
	diap            : 0400:04FF
	type            : alphabet
	languages       : russian, ukrainian, bulgarian, lang-unknown
```

You have to create `lang-unknown` in a file `language.txt` and translate it to all languages in localisation files (at least to the English).
