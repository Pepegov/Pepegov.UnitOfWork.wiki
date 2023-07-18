All providers implement the IUnitOfWorkInstance interface, which has a number of standard methods for working with the general database context.

# Transaction

- BegingTransaction - Creates and/or initializes a transaction in the contest.
- CommitTransaction - Commit a transaction in context.
- RollbackTransaction - Rollback a transaction in context.

Each of these methods can throw a NotSupportedException if the database is incorrectly configured for transactions

# LastSaveChangesResult

A class that helps determine the status of a transaction. 

You should use the "IsOK" field before reading the latest results.
```C#
if (_mongoInstance.LastSaveChangesResult!.IsOk)
{
    _mongoInstance.RollbackTransaction();
}
```

An exception can be written in it. 
```C#
_logger.LogInformation(_mongoInstance.LastSaveChangesResult.Exception.Message);
```
