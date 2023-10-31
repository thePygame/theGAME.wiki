Grupa 3:			
		
Nina Krawczak		
Adam Dunia			
Damian Filipiak 		
Wojciech Topolski		
Magdalena Skrzypiec		
Kamil Dominko		
Temat projektu
Gra platformowa w języku Python.

Cel i zakres pracy
Celem pracy jest stworzenie rekreacyjnej gry platformowej za pomocą języka programowania Python i biblioteki Pygame. Projekt gry platformowej będzie obejmować tworzenie zróżnicowanych poziomów, postaci oraz elementów otoczenia. Nostalgiczna grafika 2D ma na celu przeniesienie gracza do świata klasycznych gier platformowych. Intuicyjna kontrola postaci ma zagwarantować, że gra będzie odpowiednia dla każdego wieku, co sprawia, że projekt ten posiada spory potencjał do cieszenia się popularnością. 

Założenia projektowe
Grafika i animacje:
Grafika dwuwymiarowa
Animacja chodzenia, skakania oraz  podstawowych ruchów.
Różnorodność otoczenia i efektów
Sterowanie:
Sterowanie za pomocą klawiatury (WSAD + spacja / strzałki + spacja).
Możliwość skakania, poruszania się w lewo i prawo
Rozgrywka:
Gracz będzie zdobywał punkty za pokonanie przeciwników, zbieranie przedmiotów i osiągnięcie celu poziomu.
Gra będzie zawierać kilka poziomów o rosnącym stopniu trudności.
Każdy poziom będzie miał swoje unikalne wyzwania, takie jak przeszkody, wrogowie, itp.
Gracz będzie miał ograniczoną liczbę żyć i tracił życie po zetknięciu się z wrogami lub innymi niebezpieczeństwami.
Efekty dźwiękowe:
Dodanie efektów dźwiękowych, takich jak dźwięki kroków, skoków, muzyka w tle i dźwięki akcji (np. strzały).
Menu i interfejs użytkownika:
Proste menu gry, które umożliwia rozpoczęcie nowej rozgrywki czy opuszczenie  gry.
Wyświetlanie informacji o aktualnym stanie gry, takie jak punktacja czy stan zdrowia.
Testowanie i poprawki:
Regularne testowanie gry w celu wykrywania błędów i problemów z optymalnością.
Dokumentacja:
Stworzenie dokumentacji projektowej, zawierającej opis gry, instrukcje obsługi, i krótki poradnik dla użytkowników.
Rozpowszechnianie gry:
Udostępnienie gry użytkownikom poprzez dostarczenie gotowego pliku wykonywalnego oraz instrukcji do gry.

Podział ról
Nina Krawczak - Kierownik zespołu - kontrola nad rozwojem oprogramowania, przygotowywanie diagramów, konsultacje grupowe, rozwój dokumentacji
Damian Filipiak - Programista - tworzenie i rozwój oprogramowania, wprowadzanie nowych funkcjonalności, naprawa bieżących błędów
Wojciech Topolski - Programista - tworzenie i rozwój oprogramowania, wprowadzanie nowych funkcjonalności, naprawa bieżących błędów
Magdalena Skrzypiec - Efekty dźwiękowe/Grafika/Dokumentacja - Tworzenie autorskiej muzyki do gry, projektowanie grafiki, wsparcie w tworzeniu dokumentacji
Adam Dunia - Programista/Dokumentacja - rozwój dokumentacji, wsparcie w wytwarzaniu oprogramowania
Kamil Dominko - Tester/Programista - wsparcie w wytwarzaniu oprogramowania


Wstępny harmonogram pracy







Krótka analiza teoretyczna
Opis ogólny gry platformowej: Wprowadzenie do gry platformowej, opis mechaniki gry, jej celu i charakterystyki. Zdefiniowanie podstawowych elementów, takich jak poziomy, postaci, wrogowie, przedmioty i interakcje.
Gra jest utrzymana w nostalgicznej oprawie retro. Mechanika opiera się na prostej mechanice skakania, by uniknąć kolizji z przeszkodami. Gracz ma za zadanie przejść przez kolejne poziomy, nie tracąc wszystkich punktów życia. Przeszkody różnią się w zależności od poziomu.
Struktura gry: Przedstawienie struktury kodu i organizacji plików w grze. Może to obejmować główne skrypty, moduły pomocnicze, zasoby (takie jak obrazy, dźwięki), oraz interfejsy użytkownika.
Pliki gry są podzielone według roli: oddzielone są zasoby graficzne, dźwiękowe, oraz czcionki. Główny folder zawiera kod uruchamiający grę za pomocą Pythona (ale także plik wykonywalny?)
Architektura programu: Omówienie sposobu, w jaki jest zorganizowany kod gry. Warto zaznaczyć wykorzystane wzorce projektowe, takie jak np. wzorzec obiektowy (Object-Oriented Programming - OOP) i wyjaśnienie, jakie klasy i metody są wykorzystywane do różnych aspektów gry.
Mechanika gry: Opis wszystkich głównych mechanik, w tym ruch postaci, interakcje z elementami otoczenia, system kolizji, skakanie, walka, zdobywanie punktów, czy jakiekolwiek unikalne funkcje specyficzne dla danej gry platformowej.

Postać gracza porusza się w jedną (Dwie?) strony. Od prawej strony nadchodzą przeszkody, które dzielą się na niskie (do przeskoczenia) i wysokie (trzeba przejść pod nimi). Przeszkody mogą poruszać się z różną szybkością. Gracz kontroluje moment skoku (ale długość skoku nie zależy od czasu wciskania klawisza). Podczas kolizji postaci z przeszkodą gracz traci jedno z trzech dostępnych żyć. Po pokonaniu trudności w obecnym poziomie gracz przechodzi do następnego, (odzyskując życia?).
Opis klas i modułów: Dokładne omówienie kluczowych klas, ich właściwości, metody i relacje między nimi. Na przykład, klasa postaci gracza, klasa wroga, klasa poziomu (level), klasa przedmiotu.
Diagramy: Dodanie diagramów klas, struktur danych lub sekwencji, które pomagają wizualizować relacje między elementami gry. Diagramy UML mogą być użyteczne do prezentacji struktury klas.
Dokumentacja kodu: 
Kod źródłowy jest opisany komentarzami, aby ułatwić zrozumienie dla innych deweloperów lub osób przeglądających kod.
[screen przedstawiający przykładowe komentarze]
Testowanie i debugging: Opis metodyki testowania gry, procedury debugowania oraz znane problemy lub wyzwania techniczne, z którymi można się spotkać.
Instrukcje dla deweloperów: Wskazówki, jak rozszerzać grę poprzez dodawanie nowych poziomów, postaci, elementów itp. Przykłady mogą być również pomocne.
Wymagania systemowe i uruchomieniowe: Informacje na temat środowiska wymaganego do uruchomienia gry, wraz z instrukcjami instalacji i uruchomienia.
Analiza teoretyczna dokumentacji gry platformowej w Pythonie obejmuje zrozumienie struktury, architektury, mechaniki i szczegółów implementacyjnych gry, co umożliwia deweloperom, testerom i innym zainteresowanym osobom lepsze zrozumienie projektu i jego elementów. To nie tylko ułatwia rozwój gry, ale także jej utrzymanie i ewentualne modyfikacje w przyszłości.

Linki do literatury:
Obszerny poradnik dotyczący tworzenia gier z pomocą biblioteki Pygame wraz z przykładami:
https://python101.readthedocs.io/pl/latest/pygame/

Podstawy Pygame:
https://rk.edu.pl/pl/gry/

Dokumentacja Pygame:
https://python101.readthedocs.io/pl/latest/_downloads/pygame192.pdf

Instrukcja zarządzania tłem
https://analityk.edu.pl/pygame-wprowadzenie/

((coś o analizie podobnych gier? dinozaur)) 





