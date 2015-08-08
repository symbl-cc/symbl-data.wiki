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

### AxyML

Prosty język znaczników (ang. Markup Language), pozwala formatować tekst z pomocą quasi-BB-kodów:

```
Ten tekst -
będzie widziany, jak oddzielny paragraf.

Paragrafy oddzielamy pustymi liniami.

Proste formatowanie: [B]pogrubienie[/B] i [I]kursywa[/I].
```

Można wstawiać odsyłacze:

```
[http://unicode-table.com] - odsyłacz do strony. Tekstem odsyłacza jest sam URL strony.
[http://unicode-table.com UT] - Tu tekstem będzie "UT".
```

Albo tak:

```
[URL http://yandex.ru Yandex]
```

Można wstawiać linki względne, zaczynając je od dwukropka:

```
[URL :sets/hearts-symbols serduszka] - odsyła do http://unicode-table.com/ru/sets/hearts-symbols/
(jeśli akurat oglądasz rosyjską wersję).
```

#### Odsyłacze do stron symboli, bloków itp.

Znacznik `[U]` wstawia link do strony znaku (w bieżącej językowej wersji).

```
[U:1f2e] - link do strony symbolu 1F2E. W tekście odsyłacza będzie sam znak "Ἦ".
[U:1f2e *] - tekst linka zawiera "U+1F2E".
[U:1f2e #] - nagłówek: "Греческая заглавная буква эта с псили и периспоменти".
[U:1f2e *#] - nagłówek: "U+1F2E: Греческая заглавная буква эта с псили и периспоменти".
[U:1f2e Twój tekst] - dowolny nagłówek, jaki podałeś.
```

http://unicode-table.com/en/00B5/
[U:00B5]
[U:00B5 *]
[U:00B5 qq]



Odsyłacz do bloku:

```
[BLOCK:cyrillic] - do cyrylicy. В качестве заголовка "кириллица".
[BLOCK:cyrillic свой заголовок] - свой заголовок.
```

Znacznik `[BLOCK]` - synonim znacznika `[SECTION]`.

Znacznik `[SET]` - analogicznie dla наборов.

```
[SET:hearts-symbols serduszka]
```