# Estrategias de Pruebas para la Creación de Tags

| Número | Descripción | Estrategia |
|--------|-------------|------------|
| 1 | Crear tag sin nombre | Pool de datos a priori |
| 2 | Crear tag con nombre | Pool de datos a priori |
| 3 | Crear tag con color aleatorio | Pool de datos semi-aleatorio |
| 4 | Crear tag con nombre aleatorio | Escenario aleatorio |
| 5 | Crear tag con random header | Pool de datos semi-aleatorio |
| 6 | Crear tag con random footer | Pool de datos semi-aleatorio |
| 7 | Crear tag con descripción de Facebook de 65 caracteres | Escenario aleatorio |
| 8 | Crear tag con título de Facebook de 100 caracteres | Escenario aleatorio |
| 9 | Crear tag con descripción aleatoria | Escenario aleatorio |
| 10 | Crear tag con una imagen | Pool de datos a priori |
| 11 | Editar tag quitar imagen | Escenario aleatorio |
| 12 | Editar tag quitar nombre y poner uno aleatorio | Escenario aleatorio |
| 13 | Editar tag quitar descripción | Escenario aleatorio |
| 14 | Crear tag con imagen en X | Escenario aleatorio |
| 15 | Crear tag con descripción en X de 126 caracteres | Pool de datos semi-aleatorio |
| 16 | Crear tag con descripción de Facebook de 500 a 1000 caracteres | Escenario aleatorio - Issue documentada |
| 17 | Crear tag con información aleatoria y no guardarlo | Escenario aleatorio |
| 18 | Crear tag con color que no es formato Hexa | Pool de datos a priori |
| 19 | Crear tag con descripción de 501 caracteres | Escenario aleatorio |
| 20 | Crear tag con imagen en Facebook | Escenario aleatorio |
| 21 | Crear tag con información de Facebook completa | Escenario aleatorio |
| 22 | Crear tag con título de metadata de 50 caracteres aleatorios | Escenario aleatorio |
| 23 | Crear tag con imágenes en X, Facebook y tag | Escenario aleatorio |
| 24 | Crear tag con información de X completa | Escenario aleatorio |
| 25 | Crear tag en X con nombre de 71 caracteres | Escenario aleatorio |
| 26 | Crear tag en X con descripción de 500 caracteres | Escenario aleatorio - Issue documentada |
| 27 | Crear tag con imagen aleatoria | Escenario aleatorio |
| 28 | Crear tag con nombre repetido | Pool de datos a priori |
| 29 | Crear tag con metadata completo | Pool de datos a priori |
| 30 | Crear tag con URL canónica en metadata inválida | Pool de datos a priori |

# Estrategias de Pruebas para la Creación de Pages
| Número | Descripción                                                                 | Estrategia             |
|--------|-----------------------------------------------------------------------------|------------------------|
| 1      | Crear una page con un título y un audio con archivo .mp3                    | Dinamic Data Pool      |
| 2      | Crear una page con un título, un párrafo y un video embebido de YouTube     | Data Pool              |
| 3      | Crear una page básica con una URL definida (slug)                           | Dinamic Data Pool      |
| 4      | Crear una page básica, previsualizarla y dejarla en borrador                | Dinamic Data Pool      |
| 5      | Crear una page con un título, un párrafo y un video embebido de YouTube usando una cadena alfanumerica aleatoria | Data Pool              |
| 6      | Crear una page con un título, un párrafo y un video embebido de YouTube usando un link incompleto | Data Pool              |
| 7      | Crear una page con un título, un párrafo y un video embebido de YouTube usando un link de la página principal de YT | Data Pool              |
| 8      | Crear una page con un título, un párrafo y un video embebido de YouTube usando un link aleatorio | Data Pool              |
| 9      | Crear una page con un título, un párrafo y un video embebido de YouTube usando una cadena vacía | Data Pool              |
| 10     | Crear una page con un título, un párrafo y un video embebido de YouTube usando un link de video de FaceBook | Data Pool              |
| 11     | Crear una page con un título, un párrafo básico                             | Data Pool              |
| 12     | Crear una page con un título de mas de 255                                  | Data Pool              |
| 13     | Crear una page con un título sencillo y luego reescribir con de mas de 255 caracteres | Data Pool              |
| 14     | Crear una page con un título y un audio con archivo .csv                    | Dinamic Data Pool      |
| 15     | Crear una page con un título y un audio con archivo .mp4                    | Dinamic Data Pool      |
| 16     | Crear una page con un título y un audio con archivo .wav                    | Dinamic Data Pool      |
| 17     | Crear una page con un título y un audio con archivo .ogg                    | Dinamic Data Pool      |
| 18     | Crear una page con un título y un audio con archivo inesxistene .mp3        | Dinamic Data Pool      |
| 19     | Crear una page con un título y un audio con archivo inesxistene .mp3        | Dinamic Data Pool      |
| 20     | Crear una page básica con una URL definida (slug) con caracteres especiales | Dinamic Data Pool      |
| 21     | Crear una page básica con una URL definida (slug) con caracteres especiales y cotidianos | Dinamic Data Pool      |
| 22     | Crear una page básica con una URL definida (slug) con una oracións          | Faker                  |
| 23     | Crear una page básica con una URL definida (slug) con 100 caracteres        | Faker                  |
| 24     | Crear una page básica con una URL definida (slug) con 150 caracteres        | Faker                  |
| 25     | Crear una page básica con una URL definida (slug) con palabra reservada     | Dinamic Data Pool      |
| 26     | Crear una page básica, previsualizarla y publicarla                         | Dinamic Data Pool      |
| 27     | Crear una page básica, previsualizarla y ver el título en la previsualizacion | Dinamic Data Pool      |
| 28     | Crear una page básica, ingreso un título invalido y previsualizo la página  | Faker                  |
| 29     | Crear una page con y reescribir con un título de mas de 255 e intentar publicar | Faker                  |
| 30     | Crear una page en draft y actualizar su visualización                       | Dinamic Data Pool      |