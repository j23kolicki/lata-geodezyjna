# Łata geodezyjna 7.1

Polski symulator niwelacji do nauki odczytów z łaty geodezyjnej. Działa na komputerze z systemem Windows i .NET Framework 4.8. Nie wymaga instalacji.

**[Pobierz Łatę 7.1 dla Windows](https://github.com/j23kolicki/lata-geodezyjna/releases/download/v7.1/Lata-7.1.exe)**

Plik wykonywalny znajdziesz też w sekcji [Releases](https://github.com/j23kolicki/lata-geodezyjna/releases). Archiwa ZIP i TAR.GZ generowane przez GitHub zawierają tylko instrukcję.

## Pierwszy odczyt

1. Uruchom program i wybierz **Nauka**.
2. Przeciągnij łatę w lunecie. Obserwuj miejsce przecięcia podziałki z poziomą nitką środkową.
3. Na standardowej łacie E kropki oznaczają pełne metry, a cyfra oznacza decymetry. Pasek i biały odstęp mają po 1 cm. Milimetry oszacuj między krawędziami.
4. Przejdź do **Treningu**. Odczyt 1 m 2 dm 3 cm 4 mm wpisz jako `1,234`, `1.234` lub `1234`. Pomiń jednostkę i naciśnij Enter.
5. Ustaw tolerancję odczytu na ±1, ±2 lub ±5 mm. Program obsługuje przecinek i kropkę bez zmiany ustawień regionalnych Windows.

## Ćwiczenia

| Tryb | Zadanie |
| --- | --- |
| Nauka | Zmieniaj odczyt o metry, decymetry, centymetry i milimetry. |
| Trening | Odczytuj losowe wysokości. Po błędzie instruktor zaznaczy wzorzec na zielono, a wpisaną wartość na pomarańczowo. |
| Egzamin | Wybierz 10, 20 lub 50 odczytów i opcjonalny limit czasu. |
| Trzy nitki | Odczytaj górną, środkową i dolną nitkę. Odległość w metrach to 100 razy wartość bezwzględna różnicy skrajnych odczytów w metrach. |
| Niwelacja | Przejdź przez trzy stanowiska, oblicz przewyższenia, rzędne i odchyłkę zamknięcia. |
| Statystyki | Sprawdź skuteczność, czas odpowiedzi i błędy odczytu. |

## Ustawienia

W zakładce **Luneta** ustaw odległość, ostrość i orientację obrazu. Możesz włączyć drgania powietrza, pochylenie łaty oraz ruch na boki i w pionie. Przy drganiach pionowych odczytuj środek wahań.

W zakładce **Sprzęt** wybierz podziałkę, długość łaty od 3 do 5 m i powiększenie od 20x do 32x. Możesz włączyć zabrudzenia, kołysanie wzdłuż celowej i instruktora. Przy kołysaniu szukaj najmniejszego odczytu, gdy łata przechodzi przez pion. Zatwierdź zmiany przyciskiem **Zastosuj ustawienia**.

## Teren

- **Tyczenie** - wyznacz odczyt projektowy i sprawdź, ile gruntu dosypać lub zebrać.
- **Spadki** - przelicz procenty i promile na różnicę wysokości.
- **Błędy** - wypoziomuj instrument trzema śrubami i sprawdź wpływ błędów na przewyższenie.
- **Dwie łaty** - porównaj pomiary ze środka i z boku, aby ocenić błąd kolimacji.
- **Działka** - wybierz stanowisko i punkty na siatce 20 × 20 m. Objętości są szacowane na podstawie całego modelu.
- **Dziennik** - podaj znane rzędne reperów, odczyty i limit odchyłki. Rozdziel poprawkę równo na stanowiska lub proporcjonalnie do długości odcinków.

**Przed zamknięciem programu wyeksportuj dziennik do CSV lub PDF.** Historia treningów jest zapisywana osobno, lokalnie w `%LOCALAPPDATA%\Lata5\wyniki.txt`.

Symulacje i obliczenia mają charakter szkoleniowy. Przed wykorzystaniem wyników w terenie sprawdź pomiary, jednostki i dopuszczalne odchyłki.

## Skróty klawiaturowe

- F1-F6 - wybór trybu.
- Enter - następne pole lub zatwierdzenie odpowiedzi.
- Strzałki góra i dół - zmiana odczytu o 1 mm w trybie nauki.
- Shift i kółko myszy - zmiana odczytu o 1 cm w trybie nauki.
- F11 - pełny ekran. Esc - powrót do okna.

## Weryfikacja pobranego pliku

Program nie jest podpisany cyfrowo. Sumę kontrolną pliku możesz sprawdzić w PowerShell w folderze pobierania.

```powershell
Get-FileHash .\Lata-7.1.exe -Algorithm SHA256
```

SHA-256 wersji 7.1

```text
28606EC550510BC3F7A563BD62BF8EA9BC0CF63371B13BA6FFD1B8284A2ED47A
```

## Materiały

Grafika podstawowej łaty pochodzi z programu Level E Staff Meter V4.0. [Zdjęcie w tle lunety](https://images.unsplash.com/photo-1470071459604-3b5ec3a7fe05) pochodzi z Unsplash.

Repozytorium zawiera instrukcję i gotowe wydania programu. Kod źródłowy aplikacji nie jest publikowany.
