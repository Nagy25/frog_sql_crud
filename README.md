# frog_sql_crud

Reusable SQL connector, query args, query parsing, and CRUD helpers for Dart backends (with first-class Dart Frog support).

## Features

- MySQL connection wrapper with explicit runtime config (`SqlConnectionConfig`).
- Generic CRUD service (`DBService`) with table-level operations:
  - `fetch`, `fetchOne`, `insert`, `update`, `delete`, `exists`, `count`.
- Query args API:
  - Compatibility args: `WhereArg`, `RawWhereArg`, `OrderByArg`, `CountArg`, `PaginateArg`.
  - Safer bound args: `BoundWhereArg.eq`, `BoundWhereArg.like`, `BoundWhereArg.inList`, `BoundWhereArg.isNull`.
- Query parsing utilities for pagination/search/order/role.
- Dart Frog adapter: `RequestContext.buildQueryArgs`.
- `CrudApp<T>` base class for typed repository/app layers.

## Installation

```yaml
dependencies:
  frog_sql_crud: ^0.1.0
```

Then run:

```bash
dart pub get
```

## Quick Start

```dart
import 'package:frog_sql_crud/frog_sql_crud.dart';

final config = SqlConnectionConfig(
  host: '127.0.0.1',
  port: 3306,
  userName: 'root',
  password: '',
  databaseName: 'my_app',
);

final usersDb = DBService(
  tableName: 'users',
  connectionFactory: () => DatabaseConnection(config: config),
);

final users = await usersDb.fetch(
  args: [
    BoundWhereArg.eq('is_active', 1),
    OrderByArg(fieldName: 'id', descending: true),
    PaginateArg(limit: 20, page: 1),
  ],
);
```

## Full Example

A complete example is available at:

- `example/frog_sql_crud_example.dart`

Run it with:

```bash
dart run example/frog_sql_crud_example.dart
```

## Query Args

### Compatibility Args

- `WhereArg.eq(field, value)`
- `WhereArg.like(field, value)`
- `RawWhereArg(clause)`
- `OrderByArg(fieldName: 'created_at', descending: true)`
- `CountArg(count: 1)`
- `PaginateArg(limit: 20, page: 1)`

These are useful for migration from existing SQL code.

### Safer Bound Args

- `BoundWhereArg.eq(field, value)`
- `BoundWhereArg.like(field, value)`
- `BoundWhereArg.inList(field, values)`
- `BoundWhereArg.isNull(field)`

`BoundWhereArg` uses placeholders and bindings so `DBService` can execute prepared statements.

## Query Parameter Parsing

```dart
final result = <String, String>{
  'page': '1',
  'limit': '10',
  'order': 'desc',
  'order_by': 'created_at',
  'search': 'john',
  'role': 'admin',
}.toQueryParams();

if (result.error != null) {
  // handle invalid query
}

final params = result.params;
if (params != null) {
  final args = params.toQueryArgs();
  // append args to DB queries
}
```

## Dart Frog Integration

```dart
import 'package:dart_frog/dart_frog.dart';
import 'package:frog_sql_crud/frog_sql_crud.dart';

Future<Response> onRequest(RequestContext context) async {
  final args = context.buildQueryArgs;
  // args now includes bound where filters + optional pagination/sort
  return Response.json(body: {'args_count': args.length});
}
```

## Typed CRUD Base (`CrudApp<T>`)

```dart
class UserApp extends CrudApp<User> {
  UserApp(this._db);

  final DBService _db;

  @override
  DBService get db => _db;

  @override
  User fromJson(Map<String, dynamic> json) => User.fromJson(json);

  @override
  Map<String, dynamic> toJson(User model) => model.toJson();
}
```

## Notes

- `RawWhereArg` executes raw SQL fragments. Use it only for trusted/internal clauses.
- Prefer `BoundWhereArg` for user-provided data.
- The package is backend-oriented and does not require Flutter.
