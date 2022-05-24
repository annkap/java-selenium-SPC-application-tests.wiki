Projekt Java / Maven (jak na laboratoriach) korzystający z Rest Assured oraz TestNG

Projekt zawiera testy automatyczne do endpointu GET /api/Pesel zapewniające pokrycie wymagań nadawania
numeru Pesel (EQ/BVA) oraz pokrywające wszystkie kody błędów wystawianych przez service REST

Dokumentacja endpointu: https://peselvalidatorapitest.azurewebsites.net/swagger/index.html
Dokumentacja PESEL: https://www.gov.pl/web/gov/czym-jest-numer-pesel
Pomoc do generowania numerów PESEL dla wybranych parametrów: http://generator-hasel.testerzy.pl/pesel.html

Projekt zawiera przynajmniej jeden test automatyczny do wybranego – publicznie dostępnego REST API (przykłady w
prezentacji z wykładu ale najlepiej wybierz jakiś inny ☺ )

Proszę stosować konwencje nazewnictwa typowe dla Javy
• Nazwy klas – od wielkiej litery + Prefix lub suffix Test np ValidPeselTest albo TestValidPesel
• Nazwy metod – od małej litery
• Nazwy zmiennych – od małej litery np int expectedStatusCode
Oraz odstępy
• 1 linia między metodami
• 1 linia między ostatnim importem a deklaracją klasy 