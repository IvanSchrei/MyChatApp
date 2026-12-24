This is my personal Project for creating a ChatApp in .NET. There will be a Desktop and Web version of the ChatApp.
The Desktop Version is Windows only, and the Web Version is cross-platform. The Desktop version will be the main focus of this project,
but the Web version will be created as well.

I have yet to see how far i will take this project, especially in regards to Performance and Security.

Stack is the following:
- .NET 10
- Devexpress XPO as ORM
- Winforms for Desktop UI
- Blazor for Web UI
- MSSQL Server as DBMS
- SignalR for real-time communication

As i create this project i will document features, noteworthy bugs or issues here:

File Structure / What each Folder/Project does:
- Api: Backend / APi for both Desktop and Web. ASP.NET Core Web API project.
- Application: Actions and Logic, CreateUser etc. Class Library project
- Contracts: DTOs and Other Data structures that are being exchanged. Mostly used for API, Class Library project
- Desktop: Desktop Application, Winforms project
- Domain: Entities / Objects, (User, Message etc) Class Library project
- Infrastructure: XPO, implements Interfaces defined in Domain/Application. Class Library project
- Web: Web Application, Blazor project. SignalR is in here.


Also yes, in my initial commit i commited my .env (thank god it was still empty)


You probably read enough but if you should care (which you probably shouldnt):
Since this is a personal Project to learn and pass time i will not be using any AI to write code
although i might use it for debugging, documentation or organising my roadmap / plan of the project.
