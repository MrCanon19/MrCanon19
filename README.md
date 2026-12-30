## Cześć, tu Michał Marini

Łączę AI, automatyzację i operacje biznesowe. Buduję narzędzia, które oszczędzają czas, i piszę o tym, co z nich wyszło, razem z tym, co poszło nie tak.

[Strona](https://michalmarini.pl) · [Realizacje](https://michalmarini.pl/realizacje/) · [Blog](https://michalmarini.pl/blog/) · [LinkedIn](https://www.linkedin.com/in/michal-marini/) · [Newsletter Marini Brief](https://michalmarini.substack.com)

**Polecam:** [Na wypadek, gdyby mnie zabrakło](https://michalmarini.pl/na-wypadek/): lista krok po kroku, prompty i skrypty, żeby bliscy nie zostali z chaosem ([repo](https://github.com/MrCanon19/na-wypadek-przewodnik)).

### Narzędzia dla każdego (10)

| Projekt | Problem | Co z tego wyszło |
|---|---|---|
| [Waga plików: plik o dokładnej wadze](https://waga.michalmarini.pl) · [kod](https://github.com/MrCanon19/file-size-tool) | Przy testach musiałem sprawdzać wgrywanie plików o konkretnej wadze, a w sieci nie było narzędzia, które to robi. | Plik nie wychodzi z komputera, a narzędzie jest za darmo dla każdego. Wynik Lighthouse na telefonie: 99/100. |
| [CelneCV: strona, którą Google wreszcie widzi](https://celnecv.pl) | Strona startupu wyglądała dobrze w przeglądarce, ale Google dostawał 9 370 znaków kodu bez jednego zdania treści, a w mapie strony nie było artykułów z bloga. | Po naprawie Google widzi 44 tys. znaków treści, a w mapie strony jest 10 artykułów, z czego 6 nigdy wcześniej tam nie trafiło. |
| [Na wypadek, gdyby mnie zabrakło](https://michalmarini.pl/na-wypadek/) · [kod](https://github.com/MrCanon19/na-wypadek-przewodnik) | Gdyby mnie zabrakło, żona nie znałaby haseł, kont ani automatów, które same płacą i publikują. | Żona wie, co zrobić po kolei. Z tego powstała otwarta lista dla każdego, z promptami, szablonami i skryptami. |
| [Sykomora: modlitwy na dni, gdy nie umiem się modlić](https://sykomora.michalmarini.pl) | Są dni, kiedy nie umiem się modlić: nie mogę się skupić albo brakuje mi słów. | Wersja tekstowa działa od grudnia 2026, nagrania moim głosem dojdą później. |
| [Strażnicy dla Claude Code](https://github.com/MrCanon19/claude-code-straznicy) | Asystent w terminalu potrafił zgłosić „gotowe” bez sprawdzenia i powtarzał te same błędy narzędzi. | Kod jest publiczny na GitHubie, na licencji MIT, razem z testami. |
| [JSON Compilator](https://json.michalmarini.pl) · [kod](https://github.com/MrCanon19/Json-compilator) | Ręczne sklejanie kilku plików JSON w edytorze kończy się zgubionym przecinkiem albo nawiasem. | Działa za darmo dla każdego. Post o narzędziu miał 14 tys. wyświetleń na LinkedInie. |
| [YT Smart Summary](https://yt.michalmarini.pl) · [kod](https://github.com/MrCanon19/yt-smart-summary) | Godzinny film na YouTube, a potrzebne są z niego trzy rzeczy. | Działa całą dobę i za darmo dla każdego. |
| Śpiewnik wspólnoty w telefonie | Ekipa muzyczna wspólnoty potrzebowała śpiewnika na telefon, w którym wszyscy widzą tę samą pieśń. | Ekipa korzysta z niego od grudnia 2026, bez instalowania czegokolwiek. |
| [ADHD Rest Quiz](https://adhd.michalmarini.pl) · [kod](https://github.com/MrCanon19/adhd-rest-quiz) | Nie każdy odpoczynek regeneruje tak samo, a osobom z ADHD trudno wyczuć, który działa. | Działa online dla każdego. |
| [Komentarze z YouTube do arkusza](https://github.com/MrCanon19/YT-Comments-Scraper) | Żeby sprawdzić, co ludzie naprawdę piszą pod filmami, trzeba było przewijać i kopiować komentarze ręcznie. | Jedno kliknięcie i komentarze są w arkuszu. Kod jest publiczny na GitHubie. |

### Automatyzacje (10)

| Projekt | Problem | Co z tego wyszło |
|---|---|---|
| Certyfikaty dla całego biura | Co miesiąc kilka godzin ręcznego wystawiania certyfikatów. | 15 minut kontroli zamiast kilku godzin pracy. Koszt: 0 zł. |
| Bot do szukania pracy | Około 50 ogłoszeń dziennie do przeczytania, z czego pasuje garstka. | Na Telegram przychodzą tylko pasujące oferty, reszta odpada sama. Post o bocie miał 36 tys. wyświetleń. |
| Kazania na YouTube jednym poleceniem | Każde nagranie trzeba było przed publikacją zamienić na film, spisać i opisać. | Wchodzi plik MP3, wychodzi gotowy film z transkrypcją, tytułem i opisem. 106 minut nagrania spisuje w 56 sekund. |
| [Nagrania wspólnoty same na stronie](https://plomienpanski.pl/nasze-nagrania/) | Nagrania trafiały na YouTube, a na stronę trzeba by je przepisywać ręcznie. Większość nie miała własnej okładki, więc wszędzie było to samo logo. | Strona sama jest aktualna: 29 filmów w 5 kategoriach, bez ręcznego dopisywania. |
| [Bot, który tylko wyglądał na działający](https://michalmarini.pl/blog/marini-brief-28/) | Raport przychodził codziennie o 8:30, ale od trzech miesięcy bez streszczeń. Żadnego błędu. | Wycofany model albo zły klucz widać od razu, a nie po kwartale. |
| Task Buddy: zadania z Telegrama | Zapisywanie zadań w Notion w biegu zabiera czas, którego wtedy nie ma. | O 8:00 przychodzi plan dnia, a na „podsumuj” lista tego, co zrobiłem w tygodniu. Cały przepływ to 76 kroków w n8n. |
| [ClaudePulse: nowości z trzech źródeł](https://michalmarini.pl/blog/marini-brief-03/) | Nowości o Claude Code pojawiają się w trzech miejscach naraz: wydania na GitHubie, cclogs.pl i blog Anthropic. | Jedna wiadomość na Telegramie zamiast trzech stron do sprawdzania. |
| Własny serwer automatyzacji, który nie milczy | Z 20 działających automatyzacji 9 nie miało alarmu, więc przy awarii padały po cichu. | Awarię widać od razu, a na Dysku zawsze leżą 3 ostatnie kopie. |
| [Newsletter, który sam trafia na stronę](https://michalmarini.pl/blog/) | Każdy numer Marini Brief trzeba było przenieść na bloga, poprawić obrazki, zrobić grafikę do udostępniania i zaktualizować liczby na stronie. | Nowy numer co środę bez ręcznej roboty, a zepsuty link wychodzi w ciągu tygodnia. |
| Newslettery same w Notion | Ciekawe newslettery ginęły w skrzynce między innymi mailami. | Wszystko w jednym miejscu, z wyszukiwaniem, bez przekopywania poczty. |

### W pracy (7)

| Projekt | Problem | Co z tego wyszło |
|---|---|---|
| Mail o nowej rezerwacji, zanim ktoś zapyta | Nowe rezerwacje z portali najmu trzeba było wyłapywać ręcznie w systemie, żeby od razu założyć umowę. | Komplet danych do umowy przychodzi sam, najpóźniej 15 minut po rezerwacji. |
| Kontrola kalendarzy rezerwacji | Rezerwacje zmieniały się w arkuszu, a potem trzeba je było przenieść do systemu i na portale najmu. Łatwo o podwójną rezerwację. | Za pierwszym razem wyłapał ponad 120 rozbieżności. Teraz mail przychodzi tylko przy nowych. |
| Ceny i dostępność pokoi same na portalach · [kod](https://github.com/MrCanon19/ultra-feed) | Dwa portale najmu nie mają kalendarza ani API, więc ceny i wolne terminy trzeba było poprawiać ręcznie w panelu. | Na pierwszym portalu działa od grudnia 2026: 28 z 30 sprawdzonych pokoi zgadzało się co do ceny i dnia. |
| Przypomnienia o sprzątaniu dla 26 grup | Co tydzień trzeba było przekleić przypomnienie o sprzątaniu do 26 grup na WhatsAppie i pilnować, czyja jest kolej. | 26 grup obsłużonych z jednej strony, a kolejka zawsze idzie po kolei, bez liczenia. |
| Posty na wszystkie kanały z jednego folderu | Ten sam materiał trzeba było osobno wrzucać na Facebooka, Instagrama i LinkedIna firmy. | 8 postów zaplanowanych za jednym razem z jednego folderu. |
| Raport zaległych płatności jednym poleceniem | Przypomnienia o zaległym czynszu trzeba było przygotowywać ręcznie, dla każdego najemcy osobno. | Lista zaległości i przypomnienia gotowe w jednym miejscu, bez ręcznego liczenia. |
| FAQ dla najemców po polsku i angielsku | Odpowiedzi na typowe pytania najemców leżały w wewnętrznej bazie wiedzy, do której najemcy nie mieli dostępu. | 40 pytań z odpowiedziami w jednym miejscu, gotowe do wstawienia na stronę firmy. |

### Dla siebie i bliskich (13)

Opisane ogólnie, bez linków.

- **Wniosek urlopowy bez drukowania**: Gotowy, podpisany PDF do wysłania, bez drukarki i skanera.
- **Wyciąg z banku prosto do arkusza**: Dane gotowe do wklejenia w arkusz jednym ruchem.
- **Historia filmów z Filmwebu u siebie**: 1774 tytuły w około 3 minuty, uruchamiane jednym dwuklikiem.
- **Repertuar trzech kin na jednej stronie**: Jedna lista na dziś i jutro zamiast trzech stron.
- **Czysty kod z pliku HTML**: Zero klikania i ręcznego czyszczenia przy każdej stronie.
- **Planer posiłków z listą zakupów**: Plan i zakupy w kilka kliknięć.
- **Prywatna kronika zdjęć**: Wspólne zdjęcia w jednym miejscu, z kopią zapasową widoczną dla obu osób.
- **Dziennik postępów dla trenera**: Postępy w jednym miejscu, a dostęp zabezpieczony kluczem.
- **Notatki głosowe bez chmury**: Notatki zostają na komputerze, nic nie trafia do chmury.
- **Kolejka filmów do obejrzenia**: Jedna lista na telefonie i komputerze, a przy każdym filmie jego dokładna długość.
- **Rachunek sumienia przed spowiedzią**: Działa bez internetu, a odpowiedzi zostają tylko w przeglądarce, nic nie wysyła się na serwer.
- **W jakiej walucie opłacić subskrypcję**: Zamiast arkusza jedna strona, która liczy się sama i pamięta moje zakupy waluty.
- **Licznik naszych wspólnych miesięcy**: Nic nie trzeba wpisywać, a data jest zawsze polska, nawet przy złym zegarze w telefonie.

### Publiczne repozytoria (9)

- [adhd-rest-quiz](https://github.com/MrCanon19/adhd-rest-quiz): Quiz: jakiego odpoczynku potrzebujesz? Dla społeczności ADHD. Zero danych, wszystko w przeglądarce.
- [claude-code-straznicy](https://github.com/MrCanon19/claude-code-straznicy): Hooki i skille do Claude Code na macOS: pułapki zsh zatrzymywane przed wykonaniem, kontrola „Sprawdziłem:” przed „gotowe”, kontrast kolorów, zero halucynacji, czyszczenie dysku
- [file-size-tool](https://github.com/MrCanon19/file-size-tool): Wygeneruj plik o dowolnej wadze albo zmień wagę pliku (xlsx, heic, mp4, pdf…) w przeglądarce
- [Json-compilator](https://github.com/MrCanon19/Json-compilator): Narzędzie w przeglądarce do naprawy, formatowania i walidacji JSON
- [marini-linkedin-assets](https://github.com/MrCanon19/marini-linkedin-assets): Pliki do postów na LinkedIn (karuzele PDF), które Buffer publikuje automatycznie
- [na-wypadek-przewodnik](https://github.com/MrCanon19/na-wypadek-przewodnik): Na wypadek, gdyby mnie zabrakło: lista krok po kroku, prompty do AI, szablony i skrypty, żeby bliscy nie zostali z chaosem (Polska)
- [ultra-feed](https://github.com/MrCanon19/ultra-feed): Ultra Rooms: feed dostępności i cen pokoi z SON dla platform najmu
- [YT-Comments-Scraper](https://github.com/MrCanon19/YT-Comments-Scraper): Skrypt Tampermonkey do eksportu zanonimizowanych komentarzy z YouTube
- [yt-smart-summary](https://github.com/MrCanon19/yt-smart-summary): Streszczenia filmów z YouTube w 4 częściach: TL;DR, najważniejsze punkty, wnioski i co z tego wziąć. Działa na darmowym Groq LLaMA.

<sub>Lista generuje się sama z [https://michalmarini.pl/realizacje/](https://michalmarini.pl/realizacje/) i z moich publicznych repozytoriów.</sub>
