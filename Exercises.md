# Exercise #1

Info:
- Review Root Query (get) vs Root Mutation (post)
- Go over an example of a query request
- Go over an example of a mutation request

Let's take a look at an example GraphQL Server.

Data Types
-
```
type Address {
    streetNumber: String
    streetName: String
    city: String
    state: String
    zipCode: String
}
```

```
type MenuItem {
    name: String
    price: Float
```

```
type Menu {
    items: [MenuItem]
}
```

```
type HoursItem {
    openTime: String
    closeTime: String
    dayOfWeek: String
```
```
type Hours {
    hours: [HoursItem]
}
```

```
type Shop {
    address: Address
    menu: Menu
    Hours: Hours
```

### Root Types

```
type RootQuery {
    allShops: [Shop]
    allItems: [MenuItem]
}
```

```
type RootMutation {
    addMenuItem(name: String, price: Float): MenuItem
}
```

Schema
-
```
schema {
    query: RootQuery
    mutation: RootMutation
}
```

GraphQL API endpoint
-

`https://api.coffeeland.com/v1/graphql`

Say we wanted to get a list of all Coffee Land shops and their street addresses. How would we go about doing that?

GraphQL requests are structured exactly like their responses, so responses only contain the data that was requested in the query. We know how to structure our request because of the `RootQuery` type! As you can see, we can grab shop data, and from that we can grab each shop's address data.

We would send the following query to the `https://api.coffeeland.com/v1/graphql` endpoint:
```
query {
    allShops {
        address {
            streetNumber
            streetName
    }
}
```
and receive the following response:
```
{
    "data": {
        "allShops": [
            {
                "address": {
                    "streetNumber": "123",
                    "streetName": "Java Way"
                }
            },
            {
                "address": {
                    "streetNumber": "456",
                    "streetName": "Mocha Ave"
                }
            },
            {
                "address": {
                    "streetNumber": "789",
                    "streetName": "Machiatto Lane"
                }
            }
        ]
    }
}
```
And what if we wanted to add a new `MenuItem`? The `RootMutation` type tells us exactly how to do so! In order to create a new menu item, we must provide the menu item's name and price.

By sending the following mutation:
```
mutation {
    addMenuItem(name: "Cinnamon Latte", price: 5.00) {
        id
        name
        price
}
```
we create the new `MenuItem` and then fetch the new object's `id`, `name` and `price`:
```
{
    "data": {
        "addMenuItem": {
            "id": 10,
            "name": "Cinnamon Latte",
            "price": 5.00
        }
    }
}
```

Prompt:
- Prompt for participants to write a query request
- Prompt for participants to write a mutation request

# Exercise #2

Info:
- Review Inputs
- Go over an example of a query request with inputs

Prompt:
- Prompt for participants to write a get request with inputs

# Exercise #3

Info:
- Review aliases
- Go over an example of a request using aliases

Prompt:
- Prompt for participants to write a post request with aliases

# Exercise #4

Info:
- Review fragments
- Go over an example of a request using fragments

Prompt:
- Prompt for participants to write a post request with fragments

# Exercise #5

Info:
- Review dynamic query variables
- Go over an example of a request using dynamic query variables

Prompt:
- Prompt for participants to write a post request with dynamic query variables