## Recherche sur le site web

Nous utilisons un moteur de recherche appellé [Sphinx](http://sphinxsearch.com) pour indexer le contenu de notre base de données.

Les données sur les caractères sont recherchables : 
 * titre (dans la langue actuelle et en anglais)
 * section
 * codes decimal et hexa
 * ensembles de caractères auquel le caractère s'appartient
 * d'autres données

Il y a de fichiers additionnels que vous pouvez utiliser pour personnaliser votre recherche :

## `entities.txt` et `specs.txt`

Ces deux fichiers sont décrits dans [[fichiers de données principales|Data-(French)]]. Avec ces deux fichiers, vous pouvez rechercher par entité caractère de HTML (par ex. [`&amp;beta;`](http://unicode-table.com/en/search/?q=%26beta%3B)) et manipuler les caractères de contrôle (par ex. [`\t`](http://unicode-table.com/en/search/?q=\t)).

## Synonymes des caractères

Dans ([[fichiers de localisation|Localisation-(French)]], section "Noms des caractères") vous pouvez spécifier les synonymes pour chaque caractère : 

```plain
00A9 : Copyright : (с)
2122 : Trade mark sign : tm
```

## Formes des mots et listes des mots vides

Dans le dossier de localisation il y un dossier qui s'appelle `morph` avec les fichiers `wordforms.txt` et `stopwords.txt`.

Les formats de ces fichiers sont décrits dans la documentation de Sphinx :
* [formes de mots](http://sphinxsearch.com/docs/2.0.6/conf-wordforms.html)
* [mots vides](http://sphinxsearch.com/docs/2.0.6/conf-stopwords.html)

Par exemple `loc/ru/morph/wordforms.txt`:
```plain
phone > telephon
```