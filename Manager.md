UnitOfWorkManager is used to work with instances of UnitOfWork providers.

# Configure

The AddUnitOfWork method for IServiceCollection adds IUnitOfWorkManager implementations to the di-container, which stores all implementations of IUnitOfWorkInstance instances.

```C#
services.AddUnitOfWork(x =>
{
});
```

To add your IUnitOfWork Instance, use the AddUnitOfWorkInstance method or download the desired provider from the Nuget gallery (for example, Pepegov.UnitOfWork.EntityFramework)

```C#
services.AddUnitOfWork(x =>
{
    x.AddUnitOfWorkInstance(<your IRegistrationUnitOfWorkFactory>);
    x.UsingEntityFramework((context, configurator) =>
    {
        configurator.DatabaseContext<your DbContext>();
    });
});
```

# Methods

AddInstance - adds an IUnitOfWorkInstance object to the internal list
GetInstance<TInstance> - get an IUnitOfWorkInstance object by TInstance type

SaveChanges - if IUnitOfWorkInstance is an IUnitOfWorkTrackingInstance, then all the changes spent are saved.
CommitTransactions, RollbackTransactions - working with transactions in IUnitOfWorkInstance instances 