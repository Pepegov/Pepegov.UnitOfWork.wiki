# About project

A unit of work is a useful template that simplifies working with database transactions. 

The encapsulated logic of the "Repository" pattern is inside the project, each instance of the repository has a common database context

# Getting started

## Installing from NuGet  
The core UnitOfWork package is [Pepegov.UnitOfWork](https://www.nuget.org/packages/Pepegov.UnitOfWork). The supported platforms are .NET 7

*For example try EntityFramework provider*
```bash
dotnet add package Pepegov.UnitOfWork
dotnet add package Pepegov.UnitOfWork.EntityFramework
```

Browse the [Pepegov.UnitOfWork](https://www.nuget.org/packages?q=Pepegov.UnitOfWork&frameworks=&tfms=&packagetype=&prerel=true&sortby=relevance) to see the available sinks, extensions and related third-party packages.

## Setup

Types are in the Pepegov.UnitOfWork namespace
```C#
using Pepegov.UnitOfWork;
using Pepegov.UnitOfWork.EntityFramework;
using Pepegov.UnitOfWork.EntityFramework.Configuration;
```

Configure UnitOfWorkManager and UnitOfWorkEntityFrameworkInstance in Dependency Injection container
```C#
var services = new ServiceCollection();

services.AddDbContext<ApplicationDbContext>();
        
services.AddUnitOfWork(x =>
{
    x.UsingEntityFramework((context, configurator) =>
    {
        configurator.DatabaseContext<ApplicationDbContext>();
    });
});
```

'AddUnitOfWork' method adds UnitOfWorkManager to di-container, with it, you can manage all UnitofWork instances of different providers

# Example

After adding UnitOfWork to di-container, you can pull the provider instance from UnitOfWorkManager

```C#
var provider = services.BuildServiceProvider();

var unitOfWorkManager = provider.GetService<IUnitOfWorkManager>()!;
var entityFrameworkInstance = unitOfWorkManager.GetInstance<IUnitOfWorkEntityFrameworkInstance>();
```

To work with data, pull the repository object from the current instance

```C#
var personRepository = entityFrameworkInstance.GetRepository<Person>();
personRepository.Insert(new Person() {Name = "My name"});
entityFrameworkInstance.SaveChanges();
```

## Transaction

UnitOfWorkInstance has methods for transaction:
 - BeginTransaction - creating and/or starting a transaction
 - CommitTransaction - Commit of the last transaction
 - RollbackTransaction - Rollback of the last transaction

```C#
entityFrameworkInstance.BeginTransaction();
var personRepository = entityFrameworkInstance.GetRepository<Person>();

var id = Guid.NewGuid();
personRepository.Insert(new Person() { Id = id, Name = "My name" });

try
{
    //same id has throw exception
    personRepository.Insert(new Person() { Id = id, Name = "My name" });
}
catch (Exception)
{
    entityFrameworkInstance.RollbackTransaction();
}

entityFrameworkInstance.CommitTransaction();
```