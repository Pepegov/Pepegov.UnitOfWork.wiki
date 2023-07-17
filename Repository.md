The project implements the repository pattern. This allows you not to write an implementation for each entity, but to use a ready-made approach

You can get the repository using the GetRepository<TEntity> method from any instance of the provider implementing IRepositoryFactory

```C#
var yourRepository = unitOfWorkInstance.GetRepository<your Entity>();
```
All repositories have a single context, which makes it easier to set transactions

# Interfaces

IRepository - implements standard CRUD operations such as:
 - Find (by primary keys)
 - Insert
 - Update
 - Delete

IRepositoryLinq - implements LINQ methods such as:
 - GetFirstOrDefault
 - GetAll
 - Count
 - Exist
 - Min
 - Max
 - Average
 - Sum

In addition to interfaces for the logic of working with entities, there is an IRepositoryFactory interface, which is needed to indicate that the IUnitOfWorkInstance instance can return repositories
