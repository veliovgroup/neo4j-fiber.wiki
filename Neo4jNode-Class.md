*Represents Node, Labels, Degree and Properties API(s).*
*Most basic way to work with nodes.*
*This class is event-driven and all methods is chainable.*


##### `db.nodes([id, reactive])`
*Create or get node object.*
 - If no arguments is passed, then new node will be created.
 - If first argument is number, then node will be fetched from Neo4j
 - If first argument is Object, then new node will be created with passed properties

*Might be reactive data source, if `_isReactive` passed as `true` - data of node will be updated before returning.*

 - `id` {*Number* | *Object*}  - [Optional], see description above
 - `reactive` {*Boolean*}  - if passed as `true` - data of node will be updated before returning
 - Returns: {*Neo4jNode*} - Neo4jNode instance
```coffee
db.nodes().get()
db.nodes({prop: 'value'}).get()
db.nodes(123).get()
```