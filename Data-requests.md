In Syncmesh, there is one unified way to query, mutate and aggregate data: The Syncmesh Request.

## General Structure

The query has the following parameters:

* `"query"`: Contains the GraphQL query
* `"variables"`: dictionary type to specify GraphQL query variables (optional)
* `"database"`: Specifies the MongoDB database to query on (optional, default value is "syncmesh")
* `"collection"`: Specifies the MongoDB collection to query on (optional, default value is "sensor_data")
* `"request_type"`: Specifies the SyncMesh request type. Currently, "aggregate" and "collect" are supported.
* `"external_nodes"`: list of all addressable external SyncMesh nodes for data collection/aggregation (optional)
* `"use_meta_data"`: boolean whether the stored syncmesh metadata of external nodes should be used for collection/aggregation (optional, default is false)
* `"radius"`: range filter in kilometers, applied to stored external nodes (optional)

Let's take a look at available operations:

## Collection queries

With collection queries, the GraphQL function `sensors` is used. you can set a `limit` and a `start_time` or `end_time`. all three parameters are optional, if none are used, all documents in the collection are returned.

An example query for a specific time range with a limit of 10 documents:

```json
{
  "query": "{sensors(limit: 10, start_time: \"2017-06-26T00:00:00Z\", end_time: \"2017-07-01T00:00:00Z\"){temperature humidity timestamp}}",
  "database": "syncmesh",
  "collection": "sensor_data",
  "request_type": "collect"
}
```

A query for a collection with external nodes looks like this:

```json
{
  "query": "{sensors(limit: 1, start_time: \"2017-06-26T00:00:00Z\", end_time: \"2017-08-01T00:00:00Z\"){temperature humidity timestamp}}",
  "database": "syncmesh",
  "collection": "sensor_data",
  "request_type": "collect",
  "external_nodes": ["http://some.random.ip:8080/function/syncmesh-fn"]
}
```

Notice that the return will be 2 entries, since the query limit of 1 applies to each node, end the result is a combination of all queries.


For fetching a single document, `sensor` instead of `sensors` is used. 

An example query fetching a document with a specific ID:

```json
{
  "query": "{sensor(_id: \"60e0615f39dc2d7833bdb9c9\"){temperature}}",
  "database": "syncmesh",
  "collection": "sensor_data",
  "request_type": "collect"
}
```

### Querying with variables

You can also use variables instead of writing everything into the query. An advantage of doing this is you have shorter
lines in the request, you also don't need to escape strings. An example for querying a document with an ID:

```json
{
  "query": "query sensor($id: ID!){sensor(_id: $id){temperature}}",
  "database": "syncmesh",
  "variables": {
    "id": "60e9a27ec17cbf8c64ee8796"
  },
  "collection": "sensor_data",
  "request_type": "collect"
}
```

If you are interested in the specific variable syntax, [read the official GraphQL documentation](https://graphql.org/learn/queries/#using-variables-inside-fragments).

## Aggregation query

Aggregation queries combine the data into average values. For this, we use `sensorsAggregate` with optional start and end time values:

```json
{
  "query": "{sensorsAggregate(start_time: \"2017-06-26T00:00:00Z\", end_time: \"2017-07-01T00:00:00Z\"){average_humidity average_pressure average_temperature}}",
  "database": "syncmesh",
  "collection": "sensor_data",
  "request_type": "aggregate"
}
```