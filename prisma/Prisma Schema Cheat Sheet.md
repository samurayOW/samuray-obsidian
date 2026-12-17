> [!info] Purpose  
> A practical reference to the Prisma Schema Language (PSL), covering the functions, attributes, operators, types, and relationship definitions used in the `Samuray Media Hub` project.

## Table of Contents

- [[#1. Schema Configuration]]
- [[#2. Models and Fields]]
- [[#3. Scalar Types and Nullability]]
- [[#4. IDs and Default Values]]
- [[#5. Constraints and Uniqueness]]
- [[#6. Database Column and Table Mapping]]
- [[#7. Native Database Types]]
- [[#8. Relationships and Foreign Keys]]
- [[#9. Referential Actions]]
- [[#10. Indexes]]
- [[#11. Complete Examples]]
- [[#12. Important Notes]]

---

## 1. Schema Configuration

### `generator`

**Purpose:** Declares a code generator that Prisma uses to generate code, such as Prisma Client.

**Syntax:**

```
generator <name> {
  provider = "<provider>"
}
```

**Example:**

```
generator client {
  provider = "prisma-client-js"
}
```

- `client` — the generator's name.
    
- `provider` — identifies the generator implementation.
    
- `prisma-client-js` — generates Prisma Client for JavaScript and TypeScript projects.
    

### `datasource`

**Purpose:** Configures the database provider and connection information.

**Syntax:**

```
datasource <name> {
  provider = "<database_provider>"
  url      = env("DATABASE_URL")
}
```

**Example:**

```
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

- `db` — the datasource's name.
    
- `provider` — identifies the database engine.
    
- `url` — specifies the database connection URL.
    

### `provider`

**Purpose:** Specifies which implementation Prisma should use.

The meaning depends on its context.

```
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

In the generator, it selects the code generator. In the datasource, it selects PostgreSQL as the database provider.

### `env()`

**Purpose:** Reads a value from an environment variable for Prisma configuration.

**Syntax:**

```
env("VARIABLE_NAME")
```

**Example:**

```
url = env("DATABASE_URL")
```

The corresponding environment variable might be defined in `server/.env`:

```
DATABASE_URL="postgresql://username:password@localhost:5432/samuray_media_hub"
```

> [!warning] Security  
> Never commit real database credentials to Git. Keep `.env` out of version control and provide a sanitized `.env.example` instead.

---

## 2. Models and Fields

### `model`

**Purpose:** Defines a data model that Prisma maps to a database table.

**Syntax:**

```
model ModelName {
  fieldName FieldType

  @@map("table_name")
}
```

**Example:**

```
model User {
  id    String @id @default(uuid()) @db.Uuid
  email String @unique @db.VarChar(255)

  @@map("users")
}
```

This defines a Prisma model named `User` mapped to the PostgreSQL table `users`.

### Field declaration

A typical field consists of a name, a type, and optional attributes.

```
fieldName Type @attribute
```

For example:

```
email String @unique @db.VarChar(255)
```

Here:

- `email` — Prisma field name.
    
- `String` — Prisma scalar type.
    
- `@unique` — field-level uniqueness constraint.
    
- `@db.VarChar(255)` — PostgreSQL column type.
    

### Scalar types

Scalar types represent individual values stored in a database column.

|Prisma type|Typical PostgreSQL type|Example|
|---|---|---|
|`String`|`TEXT` or `VARCHAR`|`title String`|
|`Int`|`INTEGER`|`rating Int`|
|`Boolean`|`BOOLEAN`|`emailVerified Boolean`|
|`DateTime`|`TIMESTAMP` or `TIMESTAMPTZ`|`createdAt DateTime`|
|`BigInt`|`BIGINT`|`views BigInt`|
|`Float`|`DOUBLE PRECISION`|`score Float`|
|`Decimal`|`DECIMAL`|`price Decimal`|
|`Json`|`JSONB`|`metadata Json`|
|`Bytes`|`BYTEA`|`content Bytes`|

> [!note]  
> The exact database type depends on the provider and any native type attribute such as `@db.VarChar(255)` or `@db.Timestamptz(6)`.

### Optional fields: `?`

**Purpose:** Marks a field as optional, allowing `null` in the database.

**Syntax:**

```
fieldName Type?
```

**Example:**

```
verificationCodeHash String? @map("verification_code_hash")
```

A user can have a `null` verification code hash when no verification code is stored.

Compare:

```
title       String
description String?
```

- `title` is required.
    
- `description` is optional and nullable.
    

### List fields: `[]`

**Purpose:** Defines a list of values or a relation to multiple records.

**Syntax:**

```
fieldName RelatedModel[]
```

**Example:**

```
model Media {
  id     String  @id @default(uuid()) @db.Uuid
  genres Genre[]
}
```

`genres` is a relation field representing multiple related `Genre` records.

> [!important]  
> `Genre[]` is not a PostgreSQL array column. In this example, it represents a Prisma relation. A list of scalar values, such as `String[]`, has different database semantics and depends on the database provider.

---

## 3. IDs and Default Values

### `@id`

**Purpose:** Marks a field as the primary key of a model.

**Syntax:**

```
fieldName Type @id
```

**Example:**

```
id String @id @default(uuid()) @db.Uuid
```

The `id` field is the model's primary key, with UUID values as its default.

### `@@id`

**Purpose:** Defines a composite primary key consisting of multiple fields.

**Syntax:**

```
@@id([field1, field2])
```

**Example:**

```
model MediaGenre {
  mediaId String @db.Uuid @map("media_id")
  genreId String @db.Uuid @map("genre_id")

  @@id([mediaId, genreId])
  @@map("media_genres")
}
```

The combination of `mediaId` and `genreId` uniquely identifies a row.

This is useful for junction tables that connect two entities in a many-to-many relationship.

### `@default()`

**Purpose:** Defines a default value for a field.

**Syntax:**

```
fieldName Type @default(expression)
```

**Examples:**

```
id        String   @id @default(uuid()) @db.Uuid
createdAt DateTime @default(now())
```

The expression can be a Prisma-supported function, a literal value, or another supported default expression.

### `uuid()`

**Purpose:** Generates a UUID value on the Prisma side when a default is needed.

**Example:**

```
id String @id @default(uuid()) @db.Uuid
```

- `uuid()` — generates the UUID.
    
- `@default()` — declares when that generated value is used.
    
- `@db.Uuid` — maps the field to PostgreSQL's native `UUID` type.
    

### `now()`

**Purpose:** Supplies the current date and time as a default value for a `DateTime` field.

**Example:**

```
createdAt DateTime @default(now()) @db.Timestamptz(6)
```

This initializes `createdAt` when a record is created without an explicit value.

### `@updatedAt`

**Purpose:** Automatically updates a `DateTime` field whenever Prisma Client updates the record.

**Example:**

```
updatedAt DateTime @updatedAt @map("updated_at") @db.Timestamptz(6)
```

You can also define an initial default:

```
updatedAt DateTime @default(now()) @updatedAt @map("updated_at") @db.Timestamptz(6)
```

- `@default(now())` — provides an initial value.
    
- `@updatedAt` — updates the value when Prisma Client performs an update.
    

> [!warning] Important distinction  
> `@updatedAt` is handled by Prisma ORM. It does not, by itself, create a PostgreSQL trigger that updates the column for arbitrary SQL updates made outside Prisma.

---

## 4. Constraints and Uniqueness

### `@unique`

**Purpose:** Enforces uniqueness for a single field.

**Syntax:**

```
fieldName Type @unique
```

**Example:**

```
email String @unique @db.VarChar(255)
```

Two users cannot have the same email address, assuming the database constraint is created and enforced.

### `@@unique`

**Purpose:** Enforces uniqueness across a combination of fields.

**Syntax:**

```
@@unique([field1, field2])
```

**Example:**

```
model PersonalMediaState {
  id      String @id @default(uuid()) @db.Uuid
  userId  String @db.Uuid @map("user_id")
  mediaId String @db.Uuid @map("media_id")

  @@unique([userId, mediaId])
  @@map("personal_media_states")
}
```

The same user cannot have two records for the same media item.

However, different users can have records for that same item.

**When to use which?**

|Attribute|Purpose|
|---|---|
|`@unique`|One field must be unique|
|`@@unique`|A combination of fields must be unique|
|`@id`|One field is the primary key|
|`@@id`|A combination of fields is the primary key|

---

## 5. Database Column and Table Mapping

### `@map()`

**Purpose:** Maps a Prisma field name to a different database column name.

**Syntax:**

```
fieldName Type @map("database_column")
```

**Example:**

```
passwordHash String @map("password_hash")
```

Prisma Client uses camelCase:

```
const user = await prisma.user.create({
  data: {
    email: "user@example.com",
    passwordHash: "hashed-password",
  },
});
```

The database column is named `password_hash`.

This allows the application to use camelCase while the database uses snake_case.

### `@@map()`

**Purpose:** Maps a Prisma model to a different database table name.

**Syntax:**

```
@@map("database_table")
```

**Example:**

```
model User {
  id    String @id @default(uuid()) @db.Uuid
  email String @unique

  @@map("users")
}
```

- Prisma model: `User`
    
- Prisma Client delegate: `prisma.user`
    
- PostgreSQL table: `users`
    

### Combined mapping example

```
model MediaType {
  id        String   @id @default(uuid()) @db.Uuid
  createdAt DateTime @default(now()) @map("created_at") @db.Timestamptz(6)

  @@map("media_types")
}
```

The application accesses `createdAt`, but PostgreSQL stores it in the `created_at` column of `media_types`.

---

## 6. Native Database Types

### `@db.<NativeType>`

**Purpose:** Specifies a native column type for the database provider.

**Syntax:**

```
fieldName PrismaType @db.NativeType
```

Common PostgreSQL examples:

|Prisma native attribute|PostgreSQL type|Typical use|
|---|---|---|
|`@db.Uuid`|`UUID`|Entity identifiers|
|`@db.VarChar(255)`|`VARCHAR(255)`|Email addresses|
|`@db.VarChar(100)`|`VARCHAR(100)`|Names and titles|
|`@db.VarChar(50)`|`VARCHAR(50)`|Short labels|
|`@db.Text`|`TEXT`|Longer text|
|`@db.Timestamptz(6)`|`TIMESTAMPTZ(6)`|Timestamps with time zone|
|`@db.SmallInt`|`SMALLINT`|Small integer values|

**Examples:**

```
id    String @id @default(uuid()) @db.Uuid
email String @unique @db.VarChar(255)
title String @db.VarChar(100)
```

For a timestamp:

```
createdAt DateTime @default(now()) @db.Timestamptz(6)
```

For a small integer:

```
rating Int @db.SmallInt
```

> [!tip] Why native types matter  
> Native type annotations make database column types explicit. They are especially useful when controlling string lengths, UUID storage, timestamp precision, or compatibility with an existing PostgreSQL schema.

---

## 7. Relationships and Foreign Keys

### `@relation()`

**Purpose:** Defines a relation between Prisma models and specifies how the relationship uses foreign key fields.

**Syntax:**

```
relationField RelatedModel @relation(
  fields: [foreignKeyField],
  references: [referencedField],
  onDelete: ReferentialAction
)
```

**Example:**

```
model Media {
  id          String    @id @default(uuid()) @db.Uuid
  mediaTypeId String    @map("media_type_id") @db.Uuid
  mediaType   MediaType @relation(
    fields: [mediaTypeId],
    references: [id],
    onDelete: Restrict
  )

  @@map("media")
}
```

Here:

- `mediaTypeId` — scalar field storing the foreign key.
    
- `mediaType` — Prisma relation field used to navigate to the related record.
    
- `fields: [mediaTypeId]` — identifies the local foreign key field.
    
- `references: [id]` — identifies the referenced field in `MediaType`.
    
- `onDelete: Restrict` — prevents deletion of a referenced media type while dependent media records exist.
    

### Explicit foreign key field pattern

A common Prisma pattern is to define both a scalar foreign key and a relation field.

```
mediaTypeId String    @map("media_type_id") @db.Uuid
mediaType   MediaType @relation(
  fields: [mediaTypeId],
  references: [id],
  onDelete: Restrict
)
```

The scalar field is useful when filtering or assigning a foreign key. The relation field is useful when reading related records.

For example:

```
const media = await prisma.media.findMany({
  where: {
    mediaTypeId: someMediaTypeId,
  },
  include: {
    mediaType: true,
  },
});
```

### Opposite relation fields

Prisma relations commonly require fields on both related models.

```
model MediaType {
  id    String  @id @default(uuid()) @db.Uuid
  media Media[]

  @@map("media_types")
}

model Media {
  id          String    @id @default(uuid()) @db.Uuid
  mediaTypeId String    @map("media_type_id") @db.Uuid
  mediaType   MediaType @relation(fields: [mediaTypeId], references: [id])

  @@map("media")
}
```

`MediaType.media` represents the collection of related media items. It is a relation field, not an additional column in `media_types`.

### Many-to-many relationships through a junction table

For `Samuray Media Hub`, a media item can have multiple genres, and a genre can belong to multiple media items.

A junction model represents that relationship:

```
model MediaGenre {
  mediaId String @map("media_id") @db.Uuid
  genreId String @map("genre_id") @db.Uuid

  media Media @relation(fields: [mediaId], references: [id], onDelete: Cascade)
  genre Genre @relation(fields: [genreId], references: [id], onDelete: Cascade)

  @@id([mediaId, genreId])
  @@map("media_genres")
}
```

The composite primary key prevents the same genre from being assigned to the same media item more than once.

The referenced `Media` and `Genre` models must define their opposite relation fields as well.

---

## 8. Referential Actions

### `onDelete`

**Purpose:** Defines what happens to dependent records when a referenced record is deleted.

**Syntax:**

```
@relation(
  fields: [foreignKeyField],
  references: [referencedField],
  onDelete: Action
)
```

Common actions:

|Action|Behavior|
|---|---|
|`Cascade`|Deletes dependent records|
|`Restrict`|Prevents deletion while dependent records exist|
|`SetNull`|Sets the foreign key to `NULL`|
|`NoAction`|Leaves enforcement to the database's referential constraint behavior|
|`SetDefault`|Sets the foreign key to its configured default, if supported|

**Examples:**

```
user User @relation(
  fields: [userId],
  references: [id],
  onDelete: Cascade
)
```

Deleting a user deletes the dependent record.

```
mediaType MediaType @relation(
  fields: [mediaTypeId],
  references: [id],
  onDelete: Restrict
)
```

Deleting a media type is prevented while dependent media records exist.

> [!warning] Nullable foreign keys  
> `SetNull` generally requires the foreign key field to be optional. Referential actions must also be compatible with the database provider and the actual schema.

---

## 9. Indexes

### `@@index()`

**Purpose:** Creates an index on one or more fields to help the database execute queries efficiently.

**Syntax:**

```
@@index([field1])
@@index([field1, field2])
```

**Example:**

```
model Media {
  id          String @id @default(uuid()) @db.Uuid
  mediaTypeId String @db.Uuid @map("media_type_id")

  @@index([mediaTypeId])
  @@map("media")
}
```

This index can help queries that filter or join media records by `mediaTypeId`.

### Compound indexes

A compound index contains multiple fields.

```
model Media {
  id          String @id @default(uuid()) @db.Uuid
  mediaTypeId String @db.Uuid @map("media_type_id")
  title       String @db.VarChar(255)

  @@index([mediaTypeId, title])
  @@map("media")
}
```

A compound index can be useful for queries that filter by `mediaTypeId` and then by `title`.

### Multiple index declarations

A model can define several indexes for different query patterns.

```
model PersonalMediaState {
  id      String @id @default(uuid()) @db.Uuid
  userId  String @db.Uuid @map("user_id")
  mediaId String @db.Uuid @map("media_id")

  @@unique([userId, mediaId])
  @@index([userId])
  @@map("personal_media_states")
}
```

The unique constraint creates an index in PostgreSQL as part of enforcing uniqueness. The separate index on `userId` may be useful for queries that retrieve all personal media states for one user.

> [!tip] Index design  
> Indexes improve some reads but consume storage and can add overhead to inserts, updates, and deletes. Add them based on expected query patterns rather than indexing every field.

---

## 10. Complete Examples

### Example 1: User model

```
model User {
  id                       String    @id @default(uuid()) @db.Uuid
  email                    String    @unique @db.VarChar(255)
  passwordHash             String    @map("password_hash") @db.VarChar(255)
  emailVerified            Boolean   @default(false) @map("email_verified")
  verificationCodeHash     String?   @map("verification_code_hash") @db.VarChar(255)
  verificationCodeExpiresAt DateTime? @map("verification_code_expires_at") @db.Timestamptz(6)
  createdAt                DateTime  @default(now()) @map("created_at") @db.Timestamptz(6)
  updatedAt                DateTime  @default(now()) @updatedAt @map("updated_at") @db.Timestamptz(6)

  @@map("users")
}
```

This example combines:

- `@id` — primary key.
    
- `@default(uuid())` — generated identifier.
    
- `@unique` — unique email address.
    
- `?` — nullable verification fields.
    
- `@default(false)` — initial email verification state.
    
- `@default(now())` — creation timestamp.
    
- `@updatedAt` — automatic update timestamp through Prisma Client.
    
- `@map()` — snake_case column names.
    
- `@@map()` — table name mapping.
    
- `@db.VarChar()` and `@db.Timestamptz()` — PostgreSQL native types.
    

### Example 2: Media and MediaType

```
model MediaType {
  id    String  @id @default(uuid()) @db.Uuid
  name  String  @unique @db.VarChar(100)
  media Media[]

  @@map("media_types")
}

model Media {
  id          String    @id @default(uuid()) @db.Uuid
  mediaTypeId String    @map("media_type_id") @db.Uuid
  title       String    @db.VarChar(255)
  createdAt   DateTime  @default(now()) @map("created_at") @db.Timestamptz(6)

  mediaType MediaType @relation(
    fields: [mediaTypeId],
    references: [id],
    onDelete: Restrict
  )

  @@index([mediaTypeId])
  @@map("media")
}
```

This example demonstrates:

- A one-to-many relationship between `MediaType` and `Media`.
    
- An explicit foreign key.
    
- A relation field on each model.
    
- A referential action.
    
- An index on the foreign key.
    

### Example 3: Composite primary key

```
model MediaGenre {
  mediaId String @map("media_id") @db.Uuid
  genreId String @map("genre_id") @db.Uuid

  @@id([mediaId, genreId])
  @@map("media_genres")
}
```

The pair `(mediaId, genreId)` forms the primary key, so duplicate pairs are not allowed.

In a complete schema, both fields would also have their corresponding `@relation()` definitions.

---

## 11. Important Notes

### Naming conventions

Use camelCase for Prisma fields and snake_case for PostgreSQL columns when following this project's naming convention.

```
createdAt DateTime @map("created_at")
```

### Schema declarations versus database changes

Prisma schema declarations describe the desired data model. They do not automatically mean the corresponding database tables and constraints have already been created.

Database changes are applied through a workflow such as Prisma Migrate.

### Prisma Client behavior

Prisma Client uses model names and Prisma field names rather than mapped table and column names.

```
await prisma.user.findUnique({
  where: {
    email: "user@example.com",
  },
});
```

The code uses `user` and `email`, even if the database uses `users` and `email`.

### `@updatedAt` versus `@default(now())`

These attributes serve different purposes:

- `@default(now())` supplies an initial value.
    
- `@updatedAt` updates the field when Prisma Client updates a record.
    

They can be used together.

### `@id` versus `@@id`

- `@id` defines a primary key on a single field.
    
- `@@id` defines a composite primary key on multiple fields.
    

### `@unique` versus `@@unique`

- `@unique` enforces uniqueness on one field.
    
- `@@unique` enforces uniqueness across a combination of fields.
    

### Relations versus foreign key fields

A scalar field such as `mediaTypeId` stores the foreign key value. A relation field such as `mediaType` allows Prisma Client to navigate the relationship.

### `generator` and `datasource`

These are top-level configuration blocks, not model attributes. They configure code generation and database connectivity, respectively.

---

## 12. Quick Reference

|Syntax|Meaning|
|---|---|
|`generator`|Configures code generation|
|`datasource`|Configures database connectivity|
|`provider`|Selects a generator or database provider|
|`env("NAME")`|Reads an environment variable|
|`model`|Declares a Prisma model|
|`String`, `Int`, `Boolean`, `DateTime`|Scalar types|
|`?`|Makes a field optional and nullable|
|`[]`|Declares a list or multi-record relation|
|`@id`|Single-field primary key|
|`@@id([...])`|Composite primary key|
|`@default(...)`|Defines a default value|
|`uuid()`|Generates a UUID|
|`now()`|Supplies the current timestamp|
|`@updatedAt`|Automatically updates a timestamp through Prisma Client|
|`@unique`|Single-field uniqueness|
|`@@unique([...])`|Compound uniqueness|
|`@map("...")`|Maps a field to a database column|
|`@@map("...")`|Maps a model to a database table|
|`@db.Uuid`|PostgreSQL UUID type|
|`@db.VarChar(n)`|PostgreSQL variable-length string|
|`@db.Text`|PostgreSQL text type|
|`@db.Timestamptz(n)`|PostgreSQL timestamp with time zone|
|`@db.SmallInt`|PostgreSQL small integer|
|`@relation(...)`|Defines relation metadata|
|`onDelete: Cascade`|Deletes dependent records|
|`onDelete: Restrict`|Prevents deletion when dependent records exist|
|`@@index([...])`|Defines an index|

---

## Related Resources

- [Prisma Schema Reference](https://www.prisma.io/docs/orm/reference/prisma-schema-reference)
    
- [Models](https://www.prisma.io/docs/orm/prisma-schema/data-model/models)
    
- [Database mapping](https://www.prisma.io/docs/orm/prisma-schema/data-model/database-mapping)
    
- [Relations](https://www.prisma.io/docs/orm/prisma-schema/data-model/relations)
    
- [Indexes](https://www.prisma.io/docs/orm/prisma-schema/data-model/indexes)
    
- [Prisma Migrate](https://www.prisma.io/docs/orm/prisma-migrate)
    

> [!summary] Key takeaway  
> Prisma Schema Language defines how application models, fields, constraints, relations, and database types fit together. Understanding these building blocks makes it easier to review schema changes, design relational data models, and maintain the `Samuray Media Hub` database.