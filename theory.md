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
  # this is how the file works in differents O.S
  path_provider: ^2.1.6

  # Une rutas de archivos de forma segura
  # this is how the file works in differents O.S
  path: ^1.9.1

  # Manejo de estado e inyección de dependencias en el árbol de widgets
  # Manage states and dependency injection
  provider: ^6.1.5+1

  # To use networking
  http: ^1.6.0
  # this is by default 
  cupertino_icons: ^1.0.8
```

```
dev_dependencies:
  flutter_test:
    sdk: flutter

  # Generador de código de Drift (tablas, queries y Companions)
  # Generate the code file automatically
  drift_dev: ^2.35.3

  # Ejecuta los generadores de código en desarrollo
  # this works with terminal
  build_runner: ^2.15.1

  # this is by default 
  flutter_lints: ^4.0.0
```

# Others:
* Así que sí: domain fija el estándar de cómo se llaman las cosas, data mete la lógica con @override y presentation solo consume ese estándar.
* Future = one asynchronous result
* Stream = many asynchronous results over time

Una analogía rápida:

Future → pedir una pizza: la recibes una sola vez.

Stream → suscribirte a un canal de noticias: recibes múltiples actualizaciones continuamente.

