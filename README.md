# Remont

Jednostronicowa prezentacja remontu i adaptacji mieszkania, dostępna bez hasła. Menu i cztery kafle prowadzą do sekcji w tym samym dokumencie. Publiczna wersja używa inicjałów dzieci oraz skróconych danych mieszkania. Nie udostępnia PDF-ów, zestawienia prac ani galerii zdjęć źródłowych.

## Publikacja

GitHub Pages: gałąź `main`, katalog `/`. Domena: `remont.olesiewicz.pl`.

Treści strony są zapisane w `content.json`, rzuty i model 3D w `assets/`. Są publicznie dostępne. Nie dodawać prywatnych dokumentów źródłowych ani danych dostępowych.

Dokumenty źródłowe pozostają na Dysku Google. Ich zmiany nie pojawiają się automatycznie na stronie: aktualizacja wymaga ponownego wygenerowania treści i publikacji.

Główny adres działa bez `www`. Rekord CNAME `remont` wskazuje na `olesiewicz.github.io.`. Wariant `www.remont` przekierowuje przez redirect.pizza na `https://remont.olesiewicz.pl/` (301, zachowanie ścieżki i parametrów); jego CNAME powinien wskazywać na `edge.redirect.pizza.`.
