# ARQUITECTURA DE CARPETAS (CLEAN ARCHITECTURE)
```
lib/
├── main.dart
│
├── domain/
│   ├── entities/
│   │   └── product_entity.dart
│   └── repositories/
│       └── product_repository.dart
│
├── data/
│   ├── models/
│   │   └── product_dto.dart
│   ├── datasources/
│   │   ├── remote/
│   │   │   └── product_remote_datasource.dart
│   │   └── local/
│   │       ├── app_database.dart
│   │       └── app_database.g.dart        <-- Generado con build_runner
│   └── repositories/
│       └── product_repository_impl.dart
│
└── presentation/
    ├── providers/
    │   └── product_provider.dart
    ├── pages/
    │   ├── product_list_page.dart
    │   └── product_detail_page.dart
    └── widgets/
        ├── product_card.dart
        └── category_filter_bar.dart

```

# ARQUITECTURA DE CARPETAS SIMPLIFICADAS
```
lib/
├── models/
│   └── movie.dart              # Modelo de datos (fromJson / campos de la película)
├── UI/
│   ├── movie_list.dart         # Listado con ListView.builder, scroll/carga y botón de favorito
│   └── movie_detail.dart       # Vista de detalle de la película seleccionada
├── utils/
│   ├── database.dart           # Tabla con Drift + operaciones CRUD + part 'database.g.dart'
│   ├── database.g.dart         # Generado automáticamente con build_runner
│   └── http_helper.dart        # Peticiones HTTP a la API de películas
└── main.dart                 # Punto de entrada, tema y arranque de la app
```
```
Orden de construcción paso a paso
lib/models/movie.dart $\leftarrow$ empezamos aquí
lib/utils/http_helper.dart
lib/utils/database.dart (y generamos database.g.dart con build_runner)
lib/UI/movie_list.dart y lib/UI/movie_detail.dart
lib/main.dart


En lo que es lib/UI/movie_list.dart y lib/UI/movie_detail.dart Esta pantalla es donde finalmente
se unen HttpHelper (para traer las próximas películas desde la API)
y AppDatabase (para consultar/guardar/quitar favoritos en Drift y ver o alternar el estado de cada película).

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

# Domain

* entities (ProductEntity): Define qué campos tiene el objeto que tu app va a manejar (id, title, price, description, category, image, ratingRate, ratingCount, isFavorite), sin importar si luego viene de una API o de Drift.

* repositories (ProductRepository): Define la interfaz/contrato con los nombres de las operaciones (CRUD, filtros como categoría, sincronización), sus parámetros y tipos de retorno (Future / Stream), sin lógica interna.

* Regla clave: domain es el núcleo; no importa http, drift ni widgets de Flutter, y fija el estándar para que las demás capas se adapten después.

# Data
models -> datasources(remote -> app_database) -> repositories

# Instancia de DB
FavoriteList y MovieDetail NO crean una instancia nueva: ambos tienen final AppDatabase db; 

en su widget y required this.db en su 

constructor. Eso significa que reciben la base de datos ya creada desde afuera (widget.db).

# Control of erros in DB

El delete me ayuda a que si hubo una creacion anterior o se haya roto, elimine la version anterior y me genera uno nuevo 

```
dart run build_runner build --delete-conflicting-outputs
```

# Others:
* Así que sí: domain fija el estándar de cómo se llaman las cosas, data mete la lógica con @override y presentation solo consume ese estándar.
* Future = one asynchronous result
* Stream = many asynchronous results over time

Una analogía rápida:

Future → pedir una pizza: la recibes una sola vez.

Stream → suscribirte a un canal de noticias: recibes múltiples actualizaciones continuamente.


* Un constructor normal construye el objeto directamente.

* Un constructor factory ejecuta lógica y decide qué objeto devolver.

* Cuando esta anidad un JSON
```
json
├── id
├── title
└── rating
    ├── rate
    └── count
por ende
json['rating']
devuelve:
{
  "rate": 4.8,
  "count": 120
}
que es otro mapa (Map).
```

* Se vera mucho en las conversiones de Json
```
String
bool
List
Map<String, dynamic>

(json['id'] as num).toInt()

(json['price'] as num).toDouble()

tambien como hay un required se usara el ?? a parte del variable? que puede aceptar o no null
```

* Conversion de las tablas cuadno se usa DRIFt donde se pasa de Movies a movies 

```
Ese movies (en minúscula) que aparece en database.g.dart es un getter generado automáticamente por Drift
que representa a la tabla movies en la base de datos
para que puedas consultarla, insertar en ella o borrar filas de ella.

Future<List<Movie>> getListMovies() async {
    //select aqui le dice consultar los regristos de la tabla movies
    //ese movies va en minuscula pq el .g lo crea
    // el select es equivalente a SELECT * FROM movies
    // se pone le .get para ejecutar la sonsulta y retornar los valores
    final rows = await select(movies).get();
    //map() de una lista (el que estás viendo)
    //Por cada elemento de la lista, ejecuta esta función y devuelve algo nuevo
    return rows.map(
          (row) => Movie(
            id: row.id,
            title: row.title,
            popularity: row.popularity,
            posterPath: row.posterPath,
            overview: row.overview,
            releaseDate: row.releaseDate,
            isFavorite: row.isFavorite,
          ),
//convierte el resultado de .map(...) en una List<Movie> real, que es lo que promete devolver getListMovies().
    ).toList();
  }
```


```
Mira un JSON real de respuesta de la API
Cuando consultes el endpoint que te den en el examen (en el navegador, Postman, Thunder Client o imprimiendo result.body),
fíjate en cómo vienen los campos:

Si el campo ya trae https://... completo, no necesitas concatenar ninguna URL base; lo usas directo.

Si solo trae una ruta como "/abc123.jpg" o "uploads/foto.png", busca en la documentación de esa API (o en el enunciado) cuál es su prefijo/base de imágenes, o fíjate si el profesor ya puso esa base en otro ejemplo.
```
