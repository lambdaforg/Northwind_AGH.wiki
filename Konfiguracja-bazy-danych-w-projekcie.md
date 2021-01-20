Do edytowania projektu możemy użyć aplikacji od JetBrains pt. IntelliJ. Aby skonfigurować połączenie z serwerem MongoDB, posłużyliśmy się plikiem

`src/main/resources/application.properties`

gdzie dodajemy kod odpowiedzialny za połączenie z bazą (nazwa bazy, port oraz host):

`spring.data.mongodb.host=localhost`

`spring.data.mongodb.port=27017`

`spring.data.mongodb.database=Northwind`


Baza danych zostanie utworzona automatycznie tak jak późniejsze kolekcje, dlatego do konfiguracji wystarczy samo połączenie, a później stworzenie odpowiednich kolekcji.
