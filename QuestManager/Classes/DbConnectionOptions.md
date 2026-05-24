The DbConnectionOptions class encapsulates the configuration settings necessary for establishing a connection to the database used by the QuestManager application.

### Properties
BasePath: Specifies the base path or connection string for the database.        
DbName: Specifies the name of the database or folder.       
CollectionName: Specifies the filename of the JSON file where data is stored or database collection.
RootObject: Optionally Specifies the root object name that wraps the data in the JSON file. If adapting the code to support a database this would be a field inside the RootObject for example.

### Usage
Based on the standard options pattern from .Net used to inject a section of configuration 
``````
        DbConnectionOptions _options;

        public QuestDbConnection(IOptions<DbConnectionOptions> dbConnectionOptions)
        {
            _options = dbConnectionOptions.Value;

            ...The rest of the class here
``````

