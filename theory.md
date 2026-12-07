# ARQUITECTURA DE CARPETAS (CLEAN ARCHITECTURE)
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


# DEPENDENCIAS
```
dependencies:
  flutter:
    sdk: flutter

  # ORM reactivo para SQLite en Dart/Flutter
  drift: ^2.35.4

  # Facilita abrir la base de datos Drift en Flutter (incluyendo Android)
  drift_flutter: ^0.3.1

  # Obtiene directorios de la app en Android (como el directorio de documentos)
  path_provider: ^2.1.6

  # Une rutas de archivos de forma segura
  path: ^1.9.1

  # Manejo de estado e inyección de dependencias en el árbol de widgets
  provider: ^6.1.5+1

  cupertino_icons: ^1.0.8
```

```
dev_dependencies:
  flutter_test:
    sdk: flutter

  # Generador de código de Drift (tablas, queries y Companions)
  drift_dev: ^2.35.3

  # Ejecuta los generadores de código en desarrollo
  build_runner: ^2.15.1

  flutter_lints: ^4.0.0
```

