## Opis znaków i bloków

Opisy konkretnych znaków i bloków znajdują się w osobnych plikach.

Wspierane są trzy formaty: prosty tekstowy, HTML lub AxyML.
Format specyfikowany jest przez rozszerzenie pliku.

Na przykład, opisanie bloku `cyrillic` po niemiecku może znajdować się w jednym z następujących plików:

```
loc/de/blocks/cyrillic.txt
loc/de/blocks/cyrillic.html
loc/de/blocks/cyrillic.axyml
```

A znaku U+1F2E po rosyjsku w jednym z następujących:

```
loc/ru/symbols-desc/1F2E.txt
loc/ru/symbols-desc/1F2E.html
loc/ru/symbols-desc/1F2E.axyml
```

### Format tekstowy

Prosty tekst nie wspiera żadnego wizualnego formatowania ani wstawiania odsyłaczy.
Formatowanie tekstu osiągasz przez łamanie linii.

```
Oto prosty znak.
Co jeszcze o nim mozna napisać?
```

### HTML

Używaj dowolnych znaczników HTMLa, bez ograniczeń.
Jednakże, zważ przy tym, by nie zepsuć czcionek na całej stronie.

### AxyML (ang. Markup Language)

Proste znakowanie, pozwala formatować tekst z pomocą quasi-BB-kodów:

```
Ten tekst -
będzie widziany, jak oddzielny paragraf.

Paragfary oddzielamy pustymi liniami.

Proste formatowanie: [B]pogrubienie[/B] i [I]kursywa[/I].
```

Można wstawiać odsyłacze:

```
[http://unicode-table.com] - выведет ссылку на сайт. Текстом будет сама ссылка.
[http://unicode-table.com UT] - Текстом будет "UT".
```

Либо так:

```
[URL http://yandex.ru Яндекс]
```

Можно вставлять относительные ссылки, начиная их с двоеточия:

```
[URL :sets/hearts-symbols Сердечки] - ссылка на http://unicode-table.com/ru/sets/hearts-symbols/
(если вы сейчас в русской версии).
```

#### Ссылки на страницы символы, разделов и т.п.

Тег `[U]` вставляет ссылку на страницу символа (в текущей языковой версии).

```
[U:1f2e] - ссылка на страницу символа 1F2E. В качестве текста ссылки будет сам символ "Ἦ".
[U:1f2e *] - в качестве текста будет "U+1F2E".
[U:1f2e #] - заголовок: "Греческая заглавная буква эта с псили и периспоменти".
[U:1f2e *#] - заголовок: "U+1F2E: Греческая заглавная буква эта с псили и периспоменти".
[U:1f2e свой заголовок] - любой заголовок, какой захотите.
```

Ссылка на раздел:

```
[BLOCK:cyrillic] - ссылка на кириллицу. В качестве заголовка "кириллица".
[BLOCK:cyrillic свой заголовок] - свой заголовок.
```

Тег `[BLOCK]` - синоним тега `[SECTION]`.

Тег `[SET]` - аналогично для наборов.

```
[SET:hearts-symbols сердечки]
```

