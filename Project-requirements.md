Projekt Zaliczeniowy - zasady:
1. Należy wybrać 6 scenariuszy testowych z podanych poniżej i je zautomatyzować.
2. Przy ocenie brane pod uwagę będą następujące zasady:
● użycie Page Object Paern
● zoptymalizowane selektory
● poprawne asercje
● użycie DataProvider, tam gdzie to zasadne
● użycie klasy SeleniumBaseTest z metodami @BeforeMethod i @AerMethod
● wszystkie testy są „zielone”
3. Termin oddania projektu to 24 czerwca 2022.
4. Na moodle w sekcji automatyzacja w projekcie zaliczeniowym proszę dodać link do repozytorium z projektem na
git labie oraz załączyć zip z projektem.
5. W repozytorium proszę dodać prowadzącego do projektu z dostępem ‘developer’.
Scenariusze testowe:
1. Test poprawnej rejestracji użytkownika (proszę pamiętać, aby użyć unikalnego emaila użytkownika by za każdym
wykonaniem testu email był inny).
2. Test niepoprawnej rejestracji użytkownika - hasła w polach „Password” i „Confirm Password” są niezgodne.
3. Test niepoprawnej rejestracji użytkownika - hasło nie spełnia wymagań:
a) nie zawiera wielkiej litery
b) nie zawiera cyfry
c) nie zawiera znaku specjalnego
Należy użyć DataProvidera z różnymi przypadkami haseł i oczekiwanymi błędami.
Wskazówka: Przykładowe użycie DataProvidera z dwoma parametrami:
@DataProvider
public static Object[][] wrongPasswords() {
return new Object[][] {
{ "test", "Password is to short" },
{ "test1!", "Password does not have capital letter" }
};
}
@Test(dataProvider = "wrongPasswords")
public void test(String password, String expErrorMessage) {
...
}
4. Test poprawnego logowania.
5. Test menu na stronie (czy kliknięcie w odpowiedni link menu prowadzi nas do odpowiedniego url). Wskazówka:
pobranie aktualnego url-a "driver.getCurrentUrl()"
6. Test poprawnego dodania procesu - sprawdzenie czy został dodany do tabeli Processes.
7. Test poprawnego dodania procesu - sprawdzenie czy wyświetla się na stronie Dashboard.
8. Test niepoprawnego dodania procesu.
9. Test poprawnego dodania charakterystyki do procesu 'DEMO PROJECT' - sprawdzenie czy został dodany do tabeli
Characteriscs.
10. Test poprawnego dodania charakterystyki do procesu 'DEMO PROJECT' - sprawdzenie czy wyświetla się się na
stronie Dashboard.
11. Test niepoprawnego dodania charakterystyki - niewypełnione pole Upper specificaon limit.
12. Test poprawnego dodania charakterystyki, a następnie rezultatów do danej charakterystyki i sprawdzenie raportu
– co najmniej czterech wartości z tabeli Results (Lab_20)
Wskazówka: Jak obliczać poszczególne wartości znaleźć można w specyfikacji SPC na moodle.agh.edu.pl