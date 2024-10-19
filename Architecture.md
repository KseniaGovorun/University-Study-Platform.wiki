<img src="https://github.com/user-attachments/assets/050e152c-f246-4e24-a060-473e09eab7d0" width="700" height="450">

## The main components of the architecture:
### Backend (ASP.NET Web App):

* Web application based on ASP.NET using C#.
* Performs the role of the server part of the application and is responsible for processing business logic, requests to the database, and file storage.
* Executes database queries via DB Queries and stores files in Blob Storage.

### Frontend (Angular):

* Angular is used for user interface (UI) development.
* The frontend requests data from the backend, receives Views from the ASP.NET Web App, and displays the result to the user.
* Angular interacts with the server through HTTP requests.

### Database (Firebase Database):

* Firebase Database is used as the data store.
* Processing of requests to the database is carried out from the backend through DB Queries, where ASP.NET processes and sends data to the database or receives it from there.

### User:

* The user interacts with the frontend by sending an HTTP request, for example through a web browser.
* The user receives the results as an Angular-generated interface that has already received data from the ASP.NET Web App.

### Server:

* The server processes HTTP requests from the user and sends them to the backend for processing logic and obtaining the necessary data.