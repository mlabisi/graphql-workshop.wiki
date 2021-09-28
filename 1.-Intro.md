
Before we can begin to interact with a GraphQL API, we first have to understand what exactly a GraphQL server is! 

> A GraphQL Server is a graph of data made available to clients by a well-defined schema behind a single API endpoint.

Let's break down this definition to truly understand what a GraphQL API is.

- **A GraphQL Server is a graph of data**. The data behind a GraphQL server is defined in an Object-Oriented fashion, with types that include references to other data types, ultimately forming a graph.

- **A GraphQL Server is made available to clients by a well-defined schema**. This schema is also known as the root node of the graph, and it clearly defines how the underlying graph can be accessed. This is done by providing the following operations: a `query`, which mirrors an HTTP GET, and a `mutation`, which mirrors an HTTP POST. Since these operations are exposed at the root of the graph, they are often referred to as the `RootQuery` and the `RootMutation`. Both of these root types reference one data type, which in turn can carry references to many more data types, and so on and so forth. 

- **A GraphQL Server is exposed by a single API endpoint**. This endpoint is an external representation of the root node of the underlying graph.

In a nutshell, GraphQL servers are built with the client in mind, allowing clients to request any data (within reason) in a single API call.
