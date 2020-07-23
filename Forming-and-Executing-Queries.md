# Forming and Executing Queries
1. [GraphQL Endpoint](#graphql-endpoint)
2. [Forming Queries](#forming-queries)

## GraphQL Endpoint
The GraphQL API has only a single endpoint for queries.  
During local development, the endpoint is most likely at
```
http://localhost:4000/graphql
```
Our GraphQL endpoint is at  
```
https://api.bte.ncats.io/graphql
```

## Forming Queries
Read about the basics of forming GraphQL queries [here](https://graphql.org/learn/queries/).  

To form a query for the Biothings Explorer GraphQL API, first specify an entity that you would like to find relationships for. For example, if you want to find relationships to the `CXCR4` Gene (which has an `NCBIGene` id of `7852`), the first level of the query would be
```js
query {
  Gene(ids: "NCBIGene:7852") {
    //rest of the query
  }
}
```
You can query multiple ids at once by passing an array into the `ids` argument. For example:
```js
query {
  Gene(ids: ["NCBIGene:1234",NCBIGene:7852"]) {
    //rest of the query
  }
}
```


## Executing Queries