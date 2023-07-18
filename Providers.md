# EntityFramework

## Configuration

Add the Pepegov.UnitOfWork.EntityFramework package to the project.

```bash
$ dotnet add package Pepegov.UnitOfWork.EntityFramework
```

Pepegov.UnitOfWork.EntityFramework use DbContext from Microsoft.EntityFrameworkCore. Create and configure the database context.

```C#
public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options) { }

    public DbSet<Person> Persones { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlite("Data Source=ef.test.sqlite");
        base.OnConfiguring(optionsBuilder);
    }
}
```

Then use the "UsingEntityFramework" method for the IUnitOfWork RegistrationConfigurator in which to put the database context.

```C#
services.AddUnitOfWork(x =>
{
    x.UsingEntityFramework((context, configurator) =>
    {
        configurator.DatabaseContext<ApplicationDbContext>();
    });
});
```

Now you can pull the UnitOfWork Manager from the di container, where the IUnitOfWorkEntityFrameworkInstance instance is located.

```C#
var unitOfWorkManager = provider.GetService<IUnitOfWorkManager>()!;
var entityFrameworkInstance = unitOfWorkManager.GetInstance<IUnitOfWorkEntityFrameworkInstance>();
```

## Tracking

EntityFramework has the functionality of tracking entity changes, so UnitOfWork EntityFramework Instance implements the IUnitOfWorkTrackingInstance interface that adds the SaveChanges and SaveChangesAsync methods.

```C#
var personRepository = entityFrameworkInstance.GetRepository<Person>();

//To enable tracking for a specific entity, specify the "disableTracking" parameter as true.
var trackingEntity = personRepository.GetFirstOrDefault(predicate: x => x.Id == id, disableTracking: false);

if (trackingEntity != null)
    trackingEntity.LastName += "Tracking";

entityFrameworkInstance.SaveChanges();
```

If you are not going to use the SaveChanges or SaveChangesAsync methods, then do not return entities with tracking, because this slows down the application.

```C#
var unstackingEntity = personRepository.GetFirstOrDefault(predicate: x => x.Id == id);
```

You can also turn off auto detect changes using the SetAutoDetectChanges method.

```C#
entityFrameworkInstance.SetAutoDetectChanges(false);
```

# MongoDb

## Configuration

Add the Pepegov.UnitOfWork.MongoDb package to the project.

**If you have written a value in the ConnectionString field, then the other fields are not taken into account**

```bash
$ dotnet add package Pepegov.UnitOfWork.MongoDb
```

Configure your context in one of the following ways:

- appsettings.json 
```json
{
    "DatabaseSettings": {
        "ConnectionString": "mongodb://localhost:27017/?readPreference=primary&ssl=false&directConnection=true",
        "Credential": {
            "Login": "root",
            "Password": "qweQWE123"
        },
        "ApplicationName": "unitofwork_mongodb_example",
        "ReplicaSetName": "rs0",
        "DatabaseName": "MyDatabase",
        "Hosts": [ "localhost" ],
        "MongoDbPort": 27017,
        "VerboseLogging": false,
        "DirectConnection": true
    }
}
```
- Action\<Settings\>
```C#
services.AddUnitOfWork(x =>
{
    x.UsingMongoDb((context, configurator) =>
    {
        configurator.DatabaseContext(settings =>
        {
            //settings.ConnectionString = "mongodb://localhost:27017/?readPreference=primary&ssl=false&directConnection=true";
            settings.Credential = new CredentialSettings("root", "qweQWE123");
            settings.ApplicationName = "Pepegov.UnitOfWork.MongoDb.Test";
            settings.DatabaseName = "pepegov_unitofwork_mongoDb_test";
            settings.Hosts = new[] { "localhost" };
            settings.MongoDbPort = 27017;
            settings.VerboseLogging = true;
            settings.DirectConnection = true;
        });
    });
});
```

## Transaction

The usual Mongо database in standalone mode does not support transactions. To enable transaction support, use replicas for Mongo databases.

- Configure MongoDb ReplicaSet. You can use this [docker-compose](https://github.com/Pepegov/DockerComposeFiles/blob/master/src/mongo/replicaSet/docker-compose.yml).
- After deploying the databases, you need to connect them to a replica. Use this [query](https://github.com/Pepegov/DockerComposeFiles/blob/master/src/mongo/replicaSet/setting-up-replica-set.nosql).
- Add the "ReplicaSetName" setting to your configuration. In the example, the ReplicaSetName = "rs0'.



