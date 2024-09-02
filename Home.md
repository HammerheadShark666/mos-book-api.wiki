### Api - Book (**mos-book-api**)
 
&nbsp;  
    
![Book Api](https://github.com/user-attachments/assets/43355648-b201-4ca0-962d-5d309c809fc7)

&nbsp;

The Book Api provides functionality for book data.

The endpoints available are:
 
* Get - **/book/{id}**, gets the book based on id. 
* Get - **/book/title/{criteria}**, gets the books based on search criteria.  
* Post - **/book/add**, add a book.  
* Put - **/book/update**, update a book.  
* Delete - **/book/{id}**, delete a book.  



Security is via jwt token.

The Authentication Api is based on .NET 8, uses the MediatR design pattern and runs on a docker container.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure App Service.

The workflow that carries out the CI/CD also executes a Postman collection of tests on the deployed api.

### Code

The code for **mos-book-api** can be found at [code](https://github.com/HammerheadShark666/mos-book-api)

