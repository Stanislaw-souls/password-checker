# Password Checker (GUI)

Prosta aplikacja desktopowa w Pythonie i Tkinterze, która ocenia hasło według pięciu reguł i wyświetla wynik w interfejsie graficznym.

## Jak działa

Program sprawdza długość (co najmniej 8 znaków), obecność cyfry, dużej i małej litery ASCII oraz jednego z wybranych znaków specjalnych.

Spełnienie wszystkich reguł daje wynik „MOCNE”; brak jednej lub dwóch – „ŚREDNIE”; brak co najmniej trzech – „SŁABE”. Puste pole wywołuje ostrzeżenie. Wpisywane hasło jest maskowane.

## Uruchomienie

Wymagany jest Python 3 z dostępnym modułem Tkinter. W katalogu projektu uruchom:

`python3 password_checker_gui.py`

Wpisz przykładowe hasło i kliknij „Sprawdź”.

## Ograniczenia

To projekt edukacyjny oparty na stałych regułach, a nie pełny audyt bezpieczeństwa. Nie sprawdza haseł w bazach wycieków ani listach popularnych haseł. Wynik nie gwarantuje bezpieczeństwa hasła.

## Technologie

Python 3, Tkinter i moduł `re`.

## Autor

Stanisław Bokszczanin – [LinkedIn](https://www.linkedin.com/in/stanislaw-bokszczanin-879370360/)
