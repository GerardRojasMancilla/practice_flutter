```
lib/
├── main.dart
├── domain/
│   ├── entities/
│   │   └── user_entity.dart
│   └── repositories/
│       └── user_repository.dart
├── data/
│   ├── datasources/
│   │   └── local/
│   │       ├── app_database.dart
│   │       └── app_database.g.dart   <-- Se generará luego con build_runner
│   ├── mappers/
│   │   └── user_mapper.dart
│   └── repositories/
│       └── user_repository_impl.dart
└── presentation/
    ├── navigation/
    │   └── app_routes.dart
    ├── providers/
    │   └── user_provider.dart
    └── pages/
        ├── home_page.dart
        ├── user_list_page.dart
        └── new_user_page.dart

```
