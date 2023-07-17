# Configuration

Pepegov.Unit Of Work.EntityFramework use DbContext from Microsoft.EntityFrameworkCore. Create and configure the database context.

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

Now you can pull the UnitOfWork Manager from the di container, where the IUnitOfWorkEntityFrameworkInstance instance is located

```C#
var unitOfWorkManager = provider.GetService<IUnitOfWorkManager>()!;
var entityFrameworkInstance = unitOfWorkManager.GetInstance<IUnitOfWorkEntityFrameworkInstance>();
```