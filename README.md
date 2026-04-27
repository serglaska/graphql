# GraphQL — 100 питань і відповідей

> Питання розбиті на три рівні: **Junior**, **Middle**, **Senior**.
> Натисніть на **🔮 Відповідь** щоб розкрити пояснення.

---

## Зміст
- [Junior (1–35)](#junior-1--35)
- [Middle (36–70)](#middle-36--70)
- [Senior (71–100)](#senior-71--100)

---

## Junior (1–35)

---

### 1. Що таке GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**GraphQL** — це мова запитів для API та середовище виконання цих запитів, розроблена Facebook у 2012 році та відкрита у 2015 році.

На відміну від REST, де сервер визначає структуру відповіді, у GraphQL **клієнт сам описує, які дані йому потрібні**.

**Ключові переваги:**
- Отримуєш рівно ті поля, які запросив (no over/underfetching)
- Один ендпоінт (`/graphql`) замість багатьох
- Строга типізація через схему
- Самодокументованість через introspection

```graphql
# Клієнт запитує лише ім'я та email — нічого зайвого
query {
  user(id: "1") {
    name
    email
  }
}
```

</details>

---

### 2. Чим GraphQL відрізняється від REST?

<details>
<summary>🔮 Відповідь</summary>

| Характеристика | REST | GraphQL |
|---|---|---|
| Ендпоінти | Багато (`/users`, `/posts`) | Один (`/graphql`) |
| Структура відповіді | Визначає сервер | Визначає клієнт |
| Overfetching | Є | Відсутній |
| Underfetching | Є (N+1 запитів) | Вирішується одним запитом |
| Версіонування | `/v1/`, `/v2/` | Еволюція схеми |
| Типізація | Немає (або OpenAPI окремо) | Вбудована, строга |
| Реальний час | Потрібні окремі рішення | Subscriptions вбудовані |

```graphql
# REST: GET /users/1, потім GET /users/1/posts — два запити
# GraphQL: один запит
query {
  user(id: "1") {
    name
    posts {
      title
    }
  }
}
```

</details>

---

### 3. Що таке схема (Schema) у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Схема** — це контракт між клієнтом і сервером. Вона описує всі типи даних, доступні операції (queries, mutations, subscriptions) та зв'язки між ними.

Схема записується мовою **SDL (Schema Definition Language)**.

```graphql
# Схема визначає типи та операції
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  author: User!
}

type Query {
  user(id: ID!): User
  users: [User!]!
}

type Mutation {
  createUser(name: String!, email: String!): User!
}
```

Схема є **source of truth** — і клієнт, і сервер орієнтуються на неї.

</details>

---

### 4. Що таке типи (Types) у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

Типи — це будівельні блоки GraphQL схеми. Вони описують форму даних.

**Вбудовані scalar типи:**
- `String` — рядок UTF-8
- `Int` — 32-бітне ціле число
- `Float` — число з плаваючою точкою
- `Boolean` — `true` або `false`
- `ID` — унікальний ідентифікатор (серіалізується як String)

**Типи, що визначаються розробником:**
```graphql
# Object type
type Product {
  id: ID!
  name: String!
  price: Float!
  inStock: Boolean!
}

# Enum type
enum Status {
  ACTIVE
  INACTIVE
  PENDING
}

# Input type (для mutations)
input CreateProductInput {
  name: String!
  price: Float!
}
```

`!` після типу означає **non-nullable** (обов'язкове поле).

</details>

---

### 5. Що таке Query у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Query** — це операція для **читання даних** (аналог GET у REST). Запити є ідемпотентними і не змінюють стан сервера.

```graphql
# Повна форма з назвою операції
query GetUser {
  user(id: "42") {
    id
    name
    email
  }
}

# Скорочена форма (можна опустити слово query)
{
  users {
    name
  }
}

# Запит з аргументом
query SearchUsers($search: String!) {
  users(search: $search, limit: 10) {
    id
    name
  }
}
```

Назва операції (`GetUser`) є необов'язковою, але **рекомендованою** для дебагінгу та логування.

</details>

---

### 6. Що таке Mutation у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Mutation** — це операція для **зміни даних**: створення, оновлення, видалення (аналог POST/PUT/DELETE у REST).

На відміну від Query, мутації **виконуються послідовно** (одна за одною), а не паралельно.

```graphql
# Створення
mutation CreatePost($input: CreatePostInput!) {
  createPost(input: $input) {
    id
    title
    createdAt
  }
}

# Оновлення
mutation UpdateUser($id: ID!, $name: String!) {
  updateUser(id: $id, name: $name) {
    id
    name
  }
}

# Видалення
mutation DeletePost($id: ID!) {
  deletePost(id: $id) {
    success
    message
  }
}
```

**Змінні (variables):**
```json
{
  "input": {
    "title": "Мій перший пост",
    "content": "Текст поста"
  }
}
```

</details>

---

### 7. Що таке Subscription у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Subscription** — це операція для отримання **даних у реальному часі**. Клієнт підписується на певні події і сервер надсилає оновлення при їх настанні.

Підписки зазвичай реалізуються через **WebSocket**.

```graphql
# Підписка на нові повідомлення в чаті
subscription OnNewMessage($chatId: ID!) {
  messageAdded(chatId: $chatId) {
    id
    text
    author {
      name
    }
    createdAt
  }
}
```

**Приклад у Apollo Client:**
```javascript
const { data } = useSubscription(ON_NEW_MESSAGE, {
  variables: { chatId: "123" },
});
```

Підписки відмінно підходять для: чатів, live-оновлень, нотифікацій, дашбордів реального часу.

</details>

---

### 8. Що таке Resolver у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Resolver** — це функція на сервері, яка відповідає за отримання даних для конкретного поля схеми.

Кожне поле у GraphQL схемі має свій resolver. Якщо resolver не визначений явно — GraphQL використовує **default resolver** (повертає поле з батьківського об'єкта з тією ж назвою).

```javascript
const resolvers = {
  Query: {
    // Resolver для Query.user
    user: async (parent, args, context, info) => {
      return await context.db.users.findById(args.id);
    },
    users: async (parent, args, context) => {
      return await context.db.users.findAll();
    },
  },
  User: {
    // Resolver для поля User.posts
    posts: async (parent, args, context) => {
      return await context.db.posts.findByUserId(parent.id);
    },
  },
  Mutation: {
    createUser: async (parent, { name, email }, context) => {
      return await context.db.users.create({ name, email });
    },
  },
};
```

**Аргументи resolver'а:**
- `parent` — результат батьківського resolver'а
- `args` — аргументи з запиту
- `context` — спільний об'єкт (db, auth, etc.)
- `info` — інформація про виконання запиту

</details>

---

### 9. Що таке аргументи (Arguments) у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Аргументи** — це параметри, які клієнт передає у поле для фільтрації, сортування або налаштування відповіді.

```graphql
# Схема з аргументами
type Query {
  user(id: ID!): User
  users(limit: Int = 10, offset: Int = 0, search: String): [User!]!
  post(id: ID!, includeDeleted: Boolean = false): Post
}
```

```graphql
# Використання аргументів у запиті
query {
  users(limit: 5, search: "Іван") {
    name
    email
  }
}
```

Аргументи можуть мати **значення за замовчуванням** (`limit: Int = 10`).

</details>

---

### 10. Що таке змінні (Variables) у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Змінні** дозволяють параметризувати запити, щоб не вставляти значення безпосередньо в текст запиту. Це робить запити **безпечними** (захист від ін'єкцій) та **повторно використовуваними**.

```graphql
# Запит зі змінними (оголошення через $)
query GetUser($userId: ID!, $includeEmail: Boolean = true) {
  user(id: $userId) {
    name
    email @include(if: $includeEmail)
  }
}
```

```json
// Змінні передаються окремо у JSON
{
  "userId": "42",
  "includeEmail": false
}
```

**Правила:**
- Оголошуються після назви операції: `($name: Type)`
- Починаються з `$`
- Тип змінної має збігатись з типом аргументу

</details>

---

### 11. Що таке фрагменти (Fragments) у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Фрагмент** — це повторно використовуваний набір полів для певного типу. Допомагає уникнути дублювання в запитах.

```graphql
# Визначення фрагмента
fragment UserFields on User {
  id
  name
  email
  avatar
}

# Використання у запитах
query GetUsers {
  users {
    ...UserFields
  }
}

query GetPost {
  post(id: "1") {
    title
    author {
      ...UserFields  # той самий фрагмент
    }
  }
}
```

**Inline fragments** — анонімні фрагменти для union/interface типів:
```graphql
query {
  search(query: "test") {
    ... on User {
      name
    }
    ... on Post {
      title
    }
  }
}
```

</details>

---

### 12. Що таке introspection у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Introspection** — це вбудована можливість GraphQL, яка дозволяє клієнту **запитувати схему** самого API: які типи існують, які поля доступні, які аргументи підтримуються.

```graphql
# Запит списку всіх типів у схемі
query {
  __schema {
    types {
      name
      kind
    }
  }
}

# Запит полів конкретного типу
query {
  __type(name: "User") {
    fields {
      name
      type {
        name
        kind
      }
    }
  }
}
```

На introspection базуються: GraphiQL, Apollo Studio, GraphQL Code Generator.

> **Важливо:** у продакшені introspection часто **вимикають** з міркувань безпеки, щоб не розкривати структуру API.

</details>

---

### 13. Що таке scalar типи у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Scalar** — це "листовий" тип, який не має підполів. Це примітивні значення.

**Вбудовані scalars:**
- `String` — рядок
- `Int` — ціле число (32-bit)
- `Float` — дробове число
- `Boolean` — true/false
- `ID` — унікальний ідентифікатор

**Кастомні scalars:**
```graphql
# Оголошення
scalar Date
scalar JSON
scalar URL
scalar Email

# Використання
type User {
  createdAt: Date!
  metadata: JSON
  website: URL
  email: Email!
}
```

```javascript
// Реалізація на сервері
const DateScalar = new GraphQLScalarType({
  name: 'Date',
  serialize: (value) => value.toISOString(),
  parseValue: (value) => new Date(value),
  parseLiteral: (ast) => new Date(ast.value),
});
```

</details>

---

### 14. Що таке enum у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Enum** — це перелічуваний тип з фіксованим набором допустимих значень.

```graphql
enum Role {
  ADMIN
  EDITOR
  VIEWER
}

enum OrderStatus {
  PENDING
  PROCESSING
  SHIPPED
  DELIVERED
  CANCELLED
}

type User {
  id: ID!
  name: String!
  role: Role!
}

type Order {
  id: ID!
  status: OrderStatus!
}
```

```graphql
# Запит з enum у фільтрі
query {
  orders(status: PENDING) {
    id
    createdAt
  }
}
```

Enum значення у GraphQL пишуться **ВЕЛИКИМИ_ЛІТЕРАМИ** (конвенція).

</details>

---

### 15. Що таке input type у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Input type** — це спеціальний тип для передачі складних об'єктів як аргументів у Mutation або Query. Звичайні Object types не можна використовувати як аргументи — для цього є `input`.

```graphql
# Визначення input типу
input CreateUserInput {
  name: String!
  email: String!
  role: Role = VIEWER
  address: AddressInput
}

input AddressInput {
  street: String!
  city: String!
  country: String = "Ukraine"
}

# Використання в mutation
type Mutation {
  createUser(input: CreateUserInput!): User!
  updateUser(id: ID!, input: UpdateUserInput!): User!
}
```

```graphql
# Запит
mutation {
  createUser(input: {
    name: "Іван Петренко"
    email: "ivan@example.com"
    address: {
      street: "вул. Хрещатик 1"
      city: "Київ"
    }
  }) {
    id
    name
  }
}
```

</details>

---

### 16. Чим відрізняється `!` (non-null) від nullable поля?

<details>
<summary>🔮 Відповідь</summary>

**`!`** (знак оклику) означає, що поле **не може бути null** — сервер гарантує повернення значення.

```graphql
type User {
  id: ID!          # обов'язково, ніколи не null
  name: String!    # обов'язково
  bio: String      # може бути null (nullable)
  posts: [Post!]!  # список обов'язковий, елементи обов'язкові
  tags: [String!]  # список може бути null, але елементи — ні
  notes: [String]  # і список, і елементи можуть бути null
}
```

**Комбінації:**
| Тип | Список | Елементи |
|-----|--------|----------|
| `[Post]` | може бути null | можуть бути null |
| `[Post!]` | може бути null | не можуть бути null |
| `[Post]!` | не може бути null | можуть бути null |
| `[Post!]!` | не може бути null | не можуть бути null |

**Рекомендація:** використовуйте `!` скрізь, де дані завжди присутні. Це покращує досвід розробника і зменшує кількість null-перевірок.

</details>

---

### 17. Що таке alias у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Alias** дозволяє перейменувати поле у відповіді або запросити **одне й те саме поле кілька разів** з різними аргументами.

```graphql
query {
  # Без alias — конфлікт імен!
  # user(id: "1") { name }
  # user(id: "2") { name }  ← помилка

  # З alias
  firstUser: user(id: "1") {
    name
    email
  }
  secondUser: user(id: "2") {
    name
    email
  }
}
```

**Відповідь:**
```json
{
  "data": {
    "firstUser": { "name": "Іван", "email": "ivan@..." },
    "secondUser": { "name": "Марія", "email": "maria@..." }
  }
}
```

Також корисно для перейменування полів на клієнті:
```graphql
query {
  usr: user(id: "1") {
    fullName: name
  }
}
```

</details>

---

### 18. Що таке директиви (Directives) у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Директива** — це анотація, що змінює поведінку запиту або схеми. Починається з `@`.

**Вбудовані директиви для запитів:**

```graphql
query GetUser($showEmail: Boolean!, $skipBio: Boolean!) {
  user(id: "1") {
    name
    # Включити поле лише якщо умова true
    email @include(if: $showEmail)
    # Пропустити поле якщо умова true
    bio @skip(if: $skipBio)
  }
}
```

**Директиви схеми:**
```graphql
type User {
  id: ID!
  name: String!
  oldField: String @deprecated(reason: "Використовуйте `newField`")
  newField: String
}
```

**Кастомні директиви:**
```graphql
directive @auth(role: Role = ADMIN) on FIELD_DEFINITION

type Query {
  adminData: AdminData @auth(role: ADMIN)
  userData: UserData @auth(role: VIEWER)
}
```

</details>

---

### 19. Що таке `__typename`?

<details>
<summary>🔮 Відповідь</summary>

**`__typename`** — це мета-поле, доступне у кожному об'єкті GraphQL. Повертає **ім'я типу** поточного об'єкта як рядок.

```graphql
query {
  user(id: "1") {
    __typename   # поверне "User"
    name
  }
}
```

**Особливо корисний для union типів:**
```graphql
query Search($query: String!) {
  search(query: $query) {
    __typename   # дізнаємось який тип повернувся
    ... on User {
      name
      email
    }
    ... on Post {
      title
      content
    }
    ... on Product {
      name
      price
    }
  }
}
```

**Відповідь:**
```json
{
  "data": {
    "search": [
      { "__typename": "User", "name": "Іван" },
      { "__typename": "Post", "title": "Мій пост" }
    ]
  }
}
```

Apollo Client автоматично запитує `__typename` для нормалізації кешу.

</details>

---

### 20. Що таке GraphiQL та GraphQL Playground?

<details>
<summary>🔮 Відповідь</summary>

**GraphiQL** та **GraphQL Playground** — це браузерні IDE для роботи з GraphQL API.

**Можливості:**
- Написання та виконання queries/mutations/subscriptions
- Автодоповнення на основі схеми
- Перегляд документації (через introspection)
- Перегляд history запитів
- Вкладки для кількох запитів

**GraphiQL** — оригінальний інструмент від Facebook (React-компонент).

**Apollo Studio Explorer** — сучасна альтернатива з розширеними функціями.

```javascript
// Підключення GraphiQL до Express сервера
import { graphiqlExpress } from 'graphql-server-express';

app.use('/graphiql', graphiqlExpress({
  endpointURL: '/graphql',
}));
```

У продакшені ці інструменти **часто вимикають** разом з introspection.

</details>

---

### 21. Що таке overfetching та underfetching?

<details>
<summary>🔮 Відповідь</summary>

Це дві класичні проблеми REST API, які GraphQL вирішує.

**Overfetching** — отримання **зайвих даних**, які клієнт не потребує:
```
GET /users/1
→ { id, name, email, avatar, bio, settings, createdAt, ... }
# Клієнту потрібен лише name, але прийшло 10+ полів
```

**Underfetching** — потрібно зробити **кілька запитів** для отримання пов'язаних даних:
```
GET /users/1           → { id, name }
GET /users/1/posts     → [{ id, title }, ...]
GET /users/1/followers → [{ id, name }, ...]
# 3 окремих HTTP запити
```

**GraphQL вирішує обидві проблеми:**
```graphql
query {
  user(id: "1") {
    name          # тільки потрібне поле
    posts { title }
    followers { name }
  }
}
# Один запит — рівно ті дані, що потрібні
```

</details>

---

### 22. Що таке `interface` у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Interface** — це абстрактний тип, який визначає набір полів, які **мають реалізувати** всі типи, що його імплементують.

```graphql
interface Node {
  id: ID!
}

interface Timestamped {
  createdAt: String!
  updatedAt: String!
}

type User implements Node & Timestamped {
  id: ID!
  createdAt: String!
  updatedAt: String!
  name: String!
  email: String!
}

type Post implements Node & Timestamped {
  id: ID!
  createdAt: String!
  updatedAt: String!
  title: String!
  content: String!
}
```

```graphql
# Запит через interface
query {
  node(id: "1") {
    id              # поле з interface
    ... on User {
      name
    }
    ... on Post {
      title
    }
  }
}
```

</details>

---

### 23. Що таке `union` у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Union** — це тип, який може бути **одним із кількох типів**, але на відміну від `interface`, не вимагає спільних полів.

```graphql
union SearchResult = User | Post | Product | Category

type Query {
  search(query: String!): [SearchResult!]!
}
```

```graphql
# При запиті union потрібні inline fragments для кожного типу
query {
  search(query: "GraphQL") {
    __typename
    ... on User {
      name
      avatar
    }
    ... on Post {
      title
      excerpt
    }
    ... on Product {
      name
      price
    }
  }
}
```

**Різниця між interface та union:**
- `interface` — спільні поля + поліморфізм
- `union` — просто "або один тип, або інший", без спільних полів

</details>

---

### 24. Як GraphQL передає дані по HTTP?

<details>
<summary>🔮 Відповідь</summary>

GraphQL зазвичай працює через **HTTP POST** запит на єдиний ендпоінт `/graphql`.

**Тіло запиту (JSON):**
```json
{
  "query": "query GetUser($id: ID!) { user(id: $id) { name } }",
  "variables": { "id": "42" },
  "operationName": "GetUser"
}
```

**Відповідь (завжди HTTP 200):**
```json
{
  "data": {
    "user": { "name": "Іван" }
  },
  "errors": null
}
```

**Формат відповіді при помилці:**
```json
{
  "data": null,
  "errors": [
    {
      "message": "User not found",
      "locations": [{ "line": 2, "column": 3 }],
      "path": ["user"],
      "extensions": { "code": "NOT_FOUND" }
    }
  ]
}
```

> GraphQL **завжди повертає HTTP 200**, навіть при помилках. Статус помилки кодується у полі `errors`.

</details>

---

### 25. Як GraphQL обробляє помилки?

<details>
<summary>🔮 Відповідь</summary>

У GraphQL є два рівні помилок:

**1. Помилки виконання** — повертаються у полі `errors` разом з частковими даними:
```json
{
  "data": {
    "user": {
      "name": "Іван",
      "posts": null
    }
  },
  "errors": [{
    "message": "Не вдалось завантажити пости",
    "path": ["user", "posts"],
    "extensions": {
      "code": "INTERNAL_SERVER_ERROR"
    }
  }]
}
```

**2. Кастомні помилки** на сервері:
```javascript
import { GraphQLError } from 'graphql';

const resolvers = {
  Query: {
    user: async (_, { id }) => {
      const user = await db.users.findById(id);
      if (!user) {
        throw new GraphQLError('Користувача не знайдено', {
          extensions: {
            code: 'NOT_FOUND',
            userId: id,
          },
        });
      }
      return user;
    },
  },
};
```

Часткові дані (`data` + `errors` одночасно) — унікальна риса GraphQL.

</details>

---

### 26. Що таке root types у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Root types** — це три спеціальні типи верхнього рівня у GraphQL схемі:

```graphql
schema {
  query: Query          # для читання даних
  mutation: Mutation    # для зміни даних
  subscription: Subscription  # для real-time
}

type Query {
  users: [User!]!
  user(id: ID!): User
}

type Mutation {
  createUser(input: CreateUserInput!): User!
  deleteUser(id: ID!): Boolean!
}

type Subscription {
  userCreated: User!
  userUpdated(id: ID!): User!
}
```

Якщо назви `Query`, `Mutation`, `Subscription` — вони можна не вказувати `schema {}` блок (GraphQL розпізнає їх автоматично за назвою).

</details>

---

### 27. Що таке `@deprecated` директива?

<details>
<summary>🔮 Відповідь</summary>

**`@deprecated`** — вбудована директива для позначення полів або enum-значень як застарілих.

```graphql
type User {
  id: ID!
  name: String!

  # Застаріле поле
  username: String @deprecated(reason: "Використовуйте поле `name`")

  # Нове поле
  fullName: String
}

enum Status {
  ACTIVE
  INACTIVE
  DISABLED @deprecated(reason: "Використовуйте INACTIVE")
}
```

При використанні GraphiQL або Apollo Studio IDE покаже **попередження** для deprecated полів. Поле продовжує працювати — це лише сигнал розробникам.

</details>

---

### 28. Що таке операційна назва (Operation Name)?

<details>
<summary>🔮 Відповідь</summary>

**Operation Name** — це унікальна назва для query/mutation/subscription.

```graphql
# Без назви — анонімна операція
query {
  users { name }
}

# З назвою — іменована операція
query GetAllUsers {
  users { name }
}

mutation CreateNewUser($input: CreateUserInput!) {
  createUser(input: $input) {
    id
    name
  }
}
```

**Навіщо потрібна:**
- Дебагінг та логування на сервері
- APM (Application Performance Monitoring)
- Persisted Queries (запити кешуються за назвою)
- Краща читабельність коду

Якщо у запиті **кілька операцій**, то при виконанні треба вказати яку саме:
```json
{ "operationName": "GetAllUsers" }
```

</details>

---

### 29. Що таке `null` та `undefined` у контексті GraphQL?

<details>
<summary>🔮 Відповідь</summary>

У GraphQL є чітка семантика для відсутніх значень:

**`null`** у відповіді означає: поле існує, але значення відсутнє (дозволено для nullable полів).

**Якщо non-null поле повернуло null** — GraphQL "пробульбашкує" помилку вгору:
```graphql
type User {
  id: ID!     # non-null
  name: String!  # non-null
}
```

```json
// Якщо resolver для name повернув null — помилка:
{
  "data": { "user": null },  // вся User стала null!
  "errors": [{ "message": "Cannot return null for non-nullable field User.name" }]
}
```

**Рекомендація:** не зловживайте `!` там, де дані дійсно можуть бути відсутніми, щоб уникнути каскадних null-ів.

</details>

---

### 30. Що таке GraphQL SDL (Schema Definition Language)?

<details>
<summary>🔮 Відповідь</summary>

**SDL** — це мова для опису GraphQL схеми у людиночитаному текстовому форматі.

```graphql
# Скалярний тип
scalar DateTime

# Enum
enum Priority {
  LOW
  MEDIUM
  HIGH
}

# Interface
interface Node {
  id: ID!
}

# Object type
type Task implements Node {
  id: ID!
  title: String!
  priority: Priority!
  dueDate: DateTime
  assignee: User
  tags: [String!]!
}

# Input type
input CreateTaskInput {
  title: String!
  priority: Priority = MEDIUM
  assigneeId: ID
}

# Root type
type Mutation {
  createTask(input: CreateTaskInput!): Task!
  deleteTask(id: ID!): Boolean!
}
```

SDL є **стандартизованим** і розуміється всіма GraphQL інструментами. Файли зазвичай мають розширення `.graphql` або `.gql`.

</details>

---

### 31. Що таке Apollo Client?

<details>
<summary>🔮 Відповідь</summary>

**Apollo Client** — це популярна клієнтська бібліотека для роботи з GraphQL у JavaScript/TypeScript додатках (React, Vue, Angular, Node.js).

**Можливості:**
- Виконання queries та mutations
- Кешування даних (нормалізований in-memory кеш)
- Real-time subscriptions
- Optimistic UI
- Автоматичне оновлення UI при зміні кешу

```javascript
// Налаштування
import { ApolloClient, InMemoryCache, gql } from '@apollo/client';

const client = new ApolloClient({
  uri: 'https://api.example.com/graphql',
  cache: new InMemoryCache(),
});

// React hook
import { useQuery } from '@apollo/client';

function UserProfile({ userId }) {
  const { loading, error, data } = useQuery(GET_USER, {
    variables: { id: userId },
  });

  if (loading) return <Spinner />;
  if (error) return <Error />;
  return <div>{data.user.name}</div>;
}
```

</details>

---

### 32. Що таке `gql` тег у Apollo?

<details>
<summary>🔮 Відповідь</summary>

**`gql`** — це tagged template literal, що парсить GraphQL рядок у AST (Abstract Syntax Tree) під час компіляції.

```javascript
import { gql } from '@apollo/client';

// Без gql - просто рядок (не парситься)
const query = `query { users { name } }`;

// З gql - парситься у DocumentNode (AST)
const GET_USERS = gql`
  query GetUsers {
    users {
      id
      name
      email
    }
  }
`;

const CREATE_USER = gql`
  mutation CreateUser($input: CreateUserInput!) {
    createUser(input: $input) {
      id
      name
    }
  }
`;
```

**Переваги `gql`:**
- Синтаксичне підсвічування у IDE (з плагіном)
- Валідація запиту проти схеми
- Оптимізація (парсинг відбувається один раз)

</details>

---

### 33. Як GraphQL порівнюється з gRPC?

<details>
<summary>🔮 Відповідь</summary>

| Характеристика | GraphQL | gRPC |
|---|---|---|
| Протокол | HTTP/1.1, HTTP/2 | HTTP/2 |
| Формат | JSON | Protocol Buffers (бінарний) |
| Типізація | SDL | Protobuf IDL |
| Клієнт | Браузер + сервер | Переважно сервер-сервер |
| Продуктивність | Трохи повільніше | Швидше (бінарний формат) |
| Гнучкість запитів | Висока (клієнт обирає поля) | Фіксовані методи |
| Екосистема | Багата, особливо для web | Більше для мікросервісів |

**Коли GraphQL:** публічний API, SPA, мобільні застосунки.
**Коли gRPC:** внутрішня комунікація мікросервісів, висока продуктивність.

</details>

---

### 34. Що таке `__schema` та `__type` у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

Це **мета-поля introspection** для отримання інформації про схему.

```graphql
# __schema — інформація про всю схему
query {
  __schema {
    queryType { name }
    mutationType { name }
    subscriptionType { name }
    types {
      name
      kind
      description
    }
    directives {
      name
      description
    }
  }
}

# __type — інформація про конкретний тип
query {
  __type(name: "User") {
    name
    kind
    description
    fields {
      name
      description
      type {
        name
        kind
        ofType { name }
      }
    }
  }
}
```

</details>

---

### 35. Що таке `ID` scalar тип?

<details>
<summary>🔮 Відповідь</summary>

**`ID`** — вбудований scalar тип для унікальних ідентифікаторів. Серіалізується як `String`, але може приймати і `String`, і `Int` значення.

```graphql
type User {
  id: ID!    # може бути "1", "abc123", "550e8400-e29b-41d4..."
  name: String!
}

type Query {
  user(id: ID!): User  # приймає і "1", і 1
}
```

```graphql
# Обидва варіанти валідні
query { user(id: "42") { name } }
query { user(id: 42) { name } }   # Int автоматично конвертується
```

**Практика:** використовуйте `ID` для всіх первинних ключів, UUID, slug та інших ідентифікаторів. Не використовуйте `Int` або `String` для id — це ускладнить можливу зміну формату id в майбутньому.

</details>

---

## Middle (36–70)

---

### 36. Що таке проблема N+1 у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**N+1** — це класична проблема продуктивності, коли для завантаження списку з N об'єктів з їх зв'язками відбувається **N+1 SQL запитів** замість 1.

```graphql
# Запит
query {
  users {        # 1 запит: SELECT * FROM users
    name
    posts {      # N запитів: SELECT * FROM posts WHERE userId = ?
      title      # по одному для кожного user
    }
  }
}
```

**Без оптимізації:**
```
SQL: SELECT * FROM users           → 10 users
SQL: SELECT * FROM posts WHERE userId = 1
SQL: SELECT * FROM posts WHERE userId = 2
...
SQL: SELECT * FROM posts WHERE userId = 10
# Разом: 11 запитів (1 + 10)
```

**Рішення:** DataLoader (batching + caching).

</details>

---

### 37. Що таке DataLoader і як він вирішує N+1?

<details>
<summary>🔮 Відповідь</summary>

**DataLoader** — бібліотека від Facebook, що реалізує **batching** (групування) і **caching** запитів у межах одного GraphQL запиту.

```javascript
import DataLoader from 'dataloader';

// Функція batch — отримує масив ключів і повертає масив результатів
const userPostsLoader = new DataLoader(async (userIds) => {
  // Один SQL запит для всіх userIds
  const posts = await db.query(
    'SELECT * FROM posts WHERE user_id = ANY($1)',
    [userIds]
  );

  // Групуємо по userId і повертаємо в тому ж порядку, що userIds
  return userIds.map(userId =>
    posts.filter(post => post.userId === userId)
  );
});

// Resolver
const resolvers = {
  User: {
    posts: (user, args, { loaders }) => {
      return loaders.userPosts.load(user.id);  // .load() а не запит
    },
  },
};
```

**Результат:** замість N запитів — **1 батч-запит**:
```sql
SELECT * FROM posts WHERE user_id IN (1, 2, 3, ..., 10)
```

DataLoader автоматично збирає усі `.load()` виклики в межах одного tick event loop і виконує їх разом.

</details>

---

### 38. Що таке контекст (context) у GraphQL resolvers?

<details>
<summary>🔮 Відповідь</summary>

**Context** — це об'єкт, що **розділяється між усіма resolvers** одного запиту. Використовується для передачі спільних ресурсів: підключення до БД, DataLoader'ів, інформації про авторизованого користувача.

```javascript
// Apollo Server — визначення context
const server = new ApolloServer({
  typeDefs,
  resolvers,
  context: async ({ req }) => {
    // Виконується для кожного запиту
    const token = req.headers.authorization;
    const user = token ? await verifyToken(token) : null;

    return {
      user,           // авторизований користувач
      db,             // підключення до бази даних
      loaders: {      // DataLoaders (новий екземпляр для кожного запиту!)
        users: new DataLoader(batchLoadUsers),
        posts: new DataLoader(batchLoadPosts),
      },
    };
  },
});

// Використання у resolver
const resolvers = {
  Query: {
    me: (_, __, context) => context.user,
    user: (_, { id }, { db }) => db.users.findById(id),
  },
};
```

> **Важливо:** DataLoader'и мають створюватись **новими** для кожного запиту, щоб кеш не зберігався між запитами.

</details>

---

### 39. Що таке `info` об'єкт у resolver?

<details>
<summary>🔮 Відповідь</summary>

**`info`** — четвертий аргумент resolver'а, що містить інформацію про виконання поточного GraphQL запиту.

```javascript
const resolvers = {
  Query: {
    user: (parent, args, context, info) => {
      console.log(info.fieldName);       // "user"
      console.log(info.returnType);      // User
      console.log(info.parentType);      // Query
      console.log(info.path);            // { key: 'user', prev: undefined }
      console.log(info.schema);          // вся GraphQL схема
      console.log(info.fieldNodes);      // AST вузли поточного поля
      console.log(info.fragments);       // використані фрагменти
    },
  },
};
```

**Практичне використання — визначення запитуваних полів:**
```javascript
import { graphqlFields } from 'graphql-fields';

const resolvers = {
  Query: {
    user: (_, { id }, context, info) => {
      const requestedFields = graphqlFields(info);
      // { name: {}, email: {}, posts: { title: {} } }

      // Оптимізація: SELECT лише потрібних полів з БД
      const fields = Object.keys(requestedFields).join(', ');
      return db.query(`SELECT ${fields} FROM users WHERE id = $1`, [id]);
    },
  },
};
```

</details>

---

### 40. Як реалізувати пагінацію у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

Існує два основних підходи:

**1. Offset-based (проста, але з проблемами):**
```graphql
type Query {
  users(limit: Int = 10, offset: Int = 0): [User!]!
}
```
```graphql
query { users(limit: 10, offset: 20) { name } }
```
Проблема: при додаванні нових записів — зсув результатів.

**2. Cursor-based (рекомендована):**
```graphql
type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

type UserEdge {
  node: User!
  cursor: String!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}

type Query {
  users(first: Int, after: String, last: Int, before: String): UserConnection!
}
```
```graphql
query {
  users(first: 10, after: "cursor123") {
    edges {
      cursor
      node { name email }
    }
    pageInfo { hasNextPage endCursor }
  }
}
```

Cursor-based стабільна — навіть якщо додаються нові записи.

</details>

---

### 41. Що таке Relay Specification?

<details>
<summary>🔮 Відповідь</summary>

**Relay** — це GraphQL клієнт від Facebook, який вимагає від серверу дотримання певних конвенцій. Ці конвенції стали де-факто стандартом.

**Три вимоги Relay:**

**1. Global Object Identification** — кожен об'єкт доступний через `node(id: ID!)`:
```graphql
interface Node {
  id: ID!
}

type Query {
  node(id: ID!): Node
}
```

**2. Cursor Connections** — пагінація через connection pattern:
```graphql
type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
}
```

**3. Mutations з input/payload:**
```graphql
input CreateUserInput {
  clientMutationId: String
  name: String!
}

type CreateUserPayload {
  clientMutationId: String
  user: User!
}

type Mutation {
  createUser(input: CreateUserInput!): CreateUserPayload!
}
```

</details>

---

### 42. Як реалізувати автентифікацію у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

Автентифікація у GraphQL реалізується через **HTTP заголовки** та **context**:

```javascript
// Сервер: парсимо токен у context
const server = new ApolloServer({
  typeDefs,
  resolvers,
  context: async ({ req }) => {
    const authHeader = req.headers.authorization || '';
    const token = authHeader.replace('Bearer ', '');

    let currentUser = null;
    if (token) {
      try {
        currentUser = jwt.verify(token, process.env.JWT_SECRET);
      } catch (e) {
        // Невалідний токен — user = null
      }
    }

    return { currentUser, db };
  },
});

// Resolver перевіряє автентифікацію
const resolvers = {
  Query: {
    me: (_, __, { currentUser }) => {
      if (!currentUser) {
        throw new GraphQLError('Not authenticated', {
          extensions: { code: 'UNAUTHENTICATED' },
        });
      }
      return currentUser;
    },
  },

  Mutation: {
    login: async (_, { email, password }, { db }) => {
      const user = await db.users.findByEmail(email);
      if (!user || !bcrypt.compareSync(password, user.password)) {
        throw new GraphQLError('Невірні дані');
      }
      return { token: jwt.sign({ userId: user.id }, process.env.JWT_SECRET) };
    },
  },
};
```

</details>

---

### 43. Як реалізувати авторизацію у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

Авторизація — перевірка **прав доступу** (що може робити авторизований користувач).

**Підхід 1: Перевірка у resolver'і:**
```javascript
const resolvers = {
  Mutation: {
    deleteUser: (_, { id }, { currentUser }) => {
      if (!currentUser) throw new GraphQLError('Not authenticated');
      if (currentUser.role !== 'ADMIN') {
        throw new GraphQLError('Not authorized', {
          extensions: { code: 'FORBIDDEN' },
        });
      }
      return db.users.delete(id);
    },
  },
};
```

**Підхід 2: Через кастомну директиву `@auth`:**
```graphql
directive @auth(role: Role = USER) on FIELD_DEFINITION

type Mutation {
  deleteUser(id: ID!): Boolean! @auth(role: ADMIN)
  updateProfile(input: UpdateInput!): User! @auth(role: USER)
}
```

**Підхід 3: Shield middleware (graphql-shield):**
```javascript
import { shield, rule, and } from 'graphql-shield';

const isAuthenticated = rule()((parent, args, { currentUser }) => {
  return currentUser !== null;
});

const isAdmin = rule()((parent, args, { currentUser }) => {
  return currentUser?.role === 'ADMIN';
});

const permissions = shield({
  Query: { me: isAuthenticated },
  Mutation: { deleteUser: and(isAuthenticated, isAdmin) },
});
```

</details>

---

### 44. Що таке Schema-first vs Code-first підходи?

<details>
<summary>🔮 Відповідь</summary>

**Schema-first:** Спочатку пишеш SDL (`schema.graphql`), потім реалізуєш resolvers.

```graphql
# schema.graphql
type User {
  id: ID!
  name: String!
}

type Query {
  user(id: ID!): User
}
```
```javascript
// resolvers.js
const resolvers = { Query: { user: (_, { id }) => db.users.findById(id) } };
```

**Плюси:** Схема — єдине джерело правди. Легко читати. Добре для командної роботи.

---

**Code-first:** Схема генерується з коду (TypeScript класи/декоратори).

```typescript
// TypeGraphQL
@ObjectType()
class User {
  @Field(() => ID)
  id: string;

  @Field()
  name: string;
}

@Resolver(User)
class UserResolver {
  @Query(() => User, { nullable: true })
  user(@Arg('id') id: string) {
    return db.users.findById(id);
  }
}
```

**Плюси:** Типізація між схемою та кодом. Менше дублювання. Добре для TypeScript проектів.

**Популярні бібліотеки:** `TypeGraphQL`, `Pothos`, `Nexus` (code-first); `graphql-tools` (schema-first).

</details>

---

### 45. Що таке GraphQL Code Generator?

<details>
<summary>🔮 Відповідь</summary>

**GraphQL Code Generator** (`@graphql-codegen`) — інструмент, що генерує TypeScript типи, React hooks, та інший код з GraphQL схеми та операцій.

```yaml
# codegen.yml
schema: "http://localhost:4000/graphql"
documents: "src/**/*.graphql"
generates:
  src/generated/graphql.ts:
    plugins:
      - typescript
      - typescript-operations
      - typescript-react-apollo
```

**Результат генерації:**
```typescript
// Автоматично згенерований код
export type User = {
  id: string;
  name: string;
  email: string;
};

export const GetUserDocument = gql`
  query GetUser($id: ID!) {
    user(id: $id) { id name email }
  }
`;

export function useGetUserQuery(
  options: QueryHookOptions<GetUserQuery, GetUserQueryVariables>
) {
  return useQuery<GetUserQuery, GetUserQueryVariables>(GetUserDocument, options);
}
```

```typescript
// Використання — повна типізація!
const { data } = useGetUserQuery({ variables: { id: "1" } });
data?.user?.name; // TypeScript знає тип
```

</details>

---

### 46. Що таке Apollo Cache і як він працює?

<details>
<summary>🔮 Відповідь</summary>

**Apollo InMemoryCache** — нормалізований кеш на клієнті. Кожен об'єкт зберігається за унікальним ключем (`__typename:id`).

```javascript
const client = new ApolloClient({
  cache: new InMemoryCache({
    typePolicies: {
      User: {
        keyFields: ['id'],  // за замовчуванням
      },
      // Кастомний ключ для об'єктів без id
      UserSettings: {
        keyFields: ['userId'],
      },
    },
  }),
});
```

**Як працює нормалізація:**
```json
// Запит повертає:
{ "user": { "__typename": "User", "id": "1", "name": "Іван" } }

// У кеші зберігається як:
{ "User:1": { "__typename": "User", "id": "1", "name": "Іван" } }
```

Якщо два різних запити повертають одного і того ж user — в кеші він один. Зміна через mutation автоматично оновлює всі компоненти що використовують цей об'єкт.

**Політики читання:**
- `cache-first` — спочатку кеш (за замовчуванням)
- `network-only` — завжди мережа
- `cache-and-network` — кеш одразу + потім оновлення з мережі
- `no-cache` — без кешування

</details>

---

### 47. Що таке Optimistic UI у Apollo?

<details>
<summary>🔮 Відповідь</summary>

**Optimistic UI** — техніка, при якій UI оновлюється **негайно** з очікуваним результатом, не чекаючи відповіді сервера. Якщо запит провалиться — зміна відкочується.

```javascript
const [likePost] = useMutation(LIKE_POST, {
  // Оптимістичне оновлення
  optimisticResponse: {
    likePost: {
      __typename: 'Post',
      id: postId,
      likes: currentLikes + 1,  // очікуваний результат
      isLiked: true,
    },
  },
  // Оновлення кешу після реальної відповіді
  update: (cache, { data: { likePost } }) => {
    cache.modify({
      id: cache.identify({ __typename: 'Post', id: postId }),
      fields: {
        likes: () => likePost.likes,
        isLiked: () => likePost.isLiked,
      },
    });
  },
});
```

Користувач бачить миттєву реакцію (лайк), а реальний запит відбувається у фоні.

</details>

---

### 48. Що таке `refetchQueries` у Apollo?

<details>
<summary>🔮 Відповідь</summary>

**`refetchQueries`** — опція мутації, що вказує які запити потрібно **перезапустити** після успішного виконання мутації.

```javascript
const [createPost] = useMutation(CREATE_POST, {
  // Після створення посту — оновити список постів
  refetchQueries: [
    { query: GET_ALL_POSTS },
    { query: GET_USER_POSTS, variables: { userId: currentUser.id } },
    'GetDashboard',  // або просто назва операції
  ],
  // Чекати поки refetch завершиться перед resolve мутації
  awaitRefetchQueries: true,
});
```

**Альтернатива — пряме оновлення кешу (ефективніше):**
```javascript
const [createPost] = useMutation(CREATE_POST, {
  update: (cache, { data: { createPost } }) => {
    cache.modify({
      fields: {
        posts: (existingPosts = []) => {
          const newPostRef = cache.writeFragment({
            data: createPost,
            fragment: POST_FRAGMENT,
          });
          return [...existingPosts, newPostRef];
        },
      },
    });
  },
});
```

`refetchQueries` простіший, але робить додаткові мережеві запити. Пряме оновлення кешу — ефективніше.

</details>

---

### 49. Що таке custom scalar і як його реалізувати?

<details>
<summary>🔮 Відповідь</summary>

**Custom scalar** дозволяє визначити власний тип даних з кастомною серіалізацією/десеріалізацією.

```graphql
# Схема
scalar Date
scalar JSON
scalar EmailAddress
scalar PositiveInt
```

```javascript
import { GraphQLScalarType, Kind } from 'graphql';

const DateScalar = new GraphQLScalarType({
  name: 'Date',
  description: 'Date у форматі ISO-8601',

  // Серіалізація: JavaScript → JSON (вихід)
  serialize(value) {
    if (value instanceof Date) return value.toISOString();
    throw new Error('Date scalar: очікується Date об\'єкт');
  },

  // Парсинг змінної: JSON → JavaScript (вхід через variables)
  parseValue(value) {
    if (typeof value === 'string') return new Date(value);
    throw new Error('Date scalar: очікується рядок');
  },

  // Парсинг літералу: AST → JavaScript (вхід через inline значення)
  parseLiteral(ast) {
    if (ast.kind === Kind.STRING) return new Date(ast.value);
    throw new Error('Date scalar: очікується рядковий літерал');
  },
});

const resolvers = {
  Date: DateScalar,
};
```

Або використовуйте готову бібліотеку `graphql-scalars` (Date, JSON, Email, URL, UUID і ін.).

</details>

---

### 50. Що таке Schema Stitching?

<details>
<summary>🔮 Відповідь</summary>

**Schema Stitching** — це техніка об'єднання **кількох GraphQL схем** в одну. Дозволяє розбити великий API на менші сервіси.

```javascript
import { stitchSchemas } from '@graphql-tools/stitch';
import { schemaFromExecutor, wrapSchema } from '@graphql-tools/wrap';

// Отримуємо схеми від різних сервісів
const usersSchema = wrapSchema({
  schema: await schemaFromExecutor(usersExecutor),
  executor: usersExecutor,
});

const postsSchema = wrapSchema({
  schema: await schemaFromExecutor(postsExecutor),
  executor: postsExecutor,
});

// Об'єднуємо
const gatewaySchema = stitchSchemas({
  subschemas: [usersSchema, postsSchema],

  // Розширення — зв'язуємо типи між схемами
  typeDefs: `
    extend type Post {
      author: User!
    }
  `,
  resolvers: {
    Post: {
      author: {
        selectionSet: '{ authorId }',
        resolve: (post, _, __, { schema }) =>
          delegateToSchema({ schema: usersSchema, operation: 'query',
            fieldName: 'user', args: { id: post.authorId } }),
      },
    },
  },
});
```

Зараз частіше використовують **Apollo Federation** як більш структурований підхід.

</details>

---

### 51. Що таке persisted queries?

<details>
<summary>🔮 Відповідь</summary>

**Persisted Queries** — техніка, при якій клієнт надсилає **хеш запиту** замість повного тексту, а сервер зберігає маппінг `хеш → запит`.

**Переваги:**
- Менший розмір HTTP запиту
- Безпека: сервер виконує лише відомі запити
- Краще кешування на CDN рівні (GET замість POST)

```javascript
// Apollo Client — автоматично
import { createPersistedQueryLink } from '@apollo/client/link/persisted-queries';
import { sha256 } from 'crypto-hash';

const link = createPersistedQueryLink({ sha256 });
const client = new ApolloClient({ link, cache: new InMemoryCache() });
```

**Перший запит (хеш невідомий серверу):**
```
GET /graphql?extensions={"persistedQuery":{"version":1,"sha256Hash":"abc123..."}}
← 404: PersistedQueryNotFound
```

**Другий запит (з текстом):**
```
POST /graphql { query: "...", extensions: { persistedQuery: { sha256Hash: "abc123" } } }
← Сервер зберігає хеш і повертає результат
```

**Наступні запити:**
```
GET /graphql?extensions={"persistedQuery":{"sha256Hash":"abc123"}}
← Сервер знає хеш, повертає результат
```

</details>

---

### 52. Що таке depth limiting у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Depth limiting** — захист від занадто глибоко вкладених запитів, які можуть спричинити DoS.

```graphql
# Зловмисний запит (якщо є рекурсивні зв'язки)
query {
  user {
    friends {
      friends {
        friends {
          friends {  # глибина 4... може бути нескінченно
            name
          }
        }
      }
    }
  }
}
```

```javascript
import depthLimit from 'graphql-depth-limit';

const server = new ApolloServer({
  typeDefs,
  resolvers,
  validationRules: [
    depthLimit(5),  // максимальна глибина — 5 рівнів
  ],
});
```

Якщо запит перевищує ліміт — GraphQL повертає помилку валідації до виконання.

</details>

---

### 53. Що таке query complexity у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Query Complexity** — система обмежень, де кожному полю присвоюється **вага (cost)**, і якщо загальна вага запиту перевищує поріг — запит відхиляється.

```javascript
import { createComplexityLimitRule } from 'graphql-validation-complexity';

// Базова складність
const ComplexityLimitRule = createComplexityLimitRule(1000, {
  onCost: (cost) => console.log('Query cost:', cost),
  formatErrorMessage: (cost) =>
    `Query complexity ${cost} exceeds limit of 1000`,
});

// Або з graphql-query-complexity
import { simpleEstimator, fieldExtensionsEstimator } from 'graphql-query-complexity';

const complexityPlugin = {
  requestDidStart: () => ({
    didResolveOperation: ({ request, document }) => {
      const complexity = getComplexity({
        schema,
        operationName: request.operationName,
        query: document,
        variables: request.variables,
        estimators: [
          fieldExtensionsEstimator(),        // бере complexity з розширень схеми
          simpleEstimator({ defaultComplexity: 1 }),
        ],
      });

      if (complexity > 1000) {
        throw new Error(`Query complexity ${complexity} exceeds limit`);
      }
    },
  }),
};
```

```graphql
# Визначення складності у схемі
type Query {
  users: [User!]! @complexity(value: 5, multipliers: ["limit"])
}
```

</details>

---

### 54. Як тестувати GraphQL API?

<details>
<summary>🔮 Відповідь</summary>

**Підходи до тестування:**

**1. Unit тести resolvers:**
```javascript
describe('User resolver', () => {
  it('повертає користувача за id', async () => {
    const mockDb = { users: { findById: jest.fn().mockResolvedValue({ id: '1', name: 'Іван' }) } };
    const result = await resolvers.Query.user(null, { id: '1' }, { db: mockDb });
    expect(result).toEqual({ id: '1', name: 'Іван' });
  });
});
```

**2. Integration тести через Apollo Server:**
```javascript
import { ApolloServer } from '@apollo/server';
import { executeOperation } from '@apollo/server/testing';

const server = new ApolloServer({ typeDefs, resolvers });

it('query GetUser', async () => {
  const { body } = await server.executeOperation({
    query: GET_USER,
    variables: { id: '1' },
  });

  expect(body.singleResult.errors).toBeUndefined();
  expect(body.singleResult.data?.user?.name).toBe('Іван');
});
```

**3. E2E тести з реальним HTTP:**
```javascript
import request from 'supertest';

it('POST /graphql', async () => {
  const res = await request(app)
    .post('/graphql')
    .send({ query: '{ users { name } }' });

  expect(res.status).toBe(200);
  expect(res.body.data.users).toBeInstanceOf(Array);
});
```

</details>

---

### 55. Що таке Apollo Federation?

<details>
<summary>🔮 Відповідь</summary>

**Apollo Federation** — архітектурний підхід для побудови розподіленого GraphQL API з кількох незалежних сервісів (subgraphs), об'єднаних у єдиний supergraph через **Gateway**.

```
Client → Apollo Gateway (Router) → Users Subgraph
                                 → Products Subgraph
                                 → Orders Subgraph
```

**Subgraph** (`users-service`):
```graphql
# Позначаємо User як entity (може бути розширений іншими subgraph)
type User @key(fields: "id") {
  id: ID!
  name: String!
  email: String!
}
```

**Subgraph** (`orders-service`):
```graphql
# Розширюємо User з іншого subgraph
extend type User @key(fields: "id") {
  id: ID! @external
  orders: [Order!]!  # нове поле у User з orders-service
}

type Order {
  id: ID!
  total: Float!
}
```

**Gateway** автоматично об'єднує схеми і планує виконання запитів між сервісами.

</details>

---

### 56. Що таке `@key` директива у Federation?

<details>
<summary>🔮 Відповідь</summary>

**`@key`** — директива Federation, що визначає **первинний ключ** entity (об'єкта, що може бути розподілений між subgraphs).

```graphql
# Users subgraph
type User @key(fields: "id") {
  id: ID!
  name: String!
}

# Складений ключ (compound key)
type Product @key(fields: "id sku") {
  id: ID!
  sku: String!
  name: String!
}

# Вкладений ключ
type Order @key(fields: "id") {
  id: ID!
}
```

**Resolver для `__resolveReference`** (як Gateway отримує entity):
```javascript
const resolvers = {
  User: {
    // Gateway викликає це коли потрібно отримати User за id
    __resolveReference: async ({ id }, { db }) => {
      return db.users.findById(id);
    },
  },
};
```

Коли Orders subgraph повертає `{ __typename: 'User', id: '1' }`, Gateway знає, що потрібно звернутись до Users subgraph для отримання деталей.

</details>

---

### 57. Що таке `@external` та `@provides` у Federation?

<details>
<summary>🔮 Відповідь</summary>

**`@external`** — позначає поле, що визначене в іншому subgraph:

```graphql
# orders-service
extend type User @key(fields: "id") {
  id: ID! @external        # id визначений у users-service
  email: String! @external # email визначений у users-service
  orders: [Order!]!        # це поле визначаємо ми
}
```

**`@provides`** — вказує, що subgraph може повернути поля іншого subgraph без додаткового звернення:

```graphql
# reviews-service
extend type User @key(fields: "id") {
  id: ID! @external
  username: String! @external
}

type Review {
  id: ID!
  # reviews-service може відразу повернути username без запиту до users-service
  author: User! @provides(fields: "username")
}
```

**`@requires`** — поле залежить від зовнішніх полів:
```graphql
extend type Product @key(fields: "id") {
  id: ID! @external
  weight: Float! @external
  shippingCost: Float! @requires(fields: "weight")  # потрібен weight для розрахунку
}
```

</details>

---

### 58. Як реалізувати file upload у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

GraphQL не підтримує бінарні дані нативно. Використовується специфікація **GraphQL multipart request**.

```graphql
# Схема
scalar Upload

type Mutation {
  uploadAvatar(file: Upload!): String!
  uploadFiles(files: [Upload!]!): [String!]!
}
```

```javascript
// Сервер (graphql-upload)
import { graphqlUploadExpress } from 'graphql-upload';

app.use(graphqlUploadExpress({ maxFileSize: 10_000_000, maxFiles: 10 }));

const resolvers = {
  Mutation: {
    uploadAvatar: async (_, { file }) => {
      const { createReadStream, filename, mimetype } = await file;

      const stream = createReadStream();
      const path = `uploads/${Date.now()}-${filename}`;

      await new Promise((resolve, reject) => {
        stream.pipe(fs.createWriteStream(path))
          .on('finish', resolve)
          .on('error', reject);
      });

      return path;
    },
  },
};
```

```javascript
// Клієнт
const UPLOAD_AVATAR = gql`
  mutation UploadAvatar($file: Upload!) {
    uploadAvatar(file: $file)
  }
`;

const [uploadAvatar] = useMutation(UPLOAD_AVATAR);

const handleFileChange = (e) => {
  uploadAvatar({ variables: { file: e.target.files[0] } });
};
```

</details>

---

### 59. Що таке Subscriptions і як вони реалізовані?

<details>
<summary>🔮 Відповідь</summary>

**Subscriptions** використовують протокол **WebSocket** (або SSE) для підтримання постійного з'єднання і пуш-доставки подій.

```javascript
// Сервер (Apollo Server + WebSocket)
import { WebSocketServer } from 'ws';
import { useServer } from 'graphql-ws/lib/use/ws';
import { PubSub } from 'graphql-subscriptions';

const pubsub = new PubSub();

const resolvers = {
  Mutation: {
    createMessage: async (_, { text, chatId }, { pubsub }) => {
      const message = await db.messages.create({ text, chatId });

      // Публікуємо подію
      pubsub.publish(`MESSAGE_ADDED_${chatId}`, { messageAdded: message });

      return message;
    },
  },

  Subscription: {
    messageAdded: {
      // Підписуємось на канал
      subscribe: (_, { chatId }, { pubsub }) =>
        pubsub.asyncIterator(`MESSAGE_ADDED_${chatId}`),
    },
  },
};

// Налаштування WebSocket сервера
const wsServer = new WebSocketServer({ port: 4001 });
useServer({ schema }, wsServer);
```

```javascript
// Клієнт
const { data } = useSubscription(ON_MESSAGE_ADDED, {
  variables: { chatId: "123" },
  onSubscriptionData: ({ subscriptionData }) => {
    console.log('Нове повідомлення:', subscriptionData.data.messageAdded);
  },
});
```

</details>

---

### 60. Що таке Apollo Link?

<details>
<summary>🔮 Відповідь</summary>

**Apollo Link** — це middleware система для Apollo Client. Links — це функції, що обробляють GraphQL операції до та/або після запиту (як Express middleware).

```javascript
import { ApolloClient, InMemoryCache } from '@apollo/client';
import { HttpLink } from '@apollo/client/link/http';
import { AuthLink } from '@apollo/client/link/context';
import { onError } from '@apollo/client/link/error';
import { RetryLink } from '@apollo/client/link/retry';

// Auth link — додає токен до кожного запиту
const authLink = new ApolloLink((operation, forward) => {
  operation.setContext(({ headers }) => ({
    headers: {
      ...headers,
      authorization: `Bearer ${localStorage.getItem('token')}`,
    },
  }));
  return forward(operation);
});

// Error link — обробляє помилки
const errorLink = onError(({ graphQLErrors, networkError }) => {
  if (graphQLErrors?.some(e => e.extensions?.code === 'UNAUTHENTICATED')) {
    logout();
  }
});

// Retry link — повторює запит при мережевих помилках
const retryLink = new RetryLink({ attempts: { max: 3 } });

// HTTP link — кінцева точка ланцюга
const httpLink = new HttpLink({ uri: '/graphql' });

// Ланцюг: authLink → errorLink → retryLink → httpLink
const client = new ApolloClient({
  link: authLink.concat(errorLink).concat(retryLink).concat(httpLink),
  cache: new InMemoryCache(),
});
```

</details>

---

### 61. Що таке inline fragment?

<details>
<summary>🔮 Відповідь</summary>

**Inline fragment** — це анонімний фрагмент без окремого оголошення, що використовується безпосередньо у запиті. Зазвичай застосовується для `union` та `interface` типів.

```graphql
query GetFeed {
  feed {
    # Загальне поле, якщо є
    id

    # Inline fragment для кожного можливого типу
    ... on Post {
      title
      content
      author { name }
    }

    ... on Video {
      title
      duration
      thumbnailUrl
    }

    ... on Story {
      text
      expiresAt
    }
  }
}
```

**Inline fragment з директивою:**
```graphql
query GetUser($showDetails: Boolean!) {
  user(id: "1") {
    name
    ... on User @include(if: $showDetails) {
      email
      phone
      address
    }
  }
}
```

Різниця від named fragment: inline fragment — одноразовий, named fragment — повторно використовуваний.

</details>

---

### 62. Як GraphQL виконує запит (execution pipeline)?

<details>
<summary>🔮 Відповідь</summary>

GraphQL виконує запит у кілька етапів:

**1. Parse** — текст запиту парситься в AST (Abstract Syntax Tree)
**2. Validate** — AST перевіряється проти схеми (чи існують поля, чи правильні типи)
**3. Execute** — обходить AST і викликає відповідні resolvers

```
Клієнт: "query { user(id: 1) { name posts { title } } }"
    ↓ Parse
AST: OperationDefinition → SelectionSet → Field(user) → ...
    ↓ Validate
Перевірка: user існує? поле name існує? posts існує?
    ↓ Execute
resolver(Query.user) → resolver(User.name) + resolver(User.posts)
                                              ↓
                                      resolver(Post.title) × N
    ↓
{ data: { user: { name: "...", posts: [...] } } }
```

**Порядок виконання:**
- Query resolvers виконуються **паралельно**
- Mutation resolvers виконуються **послідовно**
- Child resolvers чекають батьківського resolver'а

</details>

---

### 63. Що таке `@skip` та `@include` директиви?

<details>
<summary>🔮 Відповідь</summary>

Це вбудовані директиви для **умовного включення/виключення** полів.

```graphql
# @include(if: Boolean!) — включити якщо true
# @skip(if: Boolean!)    — пропустити якщо true

query GetUser($showEmail: Boolean!, $skipPhone: Boolean!) {
  user(id: "1") {
    name
    email @include(if: $showEmail)   # email якщо showEmail = true
    phone @skip(if: $skipPhone)      # phone якщо skipPhone = false
    # Еквівалентно: phone @include(if: !$skipPhone)
  }
}
```

```json
// Змінні
{ "showEmail": true, "skipPhone": false }
```

**Відмінності:**
- `@include(if: false)` = поле не запитується взагалі (не надсилається в запиті)
- Результат аналогічний видаленню поля з запиту

**Корисно для:** опціональних деталей, дебагінгу, A/B тестування запитів.

</details>

---

### 64. Що таке Abstract Types і `__resolveType`?

<details>
<summary>🔮 Відповідь</summary>

**Abstract Types** — це `interface` та `union`, які самі не є конкретними типами даних.

Для них потрібен **`__resolveType`** — функція, що визначає конкретний тип об'єкта при виконанні.

```graphql
union SearchResult = User | Post | Comment
interface Node { id: ID! }
```

```javascript
const resolvers = {
  // Для union
  SearchResult: {
    __resolveType: (obj) => {
      if (obj.email) return 'User';
      if (obj.title) return 'Post';
      if (obj.text) return 'Comment';
      return null;
    },
  },

  // Для interface
  Node: {
    __resolveType: (obj) => {
      if (obj.__typename) return obj.__typename;
      // Або по структурі
      if ('email' in obj) return 'User';
      if ('title' in obj) return 'Post';
    },
  },
};
```

Без `__resolveType` GraphQL не зможе визначити який конкретний тип повернувся і видасть помилку.

</details>

---

### 65. Що таке `graphql-tools` і `makeExecutableSchema`?

<details>
<summary>🔮 Відповідь</summary>

**`@graphql-tools`** — набір утиліт для роботи з GraphQL схемами. `makeExecutableSchema` — основна функція, що об'єднує SDL і resolvers.

```javascript
import { makeExecutableSchema } from '@graphql-tools/schema';
import { mergeTypeDefs, mergeResolvers } from '@graphql-tools/merge';
import { loadFilesSync } from '@graphql-tools/load-files';

// Завантаження SDL з файлів
const typesArray = loadFilesSync('src/**/*.graphql');
const resolversArray = loadFilesSync('src/**/*.resolvers.js');

const schema = makeExecutableSchema({
  typeDefs: mergeTypeDefs(typesArray),
  resolvers: mergeResolvers(resolversArray),
});
```

**Додаткові можливості:**
```javascript
import { addMocksToSchema } from '@graphql-tools/mock';
import { wrapSchema, RenameTypes } from '@graphql-tools/wrap';

// Мокування схеми для розробки
const mockedSchema = addMocksToSchema({
  schema,
  mocks: {
    String: () => 'Mock string',
    User: () => ({ name: 'Mock User', email: 'mock@test.com' }),
  },
});

// Трансформація схеми
const transformedSchema = wrapSchema({
  schema,
  transforms: [new RenameTypes((name) => `${name}Type`)],
});
```

</details>

---

### 66. Що таке `useLazyQuery` у Apollo Client?

<details>
<summary>🔮 Відповідь</summary>

**`useLazyQuery`** — hook для виконання запиту **вручну** (не при рендері компонента), а у відповідь на подію.

```javascript
import { useLazyQuery } from '@apollo/client';

function SearchComponent() {
  // Запит не виконується при рендері
  const [searchUsers, { loading, data, error }] = useLazyQuery(SEARCH_USERS);

  const handleSearch = (searchTerm) => {
    // Виконується вручну
    searchUsers({
      variables: { search: searchTerm },
      fetchPolicy: 'network-only',
    });
  };

  return (
    <div>
      <input onChange={(e) => handleSearch(e.target.value)} />
      {loading && <Spinner />}
      {data?.users.map(user => <UserCard key={user.id} user={user} />)}
    </div>
  );
}
```

**Порівняння:**
- `useQuery` — виконується автоматично при монтуванні
- `useLazyQuery` — виконується вручну (пошук, завантаження по кліку)
- `useMutation` — завжди вручну

</details>

---

### 67. Що таке `writeQuery`/`readQuery` в Apollo Cache?

<details>
<summary>🔮 Відповідь</summary>

Методи для **прямого читання та запису** в Apollo Cache без мережевого запиту.

```javascript
import { useApolloClient } from '@apollo/client';

function MyComponent() {
  const client = useApolloClient();

  // Читання з кешу
  const readFromCache = () => {
    const data = client.cache.readQuery({
      query: GET_USERS,
      variables: { limit: 10 },
    });
    console.log(data?.users);
  };

  // Запис у кеш
  const writeToCache = (newUser) => {
    client.cache.writeQuery({
      query: GET_USERS,
      data: {
        users: [...existingUsers, newUser],
      },
    });
  };

  // Оновлення конкретного об'єкта
  const updateUser = (userId, name) => {
    client.cache.writeFragment({
      id: `User:${userId}`,
      fragment: gql`fragment UpdateName on User { name }`,
      data: { name },
    });
  };
}
```

</details>

---

### 68. Що таке rate limiting у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Rate limiting** — обмеження кількості запитів від одного клієнта за одиницю часу.

У GraphQL rate limiting складніший, ніж у REST, бо всі запити йдуть через один ендпоінт.

**Підходи:**

**1. По IP / токену (загальний):**
```javascript
import rateLimit from 'express-rate-limit';

app.use('/graphql', rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 хвилин
  max: 100,                   // max 100 запитів
  message: 'Забагато запитів',
}));
```

**2. По складності запиту (точніший):**
```javascript
// Замість обмеження кількості запитів — обмежуємо "бюджет"
// Складний запит коштує більше, ніж простий
const USER_QUERY_BUDGET = 1000; // на хвилину

const complexityPlugin = {
  async requestDidStart() {
    return {
      async didResolveOperation({ request, document }) {
        const cost = getComplexity({ schema, document });
        const currentBudget = await redis.decrby(`budget:${userId}`, cost);
        if (currentBudget < 0) {
          throw new Error('Перевищено ліміт запитів');
        }
      },
    };
  },
};
```

</details>

---

### 69. Що таке `@defer` та `@stream` директиви?

<details>
<summary>🔮 Відповідь</summary>

Це **Incremental Delivery** директиви (GraphQL spec, 2022+), що дозволяють отримувати частини відповіді поступово.

**`@defer`** — відкладає виконання фрагмента (завантажується пізніше):
```graphql
query GetUserProfile {
  user(id: "1") {
    name          # Приходить одразу
    email

    # Важкий для завантаження блок — приходить пізніше
    ... @defer {
      recentActivity { description }
      recommendations { title }
    }
  }
}
```

**`@stream`** — поступова доставка елементів списку:
```graphql
query GetLargeList {
  products @stream(initialCount: 3) {
    id
    name
    price
  }
}
# Спочатку приходять перші 3 продукти, потім решта
```

Клієнт отримує multipart HTTP response з кількома частинами:
```
Content-Type: multipart/mixed
---
{ "data": { "user": { "name": "Іван" } }, "hasNext": true }
---
{ "incremental": [{ "data": { "recentActivity": [...] } }], "hasNext": false }
```

</details>

---

### 70. Що таке GraphQL Yoga?

<details>
<summary>🔮 Відповідь</summary>

**GraphQL Yoga** — це сучасний, повнофункціональний GraphQL сервер від The Guild, побудований на стандартах Web API (fetch, Response).

**Переваги:**
- Підтримка `@defer` і `@stream` з коробки
- Runs anywhere: Node.js, Deno, Cloudflare Workers, Bun
- Вбудована підтримка file uploads
- GraphiQL з коробки
- Побудований на `graphql-js`

```javascript
import { createYoga, createSchema } from 'graphql-yoga';
import { createServer } from 'http';

const yoga = createYoga({
  schema: createSchema({
    typeDefs: /* GraphQL */ `
      type Query {
        hello: String!
      }
    `,
    resolvers: {
      Query: {
        hello: () => 'Привіт, GraphQL!',
      },
    },
  }),
});

const server = createServer(yoga);
server.listen(4000, () => {
  console.log('Server running at http://localhost:4000/graphql');
});
```

GraphQL Yoga часто обирають як альтернативу Apollo Server за меншу складність і кращу підтримку стандартів.

</details>

---

## Senior (71–100)

---

### 71. Як спроектувати масштабовану GraphQL Federation архітектуру?

<details>
<summary>🔮 Відповідь</summary>

**Принципи проектування Federation:**

**1. Розбиття по доменах (domain-driven):**
```
users-subgraph     → User, Profile, Authentication
products-subgraph  → Product, Category, Inventory
orders-subgraph    → Order, OrderItem, Payment
notifications-subgraph → Notification, Email, Push
```

**2. Єдиний supergraph через Apollo Router:**
```yaml
# router.yaml
supergraph:
  listen: 0.0.0.0:4000
  path: /graphql

subgraphs:
  users:
    routing_url: http://users-service:4001/graphql
  products:
    routing_url: http://products-service:4002/graphql
  orders:
    routing_url: http://orders-service:4003/graphql
```

**3. Entity ownership:**
```graphql
# users-subgraph — власник User
type User @key(fields: "id") {
  id: ID!
  name: String!
  email: String!
}

# orders-subgraph — розширює User
extend type User @key(fields: "id") {
  id: ID! @external
  orders(first: Int, after: String): OrderConnection!
}
```

**4. Уникати надмірних cross-subgraph запитів** — через `@provides` і локальні денормалізовані дані.

**5. Schema Registry** (Apollo Studio) — версіонування, lint, breaking changes detection.

</details>

---

### 72. Що таке query plan у Apollo Federation?

<details>
<summary>🔮 Відповідь</summary>

**Query Plan** — це план виконання, який Apollo Router/Gateway генерує для кожного запиту, що розподіляє роботу між subgraphs.

```graphql
# Клієнтський запит
query {
  user(id: "1") {
    name         # users-subgraph
    email        # users-subgraph
    orders {     # orders-subgraph
      id
      total
      products { # products-subgraph
        name
        price
      }
    }
  }
}
```

**Query Plan (спрощено):**
```
Fetch(users-subgraph):
  { user(id: "1") { name email __typename id } }

Flatten(user):
  Fetch(orders-subgraph):
    { _entities(representations: [{__typename:"User", id:"1"}]) {
        ... on User { orders { id total __typename productIds } }
      }
    }

Flatten(orders[*]):
  Fetch(products-subgraph):
    { _entities(representations: [{__typename:"Product", id:...}]) {
        ... on Product { name price }
      }
    }
```

Ключовий механізм: `_entities` query — спеціальний запит Federation для отримання entities за їх ключами.

</details>

---

### 73. Як реалізувати розподілений кеш у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Full Response Caching** через Redis:

```javascript
import { useResponseCache } from '@graphql-yoga/plugin-response-cache';
import { createRedisCache } from '@envelop/response-cache-redis';
import Redis from 'ioredis';

const redis = new Redis({ host: 'redis', port: 6379 });

const yoga = createYoga({
  schema,
  plugins: [
    useResponseCache({
      cache: createRedisCache({ redis }),
      // TTL за типом
      ttlPerType: {
        User: 60,        // 60 секунд
        Post: 300,       // 5 хвилин
        Config: 3600,    // 1 година
      },
      // Інвалідація при мутаціях
      invalidateViaMutation: true,
      // Кешувати лише для авторизованих так само
      session: (request) => request.headers.get('authorization') || 'public',
    }),
  ],
});
```

**Persisted Document Cache:**
```javascript
// Кешування parsed/validated документів
import LRU from 'lru-cache';

const documentCache = new LRU({ max: 1000 });

const server = new ApolloServer({
  plugins: [{
    requestDidStart: () => ({
      parsingDidStart: ({ queryString }) => {
        const cached = documentCache.get(queryString);
        if (cached) return () => cached;  // skip parsing
      },
    }),
  }],
});
```

**CDN Caching** для persisted queries через GET:
```
GET /graphql?operationName=GetUser&variables={"id":"1"}&extensions={"persistedQuery":{...}}
Cache-Control: public, max-age=60
```

</details>

---

### 74. Як реалізувати observability у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Трирівнева observability:**

**1. Metrics (Prometheus):**
```javascript
import { usePrometheus } from '@envelop/prometheus';
import { Registry, Counter, Histogram } from 'prom-client';

const register = new Registry();

const yoga = createYoga({
  plugins: [
    usePrometheus({
      registry: register,
      // Метрики
      execute: true,           // час виконання
      errors: true,            // помилки
      requestCount: true,      // кількість запитів
      requestTotalDuration: true,
      resolvers: true,         // час роботи кожного resolver
      resolversWhiteList: ['Query.*', 'Mutation.*'],
    }),
  ],
});

// Ендпоінт для Prometheus
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});
```

**2. Tracing (OpenTelemetry):**
```javascript
import { useOpenTelemetry } from '@envelop/opentelemetry';
import { NodeTracerProvider } from '@opentelemetry/node';

const provider = new NodeTracerProvider();
provider.register();

const yoga = createYoga({
  plugins: [
    useOpenTelemetry({
      resolvers: true,     // span для кожного resolver
      variables: true,     // логувати змінні
      result: false,       // не логувати результати (PII)
    }),
  ],
});
```

**3. Structured Logging:**
```javascript
import { useLogger } from '@envelop/core';
import pino from 'pino';

const logger = pino({ level: 'info' });

const yoga = createYoga({
  plugins: [
    useLogger({
      logFn: (eventName, args) => {
        logger.info({
          event: eventName,
          operationName: args.args?.contextValue?.params?.operationName,
          userId: args.args?.contextValue?.currentUser?.id,
        });
      },
    }),
  ],
});
```

</details>

---

### 75. Як захистити GraphQL API від DoS атак?

<details>
<summary>🔮 Відповідь</summary>

**Комплексний захист:**

**1. Query Depth Limiting:**
```javascript
import depthLimit from 'graphql-depth-limit';
validationRules: [depthLimit(7)]
```

**2. Query Complexity:**
```javascript
// Кожне поле має вартість, списки множать вартість
validationRules: [createComplexityLimitRule(1000)]
```

**3. Query Whitelisting (найнадійніший):**
```javascript
// Дозволяти лише відомі, заздалегідь визначені запити
const allowedQueries = new Map([
  ['sha256:abc123', 'query GetUser...'],
  ['sha256:def456', 'mutation CreatePost...'],
]);

const whitelistPlugin = {
  async requestDidStart({ request }) {
    const hash = request.extensions?.persistedQuery?.sha256Hash;
    if (!hash || !allowedQueries.has(`sha256:${hash}`)) {
      throw new Error('Query not allowed');
    }
  },
};
```

**4. Timeout:**
```javascript
import { useDeadlinePlugin } from '@envelop/response-cache';

plugins: [
  useDeadlinePlugin({ timeout: 5000 }),  // 5 секунд max
]
```

**5. Вимкнути introspection у prod:**
```javascript
import { NoSchemaIntrospectionCustomRule } from 'graphql';

validationRules: [
  process.env.NODE_ENV === 'production'
    ? NoSchemaIntrospectionCustomRule
    : null,
].filter(Boolean)
```

**6. Field-level Authorization** — навіть якщо запит пройшов, дані повертаються лише авторизованим.

</details>

---

### 76. Що таке schema evolution і backward compatibility?

<details>
<summary>🔮 Відповідь</summary>

GraphQL пропагує **еволюцію схеми** замість версіонування. Ключовий принцип: **non-breaking changes**.

**Безпечні (non-breaking) зміни:**
```graphql
# ✅ Додати нове поле
type User {
  id: ID!
  name: String!
  email: String!   # НОВЕ — клієнти ігнорують невідомі поля
}

# ✅ Додати новий тип
type UserProfile { ... }

# ✅ Зробити обов'язкове поле nullable
# name: String!  →  name: String   # клієнти що очікують String! отримають String

# ✅ Додати значення в enum
enum Status { ACTIVE, INACTIVE, PENDING }  # додаємо PENDING
```

**Небезпечні (breaking) зміни:**
```graphql
# ❌ Видалити поле
# ❌ Перейменувати поле
# ❌ Змінити тип поля  String → Int
# ❌ Зробити nullable поле non-null
# ❌ Видалити значення enum
# ❌ Змінити аргумент
```

**Стратегія deprecation:**
```graphql
type User {
  # Крок 1: deprecated
  username: String @deprecated(reason: "Використовуйте `handle`")
  # Крок 2: новий
  handle: String!
}
# Крок 3: через N місяців видалити username
```

**Schema Registry** (Apollo Studio, Rover CLI) — автоматично виявляє breaking changes перед деплоєм.

</details>

---

### 77. Що таке Automatic Persisted Queries (APQ) і як це покращує продуктивність?

<details>
<summary>🔮 Відповідь</summary>

**APQ** зменшує розмір HTTP payload надсилаючи хеш замість повного тексту запиту.

**Потік без APQ:**
```
POST /graphql
Body: { "query": "query GetUser($id: ID!) { user(id: $id) { id name email posts { id title } } }" }
# ~150 bytes для невеликого запиту, може бути 5KB+ для складних
```

**Потік з APQ:**
```
1. GET /graphql?extensions={"persistedQuery":{"sha256Hash":"abc..."}}
   ← 404 (перший раз хеш невідомий)

2. POST /graphql { query: "...", extensions: { persistedQuery: { sha256Hash: "abc..." } } }
   ← 200 (сервер кешує хеш)

3. GET /graphql?extensions={"persistedQuery":{"sha256Hash":"abc..."}}
   ← 200 (тепер через GET, CDN може кешувати)
```

**Переваги:**
- Зменшення payload на 80-90%
- GET запити кешуються CDN (Cloudflare, Fastly)
- Безпека: сервер виконує лише відомі запити

```javascript
// Сервер — зберігаємо у Redis
import { KeyValueCache } from '@apollo/utils.keyvaluecache';
const server = new ApolloServer({
  cache: new KeyValueCache(redisClient),
  plugins: [ApolloServerPluginCacheControl({ defaultMaxAge: 30 })],
});
```

</details>

---

### 78. Як реалізувати real-time масштабовано (Subscriptions у продакшені)?

<details>
<summary>🔮 Відповідь</summary>

Вбудований `PubSub` не масштабується — він in-memory і не підходить для кількох Node.js процесів.

**Рішення: Redis Pub/Sub:**
```javascript
import { RedisPubSub } from 'graphql-redis-subscriptions';
import Redis from 'ioredis';

const pubsub = new RedisPubSub({
  publisher: new Redis({ host: 'redis' }),
  subscriber: new Redis({ host: 'redis' }),
});

// Усі сервери підписані на Redis — подія досягає правильного клієнта
const resolvers = {
  Subscription: {
    orderUpdated: {
      subscribe: (_, { orderId }) =>
        pubsub.asyncIterator(`ORDER_UPDATED:${orderId}`),
    },
  },
  Mutation: {
    updateOrder: async (_, { id, status }, { pubsub }) => {
      const order = await db.orders.update(id, { status });
      // Публікація в Redis — всі сервери отримають подію
      await pubsub.publish(`ORDER_UPDATED:${id}`, { orderUpdated: order });
      return order;
    },
  },
};
```

**Альтернатива: SSE (Server-Sent Events)** — простіший протокол, не потребує WebSocket.

**Масштабування WebSocket:**
- Sticky Sessions у load balancer
- Або централізований WebSocket gateway (окремий сервіс)
- Або використати managed service (Ably, Pusher, AWS AppSync)

</details>

---

### 79. Що таке `graphql-js` execution engine і як його кастомізувати?

<details>
<summary>🔮 Відповідь</summary>

**`graphql-js`** — референсна реалізація GraphQL від Facebook. Надає `execute()`, `parse()`, `validate()`.

```javascript
import { execute, parse, validate, buildSchema } from 'graphql';

const schema = buildSchema(`
  type Query { hello: String }
`);

const document = parse('{ hello }');
const errors = validate(schema, document);

if (errors.length === 0) {
  const result = await execute({
    schema,
    document,
    rootValue: { hello: () => 'World' },
    contextValue: { db },
    variableValues: {},
    operationName: null,
  });
}
```

**Кастомна execution через Envelop:**
```javascript
import { envelop, useSchema, useExtendContext } from '@envelop/core';
import { useDepthLimit } from '@envelop/depth-limit';
import { useResponseCache } from '@envelop/response-cache';

const getEnveloped = envelop({
  plugins: [
    useSchema(schema),
    useExtendContext(() => ({ db, redis })),
    useDepthLimit({ maxDepth: 7 }),
    useResponseCache({ ttl: 2000 }),
    // Можна замінити сам execute engine!
    // useEngine({ parse, validate, execute, subscribe })
  ],
});

// Використання
const { execute, schema, contextFactory } = getEnveloped({ req });
const result = await execute({ schema, document, contextValue: await contextFactory() });
```

</details>

---

### 80. Що таке Envelop і plugin система для GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Envelop** — це middleware система для GraphQL execution pipeline від The Guild. Дозволяє додавати cross-cutting concerns без зміни resolvers.

```javascript
import { envelop, useSchema } from '@envelop/core';
import { useAuth0 } from '@envelop/auth0';
import { useOpenTelemetry } from '@envelop/opentelemetry';
import { useResponseCache } from '@envelop/response-cache';
import { useRateLimiter } from '@envelop/rate-limiter';

const getEnveloped = envelop({
  plugins: [
    useSchema(schema),

    // Автентифікація
    useAuth0({ domain: 'my-app.auth0.com', audience: 'my-api' }),

    // Трейсинг
    useOpenTelemetry({ resolvers: true }),

    // Кешування відповідей
    useResponseCache({ ttl: 5000 }),

    // Rate limiting
    useRateLimiter({ identifyFn: (ctx) => ctx.user?.id || ctx.ip }),
  ],
});
```

**Власний Envelop plugin:**
```javascript
const useMyPlugin = () => ({
  onExecute({ args }) {
    const start = Date.now();
    return {
      onExecuteDone({ result }) {
        console.log(`Query took ${Date.now() - start}ms`);
      },
    };
  },
});
```

GraphQL Yoga базується на Envelop.

</details>

---

### 81. Що таке schema registry і навіщо він потрібен?

<details>
<summary>🔮 Відповідь</summary>

**Schema Registry** — централізоване сховище GraphQL схем з версіонуванням, валідацією та моніторингом змін.

**Можливості (Apollo Studio / Rover CLI):**

```bash
# Публікація subgraph схеми
rover subgraph publish my-supergraph@prod \
  --name users \
  --schema ./users.graphql \
  --routing-url http://users:4001/graphql

# Перевірка breaking changes
rover subgraph check my-supergraph@prod \
  --name users \
  --schema ./users-new.graphql
# OUTPUT: ❌ Breaking: Field `User.username` was removed
#         ✅ Non-breaking: Field `User.handle` was added
```

**Власний registry через Redis:**
```javascript
// Зберігаємо схему при старті
await redis.set(
  `schema:${serviceName}:${version}`,
  printSchema(schema),
  'EX', 86400
);

// Gateway завантажує актуальні схеми
const schemas = await Promise.all(
  services.map(name => redis.get(`schema:${name}:latest`))
);
```

**Навіщо:**
- Breaking change detection перед деплоєм
- Rollback до попередньої версії
- Аудит змін
- Автоматичне оновлення Gateway при зміні subgraph

</details>

---

### 82. Як реалізувати multi-tenant GraphQL API?

<details>
<summary>🔮 Відповідь</summary>

**Multi-tenancy** — один API обслуговує кількох незалежних клієнтів (tenants) з ізоляцією даних.

```javascript
// Стратегія 1: Tenant з заголовка
const server = new ApolloServer({
  context: async ({ req }) => {
    const tenantId = req.headers['x-tenant-id'];
    if (!tenantId) throw new Error('Tenant ID required');

    // Отримуємо конфігурацію tenant з кешу або БД
    const tenant = await tenantCache.get(tenantId)
      || await db.tenants.findById(tenantId);

    // Ізольоване підключення до БД для кожного tenant
    const tenantDb = await getDbConnection(tenant.databaseUrl);

    return { tenant, db: tenantDb, currentUser };
  },
});

// Resolver автоматично ізольований
const resolvers = {
  Query: {
    users: (_, __, { db, tenant }) => {
      // db вже ізольована для цього tenant
      return db.users.findAll();
    },
  },
};
```

**Стратегія 2: Row-level security:**
```javascript
// Всі запити автоматично фільтруються по tenantId
const resolvers = {
  Query: {
    users: (_, args, { db, tenant }) =>
      db.users.findAll({ where: { tenantId: tenant.id } }),
  },
};
```

**Стратегія 3: Schema per tenant** (для різних схем):
```javascript
const schemas = new Map();
// Генеруємо/кешуємо схему для кожного tenant
const getSchemaForTenant = async (tenantId) => {
  if (!schemas.has(tenantId)) {
    const config = await db.tenants.getConfig(tenantId);
    schemas.set(tenantId, buildTenantSchema(config));
  }
  return schemas.get(tenantId);
};
```

</details>

---

### 83. Як реалізувати CQRS з GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**CQRS (Command Query Responsibility Segregation)** — розділення читання (Query) та запису (Command/Mutation).

```graphql
# GraphQL природно мапується на CQRS:
# Query → Read side (оптимізовано для читання)
# Mutation → Write side (команди)

type Query {
  # Read side — може використовувати read replica або read model
  userProfile(id: ID!): UserProfile!
  orderSummary(id: ID!): OrderSummary!
}

type Mutation {
  # Commands — повертають лише підтвердження (не read model)
  createOrder(input: CreateOrderInput!): CreateOrderResult!
  cancelOrder(id: ID!): CancelOrderResult!
}

type CreateOrderResult {
  success: Boolean!
  orderId: ID           # або null якщо async
  estimatedProcessingTime: Int
}
```

```javascript
// Write side — через Command Bus
const resolvers = {
  Mutation: {
    createOrder: async (_, { input }, { commandBus, currentUser }) => {
      const command = new CreateOrderCommand({
        userId: currentUser.id,
        items: input.items,
      });

      try {
        const orderId = await commandBus.dispatch(command);
        return { success: true, orderId };
      } catch (e) {
        return { success: false, error: e.message };
      }
    },
  },

  // Read side — з оптимізованого read store
  Query: {
    orderSummary: (_, { id }, { readDb }) =>
      readDb.orderSummaries.findById(id),  // denormalized view
  },
};
```

</details>

---

### 84. Що таке Event Sourcing і як інтегрувати з GraphQL Subscriptions?

<details>
<summary>🔮 Відповідь</summary>

**Event Sourcing** — стан системи визначається послідовністю events. GraphQL Subscriptions — ідеальний transport для event-driven архітектур.

```javascript
// Event Store (Kafka, EventStoreDB)
// Subscription resolver підписується на event stream

import { Kafka } from 'kafkajs';

const kafka = new Kafka({ brokers: ['kafka:9092'] });

const resolvers = {
  Subscription: {
    orderEvents: {
      subscribe: async function* (_, { orderId }) {
        const consumer = kafka.consumer({ groupId: `gql-${Date.now()}` });
        await consumer.connect();
        await consumer.subscribe({ topic: 'order-events', fromBeginning: false });

        await consumer.run({
          eachMessage: async ({ message }) => {
            const event = JSON.parse(message.value.toString());
            if (event.orderId === orderId) {
              yield { orderEvents: event };
            }
          },
        });

        // Cleanup при відписці
        return () => consumer.disconnect();
      },
    },
  },
};
```

```graphql
subscription WatchOrder($orderId: ID!) {
  orderEvents(orderId: $orderId) {
    type       # ORDER_CREATED, PAYMENT_RECEIVED, SHIPPED
    timestamp
    payload
    aggregateVersion
  }
}
```

**Replay Events через Query:**
```graphql
query GetOrderHistory($orderId: ID!) {
  orderEventHistory(orderId: $orderId) {
    events { type timestamp payload }
    currentState { status total }
  }
}
```

</details>

---

### 85. Як оптимально реалізувати DataLoader для складних випадків?

<details>
<summary>🔮 Відповідь</summary>

**Складні кейси DataLoader:**

**1. DataLoader з параметрами (per-request options):**
```javascript
// Не можна передавати об'єкт як ключ — лише примітиви
// Рішення: серіалізуємо ключ
const postsByUserLoader = new DataLoader(
  async (keys) => {
    // keys: ["userId:1:limit:10", "userId:2:limit:5"]
    const parsed = keys.map(k => {
      const [,userId,,limit] = k.split(':');
      return { userId, limit: parseInt(limit) };
    });
    // ...батч запит
  },
  { cacheKeyFn: (key) => key }
);

// Використання:
loader.load(`userId:${userId}:limit:${limit}`)
```

**2. Прим'яні помилки DataLoader:**
```javascript
const userLoader = new DataLoader(async (ids) => {
  const users = await db.users.findByIds(ids);
  return ids.map(id => {
    const user = users.find(u => u.id === id);
    // Повертаємо Error для відсутніх — DataLoader перекидає його
    return user || new Error(`User ${id} not found`);
  });
});
```

**3. DataLoader з прогрівом кешу:**
```javascript
// Прогрів — заповнюємо кеш наявними даними
const userLoader = new DataLoader(batchLoadUsers);

// Якщо вже завантажили users у Query resolver — прогрів
const users = await db.users.findAll();
users.forEach(user => userLoader.prime(user.id, user));
```

**4. Вимкнення кешу для конкретних ключів:**
```javascript
// Для даних що часто змінюються
userLoader.clear(userId).load(userId);
```

</details>

---

### 86. Як реалізувати GraphQL Gateway без Apollo Federation?

<details>
<summary>🔮 Відповідь</summary>

**Власний Gateway через Schema Stitching + Type Merging:**

```javascript
import { stitchSchemas } from '@graphql-tools/stitch';
import { schemaFromExecutor, wrapSchema } from '@graphql-tools/wrap';
import { buildHTTPExecutor } from '@graphql-tools/executor-http';

async function buildGateway() {
  // Отримуємо схеми від сервісів через introspection
  const usersExecutor = buildHTTPExecutor({ endpoint: 'http://users:4001/graphql' });
  const postsExecutor = buildHTTPExecutor({ endpoint: 'http://posts:4002/graphql' });

  const usersSubschema = {
    schema: await schemaFromExecutor(usersExecutor),
    executor: usersExecutor,
    merge: {
      User: {
        fieldName: 'user',
        selectionSet: '{ id }',
        args: (obj) => ({ id: obj.id }),
      },
    },
  };

  const postsSubschema = {
    schema: await schemaFromExecutor(postsExecutor),
    executor: postsExecutor,
    merge: {
      User: {
        fieldName: 'userById',
        selectionSet: '{ id }',
        args: (obj) => ({ id: obj.id }),
      },
    },
  };

  return stitchSchemas({
    subschemas: [usersSubschema, postsSubschema],
  });
}
```

**Різниця від Federation:**
- Schema Stitching — більш гнучкий, але складніший у налаштуванні
- Federation — структурованіший, кращий tooling, рекомендується для нових проектів

</details>

---

### 87. Що таке GraphQL over WebSocket protocols (graphql-ws vs subscriptions-transport-ws)?

<details>
<summary>🔮 Відповідь</summary>

Два конкуруючих протоколи для GraphQL subscriptions через WebSocket:

**`subscriptions-transport-ws`** (старий, застарілий):
- Протокол: `graphql-ws` (назва пакета ≠ назва протоколу!)
- Проблеми з безпекою та надійністю
- Не підтримується активно

**`graphql-ws`** (сучасний, рекомендований):
- Протокол: `graphql-transport-ws`
- Активно підтримується
- Кращий error handling
- Підтримка ping/pong keepalive

```javascript
// Сервер (Apollo Server 4 + graphql-ws)
import { WebSocketServer } from 'ws';
import { useServer } from 'graphql-ws/lib/use/ws';
import { ApolloServer } from '@apollo/server';

const httpServer = createServer(app);
const wsServer = new WebSocketServer({ server: httpServer, path: '/graphql' });

const serverCleanup = useServer({
  schema,
  context: async (ctx) => {
    // ctx.connectionParams — параметри з'єднання (для auth)
    const token = ctx.connectionParams?.authorization;
    return { user: await verifyToken(token) };
  },
  onConnect: async (ctx) => {
    // Валідація при підключенні
    if (!ctx.connectionParams?.authorization) {
      throw new Error('Missing auth token');
    }
  },
}, wsServer);
```

```javascript
// Клієнт (Apollo Client)
import { GraphQLWsLink } from '@apollo/client/link/subscriptions';
import { createClient } from 'graphql-ws';

const wsLink = new GraphQLWsLink(createClient({
  url: 'ws://localhost:4000/graphql',
  connectionParams: { authorization: `Bearer ${token}` },
  retryAttempts: 5,
}));
```

</details>

---

### 88. Як реалізувати field-level permissions через Schema Directives?

<details>
<summary>🔮 Відповідь</summary>

**Schema Directives** для авторизації на рівні схеми:

```graphql
directive @auth(
  roles: [Role!]! = [USER]
  ownerField: String
) on FIELD_DEFINITION | OBJECT

directive @rateLimit(
  max: Int!
  window: String!
) on FIELD_DEFINITION

type User {
  id: ID!
  name: String!
  email: String! @auth(roles: [ADMIN, SELF])
  salary: Float! @auth(roles: [ADMIN])
  privateNotes: String @auth(roles: [SELF], ownerField: "id")
}

type Mutation {
  deleteUser(id: ID!): Boolean! @auth(roles: [ADMIN])
  sendEmail: Boolean! @rateLimit(max: 5, window: "1m")
}
```

```javascript
import { mapSchema, getDirective, MapperKind } from '@graphql-tools/utils';
import { defaultFieldResolver } from 'graphql';

function authDirectiveTransformer(schema) {
  return mapSchema(schema, {
    [MapperKind.OBJECT_FIELD]: (fieldConfig) => {
      const authDirective = getDirective(schema, fieldConfig, 'auth')?.[0];
      if (!authDirective) return fieldConfig;

      const { roles, ownerField } = authDirective;
      const { resolve = defaultFieldResolver } = fieldConfig;

      return {
        ...fieldConfig,
        resolve: async (source, args, context, info) => {
          const { currentUser } = context;

          if (!currentUser) {
            throw new GraphQLError('Not authenticated', {
              extensions: { code: 'UNAUTHENTICATED' },
            });
          }

          const hasRole = roles.some(r => currentUser.roles.includes(r));
          const isSelf = ownerField && source[ownerField] === currentUser.id;

          if (!hasRole && !isSelf) {
            throw new GraphQLError('Not authorized', {
              extensions: { code: 'FORBIDDEN' },
            });
          }

          return resolve(source, args, context, info);
        },
      };
    },
  });
}

const schema = authDirectiveTransformer(makeExecutableSchema({ typeDefs, resolvers }));
```

</details>

---

### 89. Що таке Federated Subscriptions і як їх реалізувати?

<details>
<summary>🔮 Відповідь</summary>

Apollo Router підтримує Federated Subscriptions (від Router v1.28+).

**Архітектура:**
```
Client ←WebSocket→ Apollo Router ←WebSocket/SSE→ Subgraph
```

**Subgraph з subscription:**
```graphql
# orders-subgraph schema
type Subscription {
  orderCreated: Order!
  orderStatusChanged(orderId: ID): Order!
}
```

```javascript
// Router config (router.yaml)
subscription:
  enabled: true
  mode:
    passthrough:
      all:
        path: /subscriptions  # WebSocket ендпоінт subgraph
```

**Callback mode** (альтернатива — subgraph надсилає callback до Router):
```yaml
subscription:
  enabled: true
  mode:
    callback:
      public_url: https://my-router.example.com/callback
      heartbeat_interval: 5s
```

```javascript
// Subgraph resolver
const resolvers = {
  Subscription: {
    orderCreated: {
      subscribe: (_, __, { pubsub }) =>
        pubsub.asyncIterator('ORDER_CREATED'),
    },
  },
};
```

**Обмеження:** у Federation, subscriptions можуть звертатись лише до одного subgraph (не між кількома).

</details>

---

### 90. Як налаштувати CI/CD pipeline для GraphQL API?

<details>
<summary>🔮 Відповідь</summary>

**GitHub Actions pipeline:**

```yaml
# .github/workflows/graphql.yml
name: GraphQL CI/CD

on: [push, pull_request]

jobs:
  schema-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      # Перевірка breaking changes
      - name: Check schema changes
        run: |
          npm install -g @apollo/rover
          rover subgraph check my-graph@prod \
            --name users \
            --schema ./src/schema.graphql

  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env: { POSTGRES_DB: test, POSTGRES_PASSWORD: test }

    steps:
      - uses: actions/checkout@v3
      - run: npm ci
      - run: npm test

      # GraphQL specific тести
      - name: Run GraphQL integration tests
        run: npm run test:graphql

  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm ci

      # Lint GraphQL схеми та операції
      - name: GraphQL ESLint
        run: npx eslint --ext .graphql,.ts src/

      # Перевірка що codegen актуальний
      - name: Check codegen is up to date
        run: |
          npm run codegen
          git diff --exit-code src/generated/

  deploy:
    needs: [schema-check, test, lint]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Publish schema to registry
        run: |
          rover subgraph publish my-graph@prod \
            --name users \
            --schema ./src/schema.graphql \
            --routing-url https://users.prod.example.com/graphql
```

</details>

---

### 91. Що таке GraphQL Inspector і як його використовувати?

<details>
<summary>🔮 Відповідь</summary>

**GraphQL Inspector** — інструмент для порівняння схем, валідації та тестування GraphQL.

```bash
npm install -g @graphql-inspector/cli

# Порівняти дві версії схеми
graphql-inspector diff schema-old.graphql schema-new.graphql

# Вивід:
# ✅ Field `User.handle` was added
# ❌ Field `User.username` was removed (breaking)
# ⚠️  Field `User.bio` changed type from String to String! (potentially breaking)

# Перевірити чи клієнтські операції валідні проти нової схеми
graphql-inspector validate 'src/**/*.graphql' schema.graphql

# Знайти невикористовувані поля
graphql-inspector coverage 'src/**/*.graphql' schema.graphql

# Генерація fake даних для тестування
graphql-inspector similar schema.graphql
```

**Інтеграція в CI:**
```javascript
// graphql-inspector.config.js
module.exports = {
  schema: {
    ref: 'main',
    path: 'schema.graphql',
    url: 'https://api.github.com/repos/my-org/my-repo/contents/schema.graphql',
  },
  documents: {
    files: 'src/**/*.graphql',
  },
  notifications: {
    slack: process.env.SLACK_WEBHOOK_URL,
  },
};
```

</details>

---

### 92. Як реалізувати GraphQL API versioning без версій?

<details>
<summary>🔮 Відповідь</summary>

GraphQL не рекомендує `/v1`, `/v2` підхід. Натомість — **continuous evolution**.

**Стратегії:**

**1. @deprecated + grace period:**
```graphql
type Query {
  # v1 (deprecated)
  getUser(id: ID!): User @deprecated(reason: "Use `user` query")
  # v2 (current)
  user(id: ID!): User
}
```

**2. Field aliasing та трансформація:**
```graphql
type User {
  id: ID!
  fullName: String!  # нова назва
  name: String! @deprecated(reason: "Use `fullName`")  # стара назва (forwarding)
}
```

```javascript
const resolvers = {
  User: {
    fullName: (user) => user.fullName || user.name,
    name: (user) => user.fullName || user.name,  // backwards compat
  },
};
```

**3. Operation-based versioning через persisted queries:**
```
# Клієнт v1 використовує хеш abc123 (старий запит)
# Клієнт v2 використовує хеш def456 (новий запит)
# Обидва працюють одночасно
```

**4. Типи з версіями (лише як крайній захід):**
```graphql
type UserV2 {
  id: ID!
  profile: UserProfile!  # замість розрізнених полів
}
```

**Моніторинг usage** (Apollo Studio) — показує які deprecated поля ще використовуються клієнтами → безпечний час для видалення.

</details>

---

### 93. Що таке `graphql-http` специфікація і як вона відрізняється від GraphQL over HTTP?

<details>
<summary>🔮 Відповідь</summary>

**GraphQL over HTTP** — офіційна специфікація IETF (2023) для транспортного рівня GraphQL.

**Ключові вимоги специфікації:**

```
# Запит (обов'язковий)
POST /graphql HTTP/1.1
Content-Type: application/json
Accept: application/graphql-response+json

{ "query": "...", "variables": {} }
```

**Нові типи відповіді:**
- `application/graphql-response+json` — новий тип для GraphQL відповідей
- `application/json` — старий, ще підтримується
- `multipart/mixed` — для `@defer`/`@stream`

**Статус-коди (змінено від "завжди 200"):**
```
200 OK — успішне виконання (навіть з errors у data)
400 Bad Request — невалідний JSON, відсутнє поле query
405 Method Not Allowed — неправильний HTTP метод
406 Not Acceptable — неправильний Accept заголовок
415 Unsupported Media Type — неправильний Content-Type
```

```javascript
// graphql-http — референсна реалізація специфікації
import { createHandler } from 'graphql-http/lib/use/express';

app.use('/graphql', createHandler({ schema }));
```

GraphQL Yoga та сучасний Apollo Server відповідають цій специфікації.

</details>

---

### 94. Як правильно організувати великий GraphQL проект (структура файлів)?

<details>
<summary>🔮 Відповідь</summary>

**Рекомендована структура (feature-based):**

```
src/
├── schema/
│   ├── index.ts          # makeExecutableSchema
│   ├── scalars/
│   │   ├── Date.ts
│   │   └── JSON.ts
│   └── directives/
│       └── auth.ts
│
├── modules/
│   ├── user/
│   │   ├── user.typedefs.graphql
│   │   ├── user.resolvers.ts
│   │   ├── user.loader.ts       # DataLoader
│   │   ├── user.service.ts      # бізнес-логіка
│   │   └── user.test.ts
│   │
│   ├── post/
│   │   ├── post.typedefs.graphql
│   │   ├── post.resolvers.ts
│   │   └── ...
│   │
│   └── auth/
│       ├── auth.typedefs.graphql
│       └── auth.resolvers.ts
│
├── context.ts            # визначення Context типу
├── server.ts             # Apollo/Yoga сервер
└── generated/
    └── graphql.ts        # @graphql-codegen output
```

**`modules/user/user.resolvers.ts`:**
```typescript
import { Resolvers } from '../../generated/graphql';

export const userResolvers: Resolvers = {
  Query: {
    user: (_, { id }, { loaders }) => loaders.users.load(id),
    users: (_, args, { services }) => services.user.findAll(args),
  },
  User: {
    posts: (user, _, { loaders }) => loaders.postsByUser.load(user.id),
  },
  Mutation: {
    createUser: (_, { input }, { services }) => services.user.create(input),
  },
};
```

**`schema/index.ts`:**
```typescript
import { mergeTypeDefs, mergeResolvers } from '@graphql-tools/merge';
import { loadFilesSync } from '@graphql-tools/load-files';

const typeDefs = mergeTypeDefs(loadFilesSync('src/**/*.graphql'));
const resolvers = mergeResolvers(loadFilesSync('src/**/*.resolvers.ts'));

export const schema = makeExecutableSchema({ typeDefs, resolvers });
```

</details>

---

### 95. Що таке Nullability та `@semanticNonNull` у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**Проблема nullable за замовчуванням:**
GraphQL spec каже, що поля nullable за замовчуванням — це безпечно (resolver може кинути помилку). Але це змушує клієнт скрізь перевіряти на null.

**`@semanticNonNull`** (Meta's Relay, experimental) — поле ніколи не буде null **якщо немає помилок**:

```graphql
# Пропозиція у GraphQL WG
directive @semanticNonNull(levels: [Int] = [0]) on FIELD_DEFINITION

type User {
  id: ID!
  # Null лише якщо є помилка, але не як нормальне значення
  name: String @semanticNonNull
  posts: [Post] @semanticNonNull
}
```

**Практичне рішення зараз — `@catch` і Relay:**
```javascript
// Relay compiler + @throwOnFieldError
// Клієнт отримує throw при null у non-null полі
```

**Strict Nullability у Apollo Client (experimental):**
```typescript
// Відключаємо nullable типи де впевнені
const client = new ApolloClient({
  defaultOptions: {
    watchQuery: { errorPolicy: 'all' },
  },
});
```

**Рекомендація зараз:** використовуйте `!` скрізь де можна, але не там де дані дійсно можуть бути відсутні. Null propagation — фіча, а не бага.

</details>

---

### 96. Як реалізувати GraphQL у Serverless/Edge середовищах?

<details>
<summary>🔮 Відповідь</summary>

GraphQL Yoga — найкраще рішення для serverless через Web API сумісність:

```typescript
// Vercel (pages/api/graphql.ts)
import { createYoga, createSchema } from 'graphql-yoga';

const yoga = createYoga({
  schema: createSchema({ typeDefs, resolvers }),
  graphqlEndpoint: '/api/graphql',
});

export default yoga;

// Cloudflare Workers
export default {
  fetch: yoga.fetch,
};

// AWS Lambda
export const handler = yoga.handleRequest;
```

**Виклики serverless GraphQL:**

**1. Cold starts** — lazy ініціалізація:
```typescript
let schema: GraphQLSchema | null = null;

const getSchema = () => {
  if (!schema) schema = buildSchema(/* ... */);
  return schema;
};
```

**2. Підключення до БД:**
```typescript
// Serverless DB: Neon, PlanetScale, Turso (HTTP-based)
import { neon } from '@neondatabase/serverless';

const sql = neon(process.env.DATABASE_URL!);
// Або connection pooling через PgBouncer
```

**3. DataLoader за запит (не за сервер):**
```typescript
context: () => ({
  // Новий DataLoader для кожного invocation
  loaders: { users: new DataLoader(batchUsers) },
})
```

**4. Subscriptions** — складні у serverless (stateless). Альтернативи: SSE з edge streaming, або managed service.

</details>

---

### 97. Що таке Trusted Documents (замість Persisted Queries)?

<details>
<summary>🔮 Відповідь</summary>

**Trusted Documents** — еволюція persisted queries. Замість динамічного кешу, на стороні сервера заздалегідь розгорнутий **дозволений список** документів.

```javascript
// Генерація під час build (graphql-codegen)
// codegen.yml
generates:
  persisted-documents.json:
    plugins:
      - persisted-operations

// Результат: persisted-documents.json
{
  "abc123sha": "query GetUser($id: ID!) { user(id: $id) { name } }",
  "def456sha": "mutation CreatePost($input: CreatePostInput!) { ... }"
}
```

**Сервер завантажує цей файл:**
```javascript
import { usePersistedOperations } from '@graphql-yoga/plugin-persisted-operations';
import persistedDocuments from './persisted-documents.json';

const yoga = createYoga({
  plugins: [
    usePersistedOperations({
      getPersistedOperation: (sha256Hash) => persistedDocuments[sha256Hash],
      // Відхиляти нерозпізнані запити (prod mode)
      allowArbitraryOperations: process.env.NODE_ENV !== 'production',
    }),
  ],
});
```

**Клієнт надсилає лише хеш:**
```javascript
// Автоматично з @graphql-codegen/client-preset
const { data } = useQuery(GetUserDocument);
// Надсилає: { "documentId": "abc123sha", "variables": { "id": "1" } }
```

**Переваги над APQ:**
- Немає мережі туди-назад для реєстрації
- Абсолютна безпека — тільки відомі запити
- Розгорнутий разом з кодом

</details>

---

### 98. Як провести performance profiling GraphQL запитів?

<details>
<summary>🔮 Відповідь</summary>

**Комплексний profiling:**

**1. Apollo Tracing (вбудований):**
```javascript
// Застарілий спосіб, але показує час кожного resolver
const server = new ApolloServer({
  plugins: [ApolloServerPluginInlineTrace()],
});
// Відповідь містить extensions.tracing з деталями
```

**2. OpenTelemetry + Jaeger/Zipkin:**
```javascript
import { useOpenTelemetry } from '@envelop/opentelemetry';

plugins: [
  useOpenTelemetry({
    resolvers: true,    // span для кожного resolver
    variables: false,   // не логувати змінні (sensitive data)
  }),
]
```

**3. Власний плагін профайлінгу:**
```javascript
const profilingPlugin = {
  async requestDidStart({ request }) {
    const resolverTimings = new Map();

    return {
      executionDidStart() {
        return {
          willResolveField({ info }) {
            const start = Date.now();
            return () => {
              const duration = Date.now() - start;
              const key = `${info.parentType}.${info.fieldName}`;
              if (!resolverTimings.has(key)) resolverTimings.set(key, []);
              resolverTimings.get(key).push(duration);
            };
          },
        };
      },

      async willSendResponse({ response }) {
        // Додаємо profiling у extensions
        const slow = [...resolverTimings.entries()]
          .filter(([, times]) => Math.max(...times) > 50)
          .map(([key, times]) => ({ key, max: Math.max(...times), count: times.length }));

        if (slow.length) {
          console.warn('Slow resolvers:', slow);
        }
      },
    };
  },
};
```

**4. Query Analysis (статичний аналіз):**
```javascript
// Аналіз складності до виконання
import { getComplexity, simpleEstimator } from 'graphql-query-complexity';
const complexity = getComplexity({ schema, query: document, estimators: [simpleEstimator()] });
```

</details>

---

### 99. Що таке `@oneOf` input та Polymorphic Inputs у GraphQL?

<details>
<summary>🔮 Відповідь</summary>

**`@oneOf`** — це RFC (прийнятий у GraphQL spec 2023), що дозволяє **поліморфні input** типи. Один з полів має бути присутній, всі інші — null.

```graphql
# Без @oneOf (проблема — клієнт може передати кілька полів)
input FindUserInput {
  id: ID
  email: String
  username: String
}

# З @oneOf (суворо одне поле)
input FindUserInput @oneOf {
  id: ID
  email: String
  username: String
}

type Query {
  findUser(input: FindUserInput!): User
}
```

```graphql
# Валідні запити:
query { findUser(input: { id: "1" }) { name } }
query { findUser(input: { email: "ivan@example.com" }) { name } }

# Невалідні:
query { findUser(input: { id: "1", email: "..." }) { name } }  # ❌ два поля
query { findUser(input: {}) { name } }  # ❌ жодного поля
```

```javascript
// Сервер (потрібна підтримка)
const resolvers = {
  Query: {
    findUser: (_, { input }) => {
      if (input.id) return db.users.findById(input.id);
      if (input.email) return db.users.findByEmail(input.email);
      if (input.username) return db.users.findByUsername(input.username);
    },
  },
};
```

До `@oneOf` доводилось перевіряти самостійно та кидати помилку.

</details>

---

### 100. Що таке майбутнє GraphQL (GraphQL Composite Schemas, CCN, Hot Chocolate)?

<details>
<summary>🔮 Відповідь</summary>

**Поточні RFC та напрямки розвитку:**

**1. GraphQL Composite Schemas (Working Group)**
Нова специфікація для composed GraphQL APIs — спроба стандартизувати те, що зараз робить Apollo Federation і Schema Stitching:
```graphql
# Майбутній стандарт (ще в розробці)
type User
  @source(subgraph: "users", name: "User")
  @key(fields: "id")
{
  id: ID!
  name: String! @source(subgraph: "users")
  orders: [Order!]! @source(subgraph: "orders")
}
```

**2. Client Controlled Nullability (CCN)**
Клієнт може overrideнути nullability поля:
```graphql
query {
  user(id: "1") {
    name!   # клієнт каже: це поле non-null для мене
    email   # nullable
  }
}
```

**3. Fragment Arguments (RFC)**
```graphql
fragment UserCard($showEmail: Boolean!) on User {
  name
  email @include(if: $showEmail)
}
```

**4. Hot Chocolate (ChilliCream)**
Альтернативний GraphQL сервер для .NET, що впроваджує нові ідеї:
- Fusion (власна реалізація composite schema)
- Operation Complexity Analysis
- Green Donut (аналог DataLoader)

**5. Grafbase, StepZen, Inigo**
Managed GraphQL платформи з вбудованим caching, auth, rate limiting.

Ключова тенденція: **стандартизація** того, що зараз є vendor-specific (Federation), та **краща типізація клієнту** (CCN, @oneOf).

</details>

---

## Корисні ресурси

| Ресурс | Посилання |
|--------|-----------|
| GraphQL Spec | graphql.github.io/graphql-spec |
| Apollo Docs | apollographql.com/docs |
| The Guild | the-guild.dev |
| GraphQL WG | github.com/graphql/graphql-wg |
| Awesome GraphQL | github.com/chentsulin/awesome-graphql |

---

*100 питань та відповідей по GraphQL — від основ до production-ready архітектур.*
