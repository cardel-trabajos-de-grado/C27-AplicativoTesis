# AplicativoTesis

Buscador web de resoluciones de la Universidad del Valle que encuentra documentos por cercanía de significado con la consulta.

| | |
|---|---|
| Trabajo de grado | Desarrollo de un prototipo para el acceso a la información contenida en las resoluciones expedidas por la Universidad del Valle |
| Autores | Camilo Rebellón Girón y Mateo Echeverry Correa |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2021 |
| Repositorios del trabajo | [C27-AplicativoTesis](https://github.com/cardel-trabajos-de-grado/C27-AplicativoTesis) (aplicación web), [C27-PLNTesis](https://github.com/cardel-trabajos-de-grado/C27-PLNTesis) (procesamiento de los textos y modelos), [C27-Sistema-de-recomendacion-resoluciones-univalle](https://github.com/cardel-trabajos-de-grado/C27-Sistema-de-recomendacion-resoluciones-univalle) (experimentos iniciales) |
| Repositorio original | [mateo9516/AplicativoTesis](https://github.com/mateo9516/AplicativoTesis) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C27-resoluciones-web/ |

## De qué trata

Cuando un estudiante tiene un problema con su matrícula o una homologación, la respuesta suele estar en una resolución. Esos documentos se identifican por un número, y encontrar el que sirve obliga a abrirlos uno por uno. Según la encuesta del trabajo, al menos el 60 % de los estudiantes consultados en la sede Tuluá había tenido dificultades con procesos académicos.

El objetivo fue desarrollar un prototipo de sistema de recomendación que facilitara el acceso a las resoluciones con búsqueda contextual. Los autores extrajeron el texto de 260 de ellas, obtuvieron sus palabras clave y entrenaron modelos que relacionan palabras de uso parecido. Esta aplicación en Django reúne esos resultados en un buscador.

## Cómo funciona

El usuario escribe una consulta y escoge uno de tres modelos Word2Vec:

| Opción | Archivo |
|---|---|
| Word2VCbow | `word2vecCbow255.model` |
| Word2VSkip | `W2VSkipGram16.model` |
| Word2V | `word2vec255.model` |

La búsqueda, en `Buscador/views.py`, sigue estos pasos:

1. Pasa la consulta a minúsculas y descarta las palabras que el modelo no conoce.
2. Pide al modelo los 30 términos más similares.
3. Busca esos términos entre las palabras clave de cada resolución, guardadas en `Categorias.txt`.
4. Muestra las resoluciones con similitud mayor que 0,79, con sus palabras clave y un enlace al PDF.

El usuario puede calificar si cada resultado le fue útil. Con esas calificaciones los autores calcularon la precisión de los modelos.

## Tecnologías

Python 3.8.5, Django 3.1.7, gensim 3.8.3, NLTK, scikit-learn, SQLite y Bootstrap. El `Procfile` corresponde a un despliegue en Heroku con gunicorn.

## Estructura del repositorio

```
Buscador/         lógica del proyecto
Tesis/            configuración de Django
templates/        vistas
static/
  RedNeu/         modelos y palabras clave por resolución
  Resoluciones/   PDF de las resoluciones
  DB/             contadores de consultas y votos en JSON
  css/ scss/      estilos
  js/ img/        scripts e imágenes
```

## Cómo ejecutarlo

Los pasos salen de las instrucciones de los autores y del código, y no se volvieron a probar.

1. Instalar [Conda](https://www.anaconda.com/products/individual).
2. Crear y activar el ambiente:

   ```bash
   conda create --name py38 python=3.8.5
   conda activate py38
   ```
3. Desde la carpeta del proyecto, instalar las librerías e iniciar:

   ```bash
   pip install -r requirements.txt
   python manage.py runserver
   ```

## Resultados

Las cifras son del documento del trabajo (capítulo 7). La precisión es la proporción de calificaciones positivas.

| Modelo | Calificaciones | Positivas | Negativas | Precisión |
|---|---|---|---|---|
| Word2V | 869 | 560 | 309 | 0,644 |
| Word2VCbow | 1004 | 665 | 339 | 0,662 |
| Word2VSkip | 700 | 413 | 287 | 0,59 |

En la encuesta de evaluación, el 81,1 % consideró que los resultados correspondían al contexto de su búsqueda. Para el 56,8 % fueron acertados y para el 43,2 %, muy generales. El 97,3 % volvería a usar la aplicación.

## Limitaciones

- Una consulta cuyas palabras no estén en el vocabulario del modelo devuelve el formulario vacío, sin un mensaje.
- Al quitar resoluciones repetidas, el código sigue leyendo las similitudes de la lista original. El umbral de 0,79 puede compararse entonces con el valor de otra resolución.
- El documento propone ampliar el conjunto de resoluciones, agregar un módulo para administrarlas y mejorar el OCR, cuyos errores afectan a los modelos.
- Las calificaciones se guardan en un servicio externo que no está en este repositorio. El registro de cuántas veces aparece cada resolución usaba ese mismo servicio, y su llamada está comentada.
- No hay pruebas propias.

## Licencia

El repositorio no declara licencia.
