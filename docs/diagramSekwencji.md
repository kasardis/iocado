# Diagram sekwencji - wyszukiwanie przepisów

```
@startuml

actor "Użytkownik" as User

participant "Wyszukiwarka" as SearchEngine
participant "System rekomendacji" as ReccomendationSystem
participant "Katalog przepisów" as RecipeCatalog
participant "Baza danych użytkowników" as UserDatabase

User -> SearchEngine: Wyszukaj przepisy 

activate SearchEngine

SearchEngine -> User: Jakie są aktualne wymagania?
User --> SearchEngine: Prześlij wymagania

alt Użytkownik przesłał puste wymagania
    activate UserDatabase
    SearchEngine -> UserDatabase: Jakie są stałe wymagania użytkownika?
    UserDatabase --> SearchEngine: Prześlij stałe wymagania
    deactivate UserDatabase
end

activate ReccomendationSystem

SearchEngine -> ReccomendationSystem: Podaj przepisy zgodne z wymaganiami

activate RecipeCatalog

ReccomendationSystem -> RecipeCatalog: Podaj przepisy zgodne z wymaganiami
RecipeCatalog --> ReccomendationSystem: Prześlij listę przepisów zgodnych z wymaganiami

deactivate RecipeCatalog

ReccomendationSystem --> SearchEngine: Prześlij listę przepisów w kolejności rekomendacji

deactivate ReccomendationSystem

SearchEngine --> User: Wyświetl listę przepisów

deactivate SearchEngine

@enduml
```

![Diagram sekwencji](./diagramSekwencji.png)

## Decyzje projektowe

### Rozdzielenie katalogu przepisów i bazy danych użytkowników
Rozważyliśmy dwie opcje: (1) osobny katalog przepisów i baza danych użytkowników oraz (2) jedna baza danych. 
W przypadku (1) te dwie bazy danych mogą być modułami jednej bazy danych bądź kompletnie rozdzielone, podczas gdy opcja (2) nie pozwala nam na wybór różnych technologii do obu modułów - opcja (1) daje nam większą elastyczność.
Oddzielenie bazy danych użytkowników pozwala także na izolację wrażliwych danych - co ułatwia kontrolę dostępu i zwiększenie bezpieczeństwa.
Również opcja (1) jest czytelniejsza - każdy z modułów ma jedno konkretne zadanie, co jest zgodne z Single Responsibility Principle.  

### Kolejność zapytań systemów (Wyszukiwarka -> System rekomendacji -> Katalog przepisów)
Rozpatrywaliśmy parę propozycji: (1) wyszukiwarka odpytuje katalog przepisów o przepisy a następnie przesyła je do ustawienia przez system rekomendacji i
(2) wyszukiwarka pyta system rekomendacji o przepisy, następnie system rekomendacji sam odpytuje katalog przepisów o dane, ostatecznie wszystko wraca przez system rekomendacji do wyszukiwarki.
Zdecydowaliśmy wybrać rozwiązanie (2), gdyż zmniejsza ono ilość danych do przesłania. W przypadku (1) wyszukiwarka musi pobrać przepisy 2 krotnie, raz od katalogu przepisów a drugi od systemu rekomendacji.
W konsekwencji wybrania (2) rozwiązania odciążona jest wyszukiwarka zwiększając responsywność przy dużej ilości użytkowników.


### Uwzględnienie opcji pustych wymagań
Gdy wyszukiwarka otrzyma zapytanie od użytkownika, musi ustalić w jakim trybie ma pracować:
(1) według stałych wymagań zapisanych w bazie danych lub
(2) według aktualnych wymagań podanych przez użytkownika.
Pierwsza propozycja rozwiązania tego problemu zakłada, że wyszukiwarka odpytuje bazę danych użytkowników i sprawdza,
czy użytkownik ma zapisane jakieś stałe wymagania. Wówczas, jeśli ma zapisane stałe wymagania to wyszukiwanie następuje
z ich uwzględnienien, w przeciwnym wypadku użytkownik proszony jest o podanie wymagań tymczasowych.
Takie rozwiązanie byłoby mało wymagające dla użytkownika (nie wymagałoby dodatkowych interakcji), jednak w dużej mierze ograniczałoby jego
kontrolę nad działaniem aplikacji. Użytkownik nie mógłby łatwo podać swoich tymczasowych wymagań w danym wyszukiwaniu (musiałby zmieniać
je na stałe aby cokolwiek wyszukać). Wybraliśmy zatem inną opcję, w której wyszukiwarka odpytuje użytkownika o jego aktualne wymagania
i tylko w przypadku uzyskania pustych wymagań korzysta ze stałych preferencji. W ten sposó użytkownik zachowuje pełną kontrolę nad aktualnym
procesem wyszukiwania i może szybko wprowadzić swoje aktualne preferencje. Kosztem jest zwiększenie stopnia skomplikowania interfejsu
poprzez dodatkową interakcję z użytkownikiem.
