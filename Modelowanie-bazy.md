# Baza Northwind
Nasza baza została stworzona na podstawie bazy danych Northwind, która opisuje system sprzedaży produktów. Posiada ona takie funkcje jak przechowywanie danych o zamówieniach, produktach, klientach, stanów magazynowych, czy też dane o pracownikach.
Schemat bazy danych wygląda następująco:
![baza northwind](https://github.com/lambdaforg/Northwind_AGH/blob/master/docs/BazaNorthwind_tabele.png?raw=true)

# Implementacja bazy dokumentowej MongoDB
Zaimplementowane przez nas
## Tabela Order
> {  
>     "_id": 1000,   
>     "orderDate": {  
>         "$date": "2019-10-31T19:05:13.000Z"  
>     },  
>     "requireDate": {  
>         "$date": "2019-11-02T19:05:13.000Z"  
>     },  
>     "shippedDate": {  
>         "$date": "2019-11-05T19:05:13.000Z"  
>     },  
>     "freight": 0,   
>     "shipName": "Cristopher Luettgen",  
>     "shipAddress": "Mount",  
>     "shipCity": "Keelyton",  
>     "shipRegion": "Missouri",  
>     "shipPostalCode": "55430",  
>     "shipCountry": "Tuvalu",  
>     "orderDetails": [{  
>         "productID": 1000,  
>         "unitPrice": 106,  
>         "quantity": 8  
>     }, {  
>         "productID": 1001,  
>         "unitPrice": 110,  
>         "quantity": 8  
>     }, {  
>         "productID": 1002,  
>         "unitPrice": 397,  
>         "quantity": 3  
>     }],  
>     "_class": "com.northwind.entities.Order"  
> }  

## Tabela Category
## Tabela Product
## Tabela Role
## Tabela Supplier
## Tabela User