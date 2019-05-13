```csharp
// Create database factory
var databaseFactory = new SqlServerDatabaseFactory
{
    DatabaseImportSettings = new DatabaseImportSettings
    {
        ConnectionString = "server=(local);database=OnlineStore;integrated security=yes;",
        ImportTableFunctions = true,
        Exclusions =
        {
            "dbo.sysdiagrams",
            "dbo.fn_diagramobjects"
        }
    }
};

// Import database
var database = databaseFactory.Import();

// Create instance of Dapper Project
var project = new DapperProject
{
    Name = "OnlineStore.Core",
    Database = database,
    OutputDirectory = @"C:\Projects\OnlineStore.Core"
};

/* Apply settings for project */

project.GlobalSelection(settings =>
{
    settings.ForceOverwrite = true;
    settings.UpdateExclusions = new List<string> { "CreationUser", "CreationDateTime", "Timestamp" };
    settings.InsertExclusions = new List<string> { "LastUpdateUser", "LastUpdateDateTime", "Timestamp" };
});

// Build features for project, group all entities by schema into a feature
project.BuildFeatures();

/* Add event handlers to before and after of scaffold */

project.ScaffoldingDefinition += (source, args) =>
{
    // Add code to perform operations with code builder instance before to create code file
};

project.ScaffoldedDefinition += (source, args) =>
{
    // Add code to perform operations after of create code file
};

// Scaffolding =^^=
project
    .ScaffoldEntityLayer()
    .ScaffoldDataLayer();
```

:warning: This code snippet works with [`Online Store database`](https://github.com/hherzl/EntityFrameworkCore2ForTheEnterprise/tree/master/Resources/Database)
