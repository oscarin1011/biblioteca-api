# Preguntas de aprendizaje

## 1. ¿Qué es una API REST y qué diferencia hay entre GET, POST, PUT y DELETE?

Es una interfaz que permite a un cliente trabajar con recursos (como libros) por medio de HTTP y rutas. GET consulta, POST crea, PUT actualiza y DELETE elimina.

## 2. ¿Qué es un middleware en Express? Da un ejemplo.

Es una función que se ejecuta durante el recorrido de una petición, antes de que termine la respuesta. Mi `logger` muestra en consola el método y la ruta, y llama a `next()` para continuar.

## 3. ¿Por qué usamos .env y por qué no debe subirse a GitHub?

Guarda la configuración fuera del código, como `PORT` y `DB_FILE`. No se sube porque puede contener contraseñas o claves y cada equipo puede usar valores distintos. Para guiar a otros se sube `.env.example`.

## 4. ¿Qué diferencia hay entre 400, 404 y 409? ¿Dónde los usaste?

400 indica datos incorrectos o incompletos: crear un libro sin autor. 404 indica que el recurso no existe: consultar el libro 9999. 409 indica un conflicto con el estado actual: ISBN duplicado o prestar un libro ya prestado.

## 5. ¿Qué es una llave foránea y qué problema resuelve?

Es un campo que apunta a la llave primaria de otra tabla. `prestamos.libro_id` apunta a `libros.id`, así no puede haber préstamos de libros inexistentes ni se puede borrar un libro que tenga préstamos.

## 6. ¿Qué ventajas tiene separar rutas, controladores y modelos?

Cada parte tiene una función: las rutas reciben, los controladores validan y deciden, y los modelos consultan la base de datos. El código es más fácil de leer, corregir y ampliar.

## 7. ¿Qué es una inyección SQL y cómo la evitaste?

Es cuando alguien mete código SQL en un dato para alterar una consulta. La evité con consultas parametrizadas: los valores se pasan aparte usando `?`, y la base de datos los trata como datos y no como instrucciones.

## 8. ¿Qué diferencia hay entre git commit, git push y un Pull Request?

`git commit` guarda un punto en el historial local. `git push` envía esos commits a GitHub. Un Pull Request propone unir los cambios de una rama con otra y permite revisarlos antes.

## 9. ¿Qué dificultad fue la más grande y cómo la resolviste?

Lo que más me costó fue la lógica de préstamos, porque había que validar los datos, que el libro existiera y que estuviera disponible. Lo resolví revisando cada caso por separado y probándolo en requests.http.

## 10. Si esta API fuera a producción, ¿qué le faltaría?

Autenticación y permisos, validación más estricta de los datos, pruebas automáticas, límite de peticiones, HTTPS, respaldos de la base de datos y despliegue con monitoreo.
