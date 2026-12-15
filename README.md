# Learning Angular with .NET programming
Learning Angular with .NET

By Rafael Xolio

## Resources
- [MDN: JavaScript Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)

## Setup Environment

- NVM(Node Version Manager) https://www.nvmnode.com/guide/download.html
- 

## Create projects

1. Open Gitbash

2. Create API .NET Solution

```cmd
$dotnet --info
$dotnet -h
$dotnet new list
$dotnet new sln
$dotnet new webapi -o [APIName] -controllers
$dotnet new classlib -o [LibName]

$dotnet sln add [projectName]

$dotnet add reference ../infrastructure

$dotnet restore
$dotnet run

$dotnet watch

```
<img width="927" height="417" alt="image" src="https://github.com/user-attachments/assets/e508280b-90ed-4dbb-83f2-45ed79c9f5fe" />

Adding certificates for hhtps
$dotnet dev-certs https --trust
<img width="1070" height="160" alt="image" src="https://github.com/user-attachments/assets/63963adf-2fed-4210-91f4-8196612ec0a8" />


Adding swagger to .net 10+
``` cmd
dotnet add package Swashbuckle.AspNetCore.SwaggerUI
```

Install EF
```cmd
dotnet tool install -g dotnet-ef
```
Create new migration

```cmd
dotnet ef migrations add InitialCreate -o Data/Migrations
```
Update Database

```cmd
dotnet ef database update
```

Run Docker 
```cmd
docker compose up -d
```
<img width="807" height="185" alt="image" src="https://github.com/user-attachments/assets/914f3476-707b-4888-aad5-ce8114a23b79" />
<img width="1612" height="922" alt="image" src="https://github.com/user-attachments/assets/481a16f2-8bc8-4462-b536-01db18473e9d" />


```cmd
docker compose down
```

## Update API
Update API after adding changes

```cmd
dotnet watch
```

If error when run 'dotnet watch'
```cmd
dotnet clean
dotnet restore

## Add gitignore file

```
dotnet new gitignore
```
