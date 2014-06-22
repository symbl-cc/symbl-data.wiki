## Search by website

We use search engine called [Sphinx](http://sphinxsearch.com) for indexing database content.

The character data are searchable: 
* title (current language and English)
* section
* decimal and hexadecimal codes
* character sets to which it belong
* other data

The additional files that you can use to customize your search:

## `entities.txt` and `specs.txt`

These two files are described in [[main data files|Data-(English)]]. With their help, you can search by HTML-entities ([&amp;beta;](http://unicode-table.com/en/search/?q=%26beta%3B)) and control characters ([\t](http://unicode-table.com/en/search/?q=\t)).

## Synonyms of characters

In ([[localisation files|Localisation-(English)]], section "The names of characters") you can specify synonyms for each character:

```plain
00A9 : Copyright : (с)
2122 : Trade mark sign : tm
```

## Word forms and lists of stop words

In localisation folder are located folder `morph` with files `wordforms.txt` and `stopwords.txt`.

The format of these files are described in documentation of Sphinx: [wordforms](http://sphinxsearch.com/docs/2.0.6/conf-wordforms.html), [stopforms](http://sphinxsearch.com/docs/2.0.6/conf-stopwords.html).

Example `loc/ru/morph/wordforms.txt`:
```plain
phone > telephon
```