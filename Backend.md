## Documentación Backend
***

 
_Para el backend se utilizó una APIRest con Express con el gestor de base de datos MySQL, proporcionado por Bsale._

_Estas son las rutas principales del servidor:_
```
\src
    ^- Código fuente de la aplicación
src\routes
    ^- Rutas de la API, etc.
src\public
    ^- Esto es lo que servirá el servidor
src\index.js
    ^- Encargado de correr el servidor y manejar lo principal del servidor
src\database.js
    ^- Encargado de conectarse a la base de datos
```
### Archivo principal
_En nuestro ``src\index.js`` crearemos el servidor con la ayuda de ``express``. La configuración es sencilla. Requerimos ``express``, lo llamamos y guardamos el objeto en una constante ``app``. Definimos el puerto usando ``app.set("port", process.env.PORT || 3000);``, si el valor de ``process.env.PORT`` es ``undefinied`` (por lo general lo asigna el hosting donde despleguemos nuestra app) le establecemos el puerto 3000. Definimos un middleware, y un prefijo el cual hace referencia a ``api\`` y se concatena con el path de nuestras rutas, definidas en el archivo `` src\routes\liqueur.js``_.

```js
const express = require("express");
const app = express();
const path = require('path');
//configure
app.set("port", process.env.PORT || 3000);

//middlewares
app.use(express.json())

//routes
app.use("/api", require('./routes/liqueur'));

```
_Seguidamente definimos a la carpeta '/public' como accesible, es decir lo que sirve el servidor. Utilizamos el módulo ``path`` para hacer referencia a nuestro directorio actual. Y dejamos escuchando al servidor en el puerto ya definido anteriormente._

```js
//static
app.use(express.static(path.join(__dirname, 'public')))

//starting the server
app.listen(app.get("port"), () => {
  console.log(`Server on port ${app.get("port")}`);
});
```
### Archivo de conexión a la Base de Datos
_En la ruta ``src\database.js`` tenemos nuestra conexión a la base de datos. También es una configuración sencilla. Creamos una nueva conexión haciendo uso del módulo ``mysql``. Definimos los parámetros de nuestra conexión. Nos conectamos mediante la función ``connect()``, y capturamos un error o una respuesta satisfactoria._
```js
const mysql = require("mysql");

const mysqlConn = mysql.createConnection({
  host: "mdb-test.c6vunyturrl6.us-west-1.rds.amazonaws.com",
  user: "bsale_test",
  password: "bsale_test",
  database: "bsale_test",
});

mysqlConn.connect(function(err){
    if(err){
        console.log(err);
    }else{
        console.log('DB is connected')
    }
});

module.exports = mysqlConn;
```

### Archivo para las rutas
_La ruta ``src\routes`` contiene un solo archivo, el cual se encarga de administrar 
las peticiones al servidor que se harán desde el Frontend:_

```
src\routes\liqueur.js
```
_Primero debemos requerir a ``express`` y utilizaremos su objeto ``Router()`` para manejar las rutas que se encargarán de recibir las peticiones. Teniendo el resultado del objeto, guardaremos la variable en una constante ``router`` para hacer la petición ``router.get('/')`` cuya ruta responderá con la cantidad total de productos traídos desde la base de datos._

```js
const express = require("express");

const router = express.Router();

const mysqlConn = require("../database");

router.get("/", (req, res) => {
  mysqlConn.query("SELECT * FROM product", (err, rows, fields) => {
    if(!err){
      res.json(rows)
    }else{
      console.log(err);
      res.json({ status: false })
    }
  });
});
```

Los otros métodos, se comportan de la misma forma, pero haciendo la petición según corresponda (traer sólo las categorias, buscar por nombre, etc).

_Haciendo un poco de énfasis, con una consulta SQL, este método selecciona todo el contenido de la tabla ``product`` de la base de datos. Gracias a que estamos usando un módulo llamado mysql, podemos hacer estas peticiones, y retornar todos los de la consulta en formato JSON. Esto nos servirá para requirir desde el cliente._
```js

//search product by id
router.get("/product/:id", (req, res) => {
  const { id } = req.params;

  mysqlConn.query(
    `SELECT * FROM product WHERE id = ?`,
    [id],
    (err, rows, fields) => {
      //return object
      if(!err){
        res.json(rows[0])
      }else{
        console.log(err);
        res.json({ status: false })
      }
    }
  );
});
```
_Este método hará una consulta específica a la base de datos, donde obtiene una categoría mediante una ``id`` como parámetro cuando realicemos una solicitud a su path. Este endpoint será útil para mostrar un ``Select`` con todas las categorías y filtrar las búsquedas._

```js
router.get("/category/:id", (req, res) => {
  const { id } = req.params;

  mysqlConn.query(
    `SELECT * FROM product WHERE category = ?`,
    [id],
    (err, rows, fields) => {
      //return object
      if(!err){
        res.json(rows)
      }else{
        console.log(err);
        res.json({ status: false })
      }
    }
  );
});
```

_El último método se encarga de retornar las coincidencias enviadas por el parámetro ``name``.
``%''%`` se encarga de traer cualquier coincidencia con el valor dado, dentro de la tabla ``product``._

```js
//search by name
router.get("/search/:name", (req, res) => {
  const { name } = req.params;
  mysqlConn.query(
    `SELECT * FROM product WHERE name LIKE '%${name}%'`,
    (err, rows, fields) => {
      //return elements
      if(!err){
        res.json(rows);
      }else{
        console.log(err);
        res.json({ status: false, name })
      }
    }
  );
});

```
