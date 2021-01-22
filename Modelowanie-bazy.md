# Baza Northwind
Nasza baza została stworzona na podstawie bazy danych Northwind, która opisuje system sprzedaży produktów. Posiada ona takie funkcje jak przechowywanie danych o zamówieniach, produktach, klientach, stanów magazynowych, czy też dane o pracownikach.
Schemat bazy danych wygląda następująco:
![baza northwind](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/BazaNorthwind_tabele.png?raw=true)

# Implementacja bazy dokumentowej MongoDB
## Dokument Order
Order była główną tabelą, która skorzystała ze zmiany bazy z relacyjnej na dokumentową, na stanie się dokumentem z możliwością zagnieżdżenia informacji, powtórzenia pewnych danych, tak zwanej redundancji danych, na korzyść wygody w tworzeniu zapytań, raportów. Będące osobną tabelą szczegóły zamówienia zostały zastąpione zagnieżdżonym dokumentem zawierającym te same informacje i nie wymagającym bycia osobnym dokumentem w naszej opinii.  
![order](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/order2.png?raw=true)  
![order](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/order.png?raw=true)  
## Dokument User
Dokument stworzony w celu autentykacji i autoryzacji użytkownika.  
![user](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/user2.png?raw=true)  
![user](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/user.png?raw=true)  
## Dokument Category
Dokument, który wygląda identycznie jak tabela Category   
![category](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/category2.png?raw=true)  
![category](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/category.png?raw=true)  
## Dokument Product
Dokument Product wygląda identycznie jak tabela z bazy Northwind  
![product](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/product2.png?raw=true)  
![product](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/product.png?raw=true)  
## Dokument Role
Dokument Role wygląda identycznie jak tabela z bazy Northwind  
![role](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/role2.png?raw=true)
![role](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/role.png?raw=true)
## Tabela Supplier
Dokument Supplier wygląda identycznie jak tabela z bazy Northwind  
![supplier](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/supplier2.png?raw=true)
![supplier](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/supplier.png?raw=true)