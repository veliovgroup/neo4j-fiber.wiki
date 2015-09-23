Connector to Neo4j, with basic Neo4j REST API methods implementation.

##### **`new Neo4jDB([url, credentials])`** - Connect to DB
 - `url` {*String*} - URL to Neo4j like: `http://localhost:7474`, this package supports `https://` protocol. This argument is optional, you may put URL into environment variable `NEO4J_URL` or `GRAPHENEDB_URL`
 - `credentials` {*Object*} - This argument is optional, you may omit it if your Neo4j has no authentication.
 - `credentials.username` {*String*} - Username. Alias: `user`
 - `credentials.password` {*String*} - Password. Alias: `pass`
 - Returns: {*Neo4jDB*}
```coffee
db = new Neo4jDB 'http://localhost:7474', {username: 'neo4j', password: '1234'}
```

-----

##### **`propertyKeys()`** - List all property keys ever used in the database
 - Returns: {*[String]*}
```coffee
db.propertyKeys()
```