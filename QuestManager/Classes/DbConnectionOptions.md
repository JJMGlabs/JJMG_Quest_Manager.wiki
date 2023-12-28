The DbConnectionOptions class encapsulates the configuration settings necessary for establishing a connection to the database used by the QuestManager application.

### Properties
BasePath: Specifies the base path or connection string for the database.        
DbName: Specifies the name of the database to connect to.       
CollectionName: Specifies the name of the collection within the database where data is stored.

### Usage
Based on the standard options pattern from .Net used to inject a section of configuration 
``````
        DbConnectionOptions _options;

        public QuestDbConnection(IOptions<DbConnectionOptions> dbConnectionOptions)
        {
            _options = dbConnectionOptions.Value;

            ...The rest of the class here
``````

