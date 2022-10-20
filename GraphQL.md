# What is this _GraphQL_?


>GraphQL is a query language for APIs and a runtime for fulfilling those queries with your existing data. GraphQL provides a complete and understandable description of the data in your API, gives clients the power to ask for exactly what they need and nothing more, makes it easier to evolve APIs over time, and enables powerful developer tools.

[grapql.org](https://graphql.org/)

## How to use?
1. In your browser goto http://localhost:8080/graphql
change inside of the settings the 
  "request.credentials": "include",

It may take some time for the container to start and run. Especially on the school MACs. Be patient. 😄

### How to write a simple query to receive data from the database?

2. On the left side write the code then click on the play button to see the result on the right side.
You can easily remove or add more variables to the query.

```graphql 
query {
  users {
    username
    id
  }
}

query {
  userByName(username: "user_name") {
    id
    username
    campus
    country
    firstname
    lastname
  }
}

query {
  user(id: *****) {
    id
    username
    campus
  }
}
```

### How to write a simple mutation to change data inside of the database?

```graphql
mutation {
  updateUsername(user: { id: *****, username: "new_name" }) {
    id
    username
  }
}
```