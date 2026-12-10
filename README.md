# Kombinat — playtest

To wczesna wersja testowa gry. Dziękuję, że poświęcasz jej czas.

Najbardziej zależy mi na tym, jak się w nią gra: jak prowadzi się auta i jak wyglądają zderzenia, czy sterowanie jest wygodne pieszo i za kierownicą, jak działa strzelanie i czy po prostu dobrze się bawisz.

Nie oceniaj, proszę, oprawy graficznej, oświetlenia ani budowy miasta. To wszystko jest tymczasowe i jeszcze się zmieni.

Klawisz Esc albo przycisk Start otwiera menu pauzy. W ustawieniach znajdziesz wartości deweloperskie, takie jak gęstość ruchu i przechodniów, prędkości oraz modele aut. Zmieniaj je śmiało i sprawdzaj, z czym gra się najlepiej.

Kiedy skończysz, przekaż mi swoje uwagi. Ankietę otworzysz z menu pauzy, wybierając pozycję Feedback.

Dzięki!
Tomasz / Inksze

## Pobieranie

Te wydania zawierają zawsze jeden plik: najnowszą wersję. Wersje wysyłane testerom mają też własne, stałe wydania (na przykład [v0.0.46](https://github.com/inksze/kombinat-playtest/releases/tag/v0.0.46)), których pliki się nie zmieniają.

| Platforma | Wydanie |
|---|---|
| Steam Deck | [steamdeck-test](https://github.com/inksze/kombinat-playtest/releases/tag/steamdeck-test) |
| Windows | [windows-test](https://github.com/inksze/kombinat-playtest/releases/tag/windows-test) |
| macOS | [macos-test](https://github.com/inksze/kombinat-playtest/releases/tag/macos-test) |

## Uruchamianie

**Windows.** Rozpakuj plik zip i uruchom `Kombinat.exe`.

**macOS.** Aplikacja nie jest podpisana certyfikatem Apple, więc system przy pierwszym uruchomieniu ją zatrzyma. Trzeba mu raz pozwolić:

1. Rozpakuj plik zip i uruchom `Kombinat.app`. Pojawi się komunikat, że Apple nie może sprawdzić aplikacji. Wybierz „Gotowe” (nie „Przenieś do Kosza”).
2. Otwórz Ustawienia systemowe → Prywatność i ochrona, przewiń w dół do informacji o zablokowanej aplikacji „Kombinat” i kliknij „Otwórz mimo to”.
3. Potwierdź hasłem lub Touch ID. Kolejne uruchomienia nie wymagają już niczego.

Zamiast tego można w Terminalu wpisać `xattr -dr com.apple.quarantine` i przeciągnąć za to polecenie `Kombinat.app`, a potem nacisnąć Enter.

**Steam Deck.**

1. W trybie pulpitu otwórz przeglądarkę i pobierz plik zip z wydania `steamdeck-test`.
2. Rozpakuj go do prostej ścieżki, na przykład `~/Games/Kombinat/`.
3. W Steamie wybierz „Dodaj grę” → „Dodaj grę spoza Steama” → „Przeglądaj” i wskaż `Kombinat.exe`.
4. We właściwościach nowej pozycji otwórz „Zgodność”, zaznacz wymuszenie narzędzia zgodności Steam Play i wybierz najnowszy stabilny Proton. Jeśli gra się nie uruchamia, przełącz na Proton Experimental.
5. Wróć do trybu gry i uruchom grę z biblioteki (zakładka gier spoza Steama).
6. Jeśli gałki i przyciski działają jak mysz i klawiatura, w ustawieniach kontrolera gry wybierz szablon „Gamepad”.
