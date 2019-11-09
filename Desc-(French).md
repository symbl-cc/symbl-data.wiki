## Descriptions de caractères et de blocs

Les descriptions pour les caractères et les blocs se trouvent en fichiers différents.

Il y a 3 formats de fichier : texte brut, HTML et balisage d'AxyML. Le format est déterminé par l'extension du fichier.

Par exemple. Une description du bloc cyrillique en langue allemande se trouve dans un des fichiers suivants : 

```
loc/de/blocks/cyrillic.txt
loc/de/blocks/cyrillic.html
loc/de/blocks/cyrillic.axyml
```

Un autre exemple. Une description du caractère U+1F2E en langue anglaise se trouve dans un des fichiers suivants : 

```
loc/en/symbols-desc/1F2E.txt
loc/en/symbols-desc/1F2E.html
loc/en/symbols-desc/1F2E.axyml
```

### Format texte brut

Texte brut sans design visuel et liens. Vous pouvez modifier le texte avec des fins de ligne.

```
This is a character.
This is a history of the character.
```

### HTML

Formattage HTML sans limitation. Cependant, prenez soin de ne pas détruire la mise en page de la page entière.

### AxyML markup

Balisage facile pour modifier le texte comme des codes BB.

```
This text -
is a separate paragraph.

Paragraphs are separated by empty lines.

Easy formatting: [B]bold[/B] и [I]italic[/I].
```

Vous pouvez utiliser des liens :

```
[http://unicode-table.com] - link to website. The text of link is a link itself.
[http://unicode-table.com UT] - The text of link is "UT".
```

OU :

```
[URL http://google.com Google]
```

Vous pouvez aussi créer des liens rélatifs. Les liens rélatifs commencent avec un deux-points :

```
[URL :sets/hearts-symbols Hearts] - link to http://unicode-table.com/en/sets/hearts-symbols/
(if you are in English version).
```

#### Lien aux pages de caractère, pages de bloc etc.

Le tag `[u]` insère un lien à la page du caractère (dans la langue actuelle).

```
[U:1f2e] - link to character 1F2E page. Text of the link is "Ἦ".
[U:1f2e *] - text of the link is "U+1F2E".
[U:1f2e #] - text of the link is: "Greek Capital Letter Eta with Psili and Perispomeni".
[U:1f2e *#] - text of the link is: "U+1F2E: Capital Letter Eta with Psili and Perispomeni".
[U:1f2e Any text] - text of the link is: "Any text"
```

Liens vers les pages de bloc :

```
[BLOCKS:cyrillic] - link to cyrillic block. Text of the link is "Cyrillic".
[BLOCKS:cyrillic Any text] - text of the link is: "Any text".
```

Le tag `[SET]` - pareil pour les ensembles de caractères.

```
[SET:hearts-symbols Hearts]
```