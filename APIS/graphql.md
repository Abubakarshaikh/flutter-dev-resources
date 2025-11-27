### GraphQL Response Example (JSON)

Agar aap GraphQL query bhejte hain:

```graphql
query {
  user(id: "1") {
    id
    name
    email
  }
}
```

Toh response JSON is tarah ka hota hai:

```json
{
  "data": {
    "user": {
      "id": "1",
      "name": "Ali",
      "email": "ali@example.com"
    }
  }
}
```

### Multiple Users (List) Example

Agar aap sab users ki list lene ke liye query bhejte hain:

```graphql
query {
  users {
    id
    name
  }
}
```

Toh response JSON is tarah ka hota hai:

```json
{
  "data": {
    "users": [
      { "id": "1", "name": "Ali" },
      { "id": "2", "name": "Sara" }
    ]
  }
}
```

### Nested Object Example

Agar aap kisi user ke saath uske posts ki bhi maloomat chahte hain:

```graphql
query {
  user(id: "1") {
    id
    name
    posts {
      id
      title
    }
  }
}
```

Toh response JSON is tarah ka hota hai:

```json
{
  "data": {
    "user": {
      "id": "1",
      "name": "Ali",
      "posts": [
        { "id": "101", "title": "First Post" },
        { "id": "102", "title": "Second Post" }
      ]
    }
  }
}
```

### Error Response Example

Agar aap kisi aise user ki maloomat lene ki koshish karte hain jo maujood nahi hai:

```graphql
query {
  user(id: "999") {
    id
    name
  }
}
```

Toh response JSON is tarah ka hota hai:

```json
{
  "data": {
    "user": null
  },
  "errors": [
    {
      "message": "User not found",
      "path": ["user"],
      "extensions": { "code": "NOT_FOUND" }
    }
  ]
}
```

### Bulk Data Send Karne Ka Example (Mutation)

Agar aap ek hi request me bohat saare users add karna chahte hain:

```graphql
mutation {
  addUsers(users: [
    { name: "Ali", email: "ali@example.com" },
    { name: "Sara", email: "sara@example.com" }
  ]) {
    id
    name
    email
  }
}
```

Is mutation ka response JSON is tarah ka ho sakta hai:

```json
{
  "data": {
    "addUsers": [
      { "id": "1", "name": "Ali", "email": "ali@example.com" },
      { "id": "2", "name": "Sara", "email": "sara@example.com" }
    ]
  }
}
```

Aap isi tarah kisi bhi type ka bulk data (jaise posts, products, etc.) bhej sakte hain, sirf mutation ka naam aur input fields change karni hongi.

### Firebase Functions + Any Language se GraphQL API

Aap Firebase Cloud Functions me JavaScript/TypeScript (ya kisi supported language) ka use karke GraphQL API bana sakte hain. Iske liye aap `apollo-server-express` ya `express-graphql` jaise packages ka istemal karte hain.

**Example (JavaScript/TypeScript):**

```js
const functions = require('firebase-functions');
const express = require('express');
const { ApolloServer, gql } = require('apollo-server-express');

const typeDefs = gql`
  type Query {
    hello: String
  }
`;

const resolvers = {
  Query: {
    hello: () => 'Hello from GraphQL on Firebase!',
  },
};

const server = new ApolloServer({ typeDefs, resolvers });
const app = express();
server.start().then(() => {
  server.applyMiddleware({ app, path: '/', cors: true });
});

exports.graphql = functions.https.onRequest(app);
```

Aap isi tarah Python, Go, ya kisi aur supported language me bhi apni GraphQL API bana sakte hain, lekin Firebase Functions ka primary support JavaScript/TypeScript ke liye hai.

### Flutter se HTTP Firebase Function par GraphQL Request

Agar aap callable function nahi, balkeh HTTP endpoint use kar rahe hain, toh Flutter me aap `http` package se POST request bhej sakte hain:

**Example Flutter Code:**

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

void callGraphQL() async {
  final url = 'https://<your-region>-<your-project>.cloudfunctions.net/graphql';
  final query = '''
    query {
      user(id: "1") {
        id
        name
      }
    }
  ''';

  final response = await http.post(
    Uri.parse(url),
    headers: {'Content-Type': 'application/json'},
    body: jsonEncode({'query': query}),
  );

  if (response.statusCode == 200) {
    final data = jsonDecode(response.body);
    print(data);
  } else {
    print('Error: ${response.statusCode}');
  }
}
```

- `<your-region>` aur `<your-project>` apne Firebase project ke hisaab se replace karein.
- `body` me GraphQL query JSON format me bheji jati hai (`{ "query": "..." }`).

### Kya Ye Tarika 90% Developers Use Karte Hain?

Haan, zyada tar developers isi tarah Firebase Functions par GraphQL API banate hain aur Flutter/React Native/JS se HTTP POST request bhejte hain. Ye approach simple, scalable aur industry standard hai.

Aksar developers ye steps follow karte hain:

1. Firebase Functions me GraphQL server setup karte hain (jaise upar example me diya hai).
2. Flutter app me `http` package se POST request bhejte hain.
3. Response ko JSON ki tarah parse kar lete hain.

Yani, jo tarika upar diya gaya hai, woh industry standard hai aur aam tor par 90% developers isi tarah implement karte hain.

### Kya GraphQL me Simple Map/JSON Bhej Sakte Hain?

Nahi, GraphQL API me aapko query hamesha ek string ki form me bhejni hoti hai, simple map/json nahi. Server expect karta hai ke `{ "query": "..." }` format ho. Agar aap sirf map/json (jaise `{ "user": { "id": "1" } }`) bhejenge toh GraphQL server usay samjhega nahi.

**Sahi Tareeqa:**
```json
{
  "query": "query { user(id: \"1\") { id name } }"
}
```

**Ghalat Tareeqa (ye kaam nahi karega):**
```json
{
  "user": { "id": "1" }
}
```