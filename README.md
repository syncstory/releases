# SYNCSTORY

Program dla DJ-ów pracujących z Rekordboxem: analiza biblioteki, tagi i gatunki, energia utworów, kreator setów, Automix oraz cue pointy.

![SYNCSTORY: oznaczanie energii utworów](assets/energia.png)

[![Pobierz na Windows](https://img.shields.io/badge/Pobierz%20na-Windows-FF7448?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/syncstory/releases/releases/latest)
[![Pobierz na macOS](https://img.shields.io/badge/Pobierz%20na-macOS-FF7448?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/syncstory/releases/releases/latest)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-postaw%20mi%20kaw%C4%99-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/amoll)

Kod źródłowy jest prywatny, to repozytorium służy do publikowania gotowych wersji. Wersja beta. [English version](README.en.md)

## Co robi program

- **Tagi i gatunki.** Program analizuje dźwięk i proponuje gatunki oraz tagi. Akceptujesz je po jednym albo wszystkie naraz, więc nie klikasz każdego utworu osobno.
- **Energia 1–5.** Uczy się Twoich ocen i proponuje poziom energii dla utworów bez oceny.
- **Kolory i role.** Utwory dostają role (Opener, Peak Energy, Finisher i inne) zapisane jako kolory Rekordboxa.
- **Cue pointy na frazach.** Propozycje cue według schematu, który możesz zmienić, z podglądem fraz na falowaniu.
- **Set Builder.** Układasz set na kanwie, a program ocenia przejścia, harmonię, łuk energii i spójność gatunkową.
- **Automix.** Zestaw utworów łączony na frazach.

## Zrzuty ekranu

| | |
| --- | --- |
| ![Biblioteka](assets/biblioteka.png) | ![Tagi](assets/tagi.png) |
| ![Cue pointy](assets/cue-points.png) | ![Analiza setu](assets/analiza-setu.png) |

![Ekran startowy](assets/ekran-startowy.png)

## Wymagania

- Rekordbox 6 lub 7 (program czyta i zapisuje jego bibliotekę).
- Windows 10 lub nowszy (64-bit) albo Mac z procesorem Apple Silicon (M1 i nowsze). Maców z Intelem na razie nie ma.
- Biblioteka z muzyką na lokalnym dysku. Analiza całej biblioteki chwilę trwa, ale można z programu korzystać w trakcie.

## Pobieranie

Najnowszą wersję znajdziesz w [Releases](https://github.com/syncstory/releases/releases/latest).

| System | Plik |
| --- | --- |
| Windows | `SYNCSTORY-Setup-<wersja>.exe` |
| macOS (Apple Silicon) | `SYNCSTORY-<wersja>-arm64.dmg` |

Program wymaga logowania kontem Google.

## Instalacja na Windows

1. Pobierz plik `.exe` i go uruchom.
2. Instalator zrobi resztę. Kolejne wersje program pobiera i instaluje sam.

## Instalacja na macOS (aplikacja bez podpisu Apple)

Aplikacja nie jest podpisana certyfikatem Apple, więc macOS zablokuje ją przy pierwszym uruchomieniu.

1. Otwórz pobrany plik `.dmg` i przeciągnij SYNCSTORY do folderu **Programy**.
2. W folderze Programy kliknij SYNCSTORY **prawym przyciskiem** (albo Control + klik) i wybierz **Otwórz**.
3. W oknie z ostrzeżeniem potwierdź **Otwórz**. Trzeba to zrobić tylko raz.

Jeśli macOS nadal odmawia, otwórz **Ustawienia systemowe → Prywatność i ochrona** i kliknij **Otwórz mimo to** przy SYNCSTORY.

### Aktualizacje na macOS

Na macOS program nie aktualizuje się sam. Gdy jest nowsza wersja, pokaże pasek z przyciskiem **Pobierz nową wersję**. Pobierz plik `.dmg` i zainstaluj go tak jak za pierwszym razem: przeciągnij aplikację do folderu Programy i zastąp starą.

## Bezpieczeństwo Twojej biblioteki Rekordboxa

- Program **nie zapisuje do bazy Rekordboxa od razu**. Wszystkie zmiany (tagi, kolory, energia, cue pointy, playlisty) czekają w pamięci programu.
- Do Rekordboxa trafiają dopiero po kliknięciu **„Zapisz do Rekordboxa”**, po pokazaniu listy różnic i Twojej zgodzie.
- Przy zapisie Rekordbox musi być zamknięty, a program sam robi **kopię bazy** (master.db) w wybranym folderze kopii.
- Mimo to zrób własną kopię biblioteki przed pierwszym użyciem, szczególnie przy dużej kolekcji.

## Prywatność

- Muzyka zostaje na Twoim komputerze. Analiza dźwięku działa lokalnie.
- Anonimowe statystyki są opcjonalne i włączasz je w Ustawieniach (Konto). Nie zawierają e-maila ani ścieżek plików. Poprawki podpowiedzi AI zawierają tytuł i wykonawcę utworu, jego cechy dźwięku i odcisk brzmienia.

## Najczęstsze pytania

**Windows pokazuje „System Windows ochronił ten komputer”.** Instalator nie jest jeszcze podpisany certyfikatem. Kliknij **Więcej informacji**, potem **Uruchom mimo to**.

**macOS blokuje aplikację.** Zobacz „Instalacja na macOS” powyżej: prawy przycisk → Otwórz.

**Zmian nie widać w Rekordboxie.** Zmiany trafiają tam dopiero po „Zapisz do Rekordboxa”. Zamknij Rekordbox przed zapisem i uruchom go ponownie po nim.

**Czy program zepsuje mi bibliotekę?** Przed każdym zapisem powstaje kopia bazy, a zapis wymaga Twojej zgody. Zrób też własną kopię przed pierwszym użyciem.

## Wesprzyj SYNCSTORY

SYNCSTORY jest darmowy, a robi go jedna osoba po godzinach. Jeśli oszczędza Ci czas przy układaniu setów, postaw mi kawę.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-postaw%20mi%20kaw%C4%99-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/amoll)

## Zgłaszanie błędów

Zgłoś błąd w [Issues](https://github.com/syncstory/releases/issues/new). Podaj:

- wersję programu (menu konta lub okno „O programie”) i system (Windows albo macOS),
- co robiłeś i co się stało,
- zrzut ekranu, jeśli to możliwe.

Nie dołączaj do zgłoszenia swojej bazy Rekordboxa ani plików z muzyką.
