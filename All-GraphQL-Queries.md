Below are some sample queries you can try.

### Get all movies by director name

**Query**
```graphql
query ($name: String!) {
  moviesByDirector(directorname: $name) {
    nodes {
      id
      movies {
        title
      }
    }
  }
}
```

**Variables**

```json
{
  "name": "steven spielberg"
}
```
***
