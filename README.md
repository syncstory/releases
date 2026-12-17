**Polski** · [English](README.en.md)

# SYNCSTORY

Darmowy (beta) program dla DJ-ów pracujących z Rekordboxem: mapa Twojej biblioteki, tagi, energia utworów i cue pointy, a potem budowanie setu i gotowego miksu.

![SYNCSTORY: mapa biblioteki według gatunków i energii](docs/kolekcja.png)

[![Pobierz na Windows](https://img.shields.io/badge/Pobierz%20na-Windows-FF7448?style=for-the-badge)](https://github.com/syncstory/releases/releases/latest)
[![Pobierz na macOS](https://img.shields.io/badge/Pobierz%20na-macOS-FF7448?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/syncstory/releases/releases/latest)

## Co zyskujesz

- **Widzisz, co masz w kolekcji.** Ekran startowy to mapa skupisk: gatunki, podgatunki, a w nich utwory według energii albo emocji. Klikasz skupisko i jednym przyciskiem zaczynasz z niego set.
- **Wiesz, czego Ci brakuje.** Program wskazuje braki w bibliotece i zbiera je w listę do diggingu.
- **Otagowana biblioteka bez klikania każdego utworu.** Program proponuje gatunki i tagi, a Ty je akceptujesz albo poprawiasz, playlista po playliście, także z klawiatury.
- **Energia każdego utworu w skali 1–5.** Program wylicza ją i dostraja do Twoich ocen.
- **Cue pointy na frazach.** Program rozpoznaje m.in. groove, build i drop i proponuje, gdzie postawić cue.
- **Buduj historię.** Układasz set na kanwie, a analiza na żywo wyłapuje skoki tempa, tonacji i energii i podpowiada, na co zamienić utwór.
- **Buduj mix.** Playlista albo gotowy set zamienia się w miks z przejściami, który poprawiasz na osi czasu i eksportujesz do WAV albo MP3 na SoundCloud czy YouTube.

## Zrzuty ekranu

| | |
| --- | --- |
| ![Biblioteka](docs/biblioteka.png) Biblioteka | ![Propozycje tagów](docs/tagi.png) Propozycje tagów |
| ![Energia utworów](docs/energia.png) Energia utworów | ![Cue pointy i frazy](docs/cue-points.png) Cue pointy i frazy |
| ![Buduj historię z analizą na żywo](docs/historia.png) Buduj historię z analizą na żywo | ![Buduj mix](docs/mix.png) Buduj mix |

## Wymagania

- Rekordbox 6 lub 7
- Windows 10 lub 11 (64-bit) albo Mac z Apple Silicon (M1 lub nowszy; Maki z Intelem nie są obsługiwane)
- Instalator zajmuje około 220 MB, po instalacji potrzeba więcej miejsca
- Konto Google do zalogowania

## Pobieranie

Najnowszą wersję znajdziesz w [Releases](https://github.com/syncstory/releases/releases/latest).

| System | Plik |
| --- | --- |
| Windows | `SYNCSTORY-Setup-<wersja>.exe` |
| macOS (Apple Silicon) | `SYNCSTORY-<wersja>-arm64.dmg` |

Przy pierwszym uruchomieniu program prosi o logowanie przez Google.

## Instalacja na Windows

1. Pobierz plik `.exe` i go uruchom.
2. Instalator zrobi resztę. Kolejne wersje program pobiera sam i proponuje instalację.

## Instalacja na macOS (aplikacja bez podpisu Apple)

Aplikacja nie jest podpisana certyfikatem Apple, więc macOS zablokuje ją przy pierwszym uruchomieniu.

1. Otwórz pobrany plik `.dmg` i przeciągnij SYNCSTORY do folderu **Programy**.
2. W folderze Programy kliknij SYNCSTORY **prawym przyciskiem** (albo Control + klik) i wybierz **Otwórz**.
3. W oknie z ostrzeżeniem potwierdź **Otwórz**. Trzeba to zrobić tylko raz.

Jeśli macOS nadal odmawia, otwórz **Ustawienia systemowe → Prywatność i ochrona** i kliknij **Otwórz mimo to** przy SYNCSTORY.

### Aktualizacje na macOS

Na macOS program nie aktualizuje się sam. Gdy jest nowsza wersja, pokaże pasek z przyciskiem **Pobierz nową wersję**. Pobierz plik `.dmg` i zainstaluj go tak jak za pierwszym razem: przeciągnij aplikację do folderu Programy i zastąp starą.

## Czy moja biblioteka jest bezpieczna?

- Domyślnie SYNCSTORY zapisuje do Rekordboxa **dopiero po kliknięciu „Zapisz do Rekordboxa”**. Wcześniej propozycje i poprawki czekają w programie. W Ustawieniach można włączyć zapis przy uruchomieniu lub zamknięciu programu.
- Przed zapisem program robi **kopię bazy**. Kopie znajdziesz w Ustawieniach.
- Na czas zapisu **Rekordbox musi być zamknięty**.
- To beta. Przed pierwszym użyciem zrób też własną kopię: w Rekordboxie **File → Library → Backup Library**.

## Prywatność

- Pliki z muzyką zostają na Twoim komputerze, a analiza dźwięku odbywa się lokalnie.
- Konto (logowanie Google), licencja i ustawienia konta są obsługiwane przez serwer SYNCSTORY.
- Statystyki wysyłamy **tylko za Twoją zgodą**, osobną dla „jak używam programu” i dla „poprawek AI”. Zgodę można zmienić w menu konta. Nie zawierają e-maila ani ścieżek plików. **Poprawki AI zawierają tytuł i wykonawcę utworu, jego cechy dźwięku i odcisk brzmienia.**
- Jeśli podłączysz Asystenta do zewnętrznej usługi AI, treść rozmowy i potrzebne do odpowiedzi dane z biblioteki trafiają do tej usługi.

## FAQ

**Windows pokazuje „System Windows ochronił ten komputer”.**
Kliknij **Więcej informacji**, a potem **Uruchom mimo to**. Pobieraj instalator tylko z tego repozytorium.

**macOS mówi, że nie może otworzyć aplikacji.**
Zobacz [Instalacja na macOS](#instalacja-na-macos-aplikacja-bez-podpisu-apple).

**Nie widzę zmian w Rekordboxie.**
Sprawdź, czy kliknąłeś „Zapisz do Rekordboxa”. Zamknij Rekordboxa na czas zapisu i uruchom go ponownie po zapisie.

**Czy to jest darmowe?**
Tak, w okresie bety. Jeśli chcesz pomóc, możesz [postawić kawę](https://buymeacoffee.com/amoll).

## Wesprzyj SYNCSTORY

SYNCSTORY jest darmowy, a robi go jedna osoba po godzinach. Jeśli oszczędza Ci czas przy układaniu setów, postaw mi kawę.

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-postaw%20mi%20kaw%C4%99-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/amoll)

## Zgłaszanie błędów

Zgłoś błąd w [Issues](https://github.com/syncstory/releases/issues/new). Podaj:

- wersję programu (Ustawienia → O programie) i system (Windows albo macOS),
- co robiłeś i co się stało,
- zrzut ekranu, jeśli to możliwe.

Zgłoszenia są publiczne. Nie dołączaj swojej bazy Rekordboxa, plików z muzyką ani danych osobowych.

---

To repozytorium służy do publikowania gotowych wersji programu. Kod źródłowy jest prywatny.
