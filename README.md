# Notatnik-v2

## Podział zasad projektu

| Nr | Zdanie | Gdzie |
|----|--------|-------|
| 1 | Metoda nie może być dłuższa niż dwadzieścia linii. | plik reguł |
| 8 | Nie zmieniaj plików, o które nie było prośby. | plik reguł |
| 10 | Wszystkie pliki w UTF-8. | plik reguł |
| 3 | Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny. | specyfikacja |
| 7 | Notatki sortujemy od najnowszej. | specyfikacja |
| 11 | Program uruchamia się w mniej niż dwie sekundy. | specyfikacja (dwuznaczne) |
| 2 | Program nie wymaga połączenia z internetem. | konstytucja |
| 5 | Program jest dla jednej osoby na jednym komputerze. | konstytucja |
| 6 | Komunikaty o błędach są po polsku. | konstytucja (dwuznaczne) |
| 9 | Dane nigdy nie opuszczają komputera użytkownika. | konstytucja |
| 4 | Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze. | zapis decyzji |
| 12 | Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi. | zapis decyzji |

## Zdania dwuznaczne

### Zdanie 6: "Komunikaty o błędach są po polsku."

Należy do konstytucji, jeżeli cały program ma zawsze być po polsku.
Należy do specyfikacji, jeśli dotyczy tylko komunikatów w konkretnej
funkcji. Odpowiedź zależy od tego, czy język jest cechą całego programu,
czy jednej funkcji.

### Zdanie 11: "Program uruchamia się w mniej niż dwie sekundy."

Należy do specyfikacji, jeżeli jest to wymaganie wydajnościowe sprawdzane
podczas testowania. Należy do konstytucji, jeżeli szybkie uruchamianie
jest stałą zasadą całego projektu. Odpowiedź zależy od tego, czy
wymaganie jest sprawdzane jako kryterium funkcji, czy ma obowiązywać
zawsze.

## Zasada ze Spec Kit

**Library-First**: każda funkcja zaczyna jako samodzielna biblioteka,
którą można testować i opisać niezależnie od reszty programu.
Źródło: szablon konstytucji Spec Kit (WKLEJ LINK Z LEKCJI),
odczytano 15 grudnia 2026.

## Dlaczego to nie pasuje do notatnika

Notatnik to mały program dla jednej osoby, więc osobna biblioteka
na każdą funkcję byłaby większa niż kod, który ma obsługiwać.