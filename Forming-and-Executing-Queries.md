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
```GraphQL
query {
  Gene(ids: "NCBIGene:7852") {
    # rest of the query
  }
}
```
You can query multiple ids at once by passing an array into the `ids` argument. For example:
```GraphQL
query {
  Gene(ids: ["NCBIGene:1234","NCBIGene:7852"]) {
    # rest of the query
  }
}
```
You can also query entities of different types at the same time. For example:
```GraphQL
query {
  Gene(ids: "NCBIGene:7852") {
    # rest of the query
  }
  ChemicalSubstance(ids: "CHEMBL.COMPOUND:CHEMBL286494") {
    # rest of the query
  }
}
```
Then, specify the types that you would like to query the relationship to. For example, if you want to find the diseases that the `CXCR4` Gene has a relationship with:
```GraphQL
query {
  Gene(ids: "NCBIGene:7852") {
    Disease {
      # rest of the query
    }
  }
}
```
You can query for multiple types by specifying it inside of `Gene`. For example, if you want both the diseases and biological processes related to the `CXCR4` Gene:
```GraphQL
query {
  Gene(ids: "NCBIGene:7852") {
    BiologicalProcess {
      # rest of the query
    }
    Disease {
      # rest of the query
    }
  }
}
```
You can filter these second level (and deeper) queries by `predicates` and `apis` that are called. Both of these arguments are optional and can take a single value or an array of values.  
Note: both of these arguments take [`enums`](https://graphql.org/learn/schema/#enumeration-types) so they should not have quotes around them. Also, if you are using GraphQL playground, autocomplete will show you which enum values are allowed for that relationship.  
For example, if you only want to know the disease that the `CRCX4` Gene causes using the `SEMMED GENE API`:
```GraphQL
query {
  Gene(ids: "NCBIGene:7852") {
    Disease(predicates: causes, apis: SEMMED_Gene_API) {
      # rest of the query
    }
  }
}
```



## Executing Queries