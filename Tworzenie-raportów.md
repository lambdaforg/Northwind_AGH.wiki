W naszej aplikacji użytkownik z uprawnieniami administratora ma dostęp do zakładki raportów w której znajdują się takie raporty, jak:
* raport najpopularniejszej kategorii,  
* raport najpopularniejszego produktu
* raport podsumowujący zarobki
* histogram przedstawiający najczęściej kupowane produkty
* raport miesięczny najpopularniejszej kategorii,  
* raport miesięczny najpopularniejszego produktu
* raport miesięczny podsumowujący zarobki
* raport niesprzedanych produktów w danym miesiącu
* raport kategorii bez sprzedanych produktów w danym miesiącu

# Sposób tworzenia raportów
Raporty zostały stworzone na dwa sposoby, na bezpośrednio stworzonym zapytaniu, lub na wygenerowanym za pomocą biblioteki dostępnej z poziomu Javy.

Przykładowe implementacje raportów:

![raporty2](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/raporty2.png?raw=true)  
Zapytanie tworzące histogram.

![raporty1](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/raporty1.png?raw=true)  
Zapytanie znajdujące najpopularniejsze kategorie  

![raporty3](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/raporty3.png?raw=true)  
Zapytanie zliczające zarobki w danym okresie