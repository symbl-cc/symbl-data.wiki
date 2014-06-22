## Search by website

We use a search engine called [Sphinx](http://sphinxsearch.com) for indexing our database content.

These character data are searchable: 
* title (both in the current language and in English)
* section
* decimal and hexadecimal codes
* character sets to which the character belongs
* other data

There are additional files that you can use to customize your search:

## `entities.txt` and `specs.txt`

These two files are described in [[main data files|Data-(English)]]. With their help, you can search by HTML-entities (e.g. [`&amp;beta;`](http://unicode-table.com/en/search/?q=%26beta%3B)) and control characters (e.g. [`\t`](http://unicode-table.com/en/search/?q=\t)).

## Synonyms of characters

In ([[localisation files|Localisation-(English)]], section "The names of characters") you can specify synonyms for each character:

```plain
00A9 : Copyright : (с)
2122 : Trade mark sign : tm
```

## Word forms and lists of stop words

In the localisation folder there is a folder called `morph` with the files `wordforms.txt` and `stopwords.txt`.

The format of these files are described in the documentation of Sphinx:
* [wordforms](http://sphinxsearch.com/docs/2.0.6/conf-wordforms.html)
* [stopforms](http://sphinxsearch.com/docs/2.0.6/conf-stopwords.html)

For example `loc/ru/morph/wordforms.txt`:
```plain
phone > telephon
```