## Documentación Frontend
***

_En el Frontend se utilizó lo básico de la web; HTML, CSS y JavaScript (vanilla). También utilizando algunas librerías para la experiencia de usuario. Tal como se menciona en el ejercicio_

_Las rutas del frontend, se contienen dentro de los archivos del servidor, es decir en `\src\public`:_
```
\public\css
    ^- Carpeta contenedora del archivo principal de css
\public\js
    ^- Carpeta contenedora de los archivos encargados de la funcionabilidad de la página
\public\img
    ^- Carpeta contenedora de las imagénes utilizadas.
\public\index.html
    ^- Código principal de la vista del usuario
\public\cart.html
    ^- Código para mostrar el carrito de compras
```

### Archivos CSS
_En la ruta `` \public\css`` sólo hay un archivo nombrado como ``app.css``, este se encarga de la mayor parte de CSS de la página web. Para la maquetación del sitio, utilicé el modelo de diseño Flex-box. Es muy versátil a la hora de hacer diseños responsivos de una forma óptima. Aquí un trozo del código CSS:_

```css
.hero {
  background-image: url("../img/hero.jpg");
  background-repeat: no-repeat;
  background-position: center center;
  min-height: 28rem;
  background-size: cover;
  color: #fff;
  font-weight: bold;
  display: flex;
  align-items: center;
}

.hero .contenido-hero {
  padding: 0.5rem;
  margin-top: 3rem;
  flex: 1;
}
```

### Archivos JavaScript
_El archivo ``\public\js\app.js`` es el encargado de realizar las peticiones asíncronas a una Api Rest, hacer paginación de los datos, tener buscador y filtrar por categorías._

_Definiendo la función ``getElements()`` hacemos una petición asíncrona a la Api, donde retornaremos una promesa, que se resolverá según la necesitemos en el flujo del programa.
Además, definimos las variables ``pageNumber``, ``pagesiZe``, que serán las encargas de determinar el número de páginas y elementos a mostrar, respectivamente. Por último ``dataApi`` recibirá la promesa de la función que definimos antes (está se resolverá cuando la pasemos como argumento, es decir otra función asíncrona la resolverá).
La función ``paginate()`` se encargará de devolver un intervalo, es decir retornará un array modificado teniendo en cuenta la cantidad de elementos del array que le pasen a la función. Esto es clave para hacer la paginación posible.
Las funciones ``nextPage()`` y ``previousPage()`` incrementaran y decrementaran respectivamente, la variable que se encarga de contener la navegación de la paginación. Por último, ``resetPaginate()`` hará que no se acumule el intervalo de la página, por ende no hayan errores._

```js
const getElements = async () => {
  const res = await fetch("api/");
  const data = await res.json();
  return data;
};

//paginator
let pageNumber = 1; //initial page
let pageSize = 8; //elements por page
let dataApi = getElements(); //API data

const paginate = (array, page_size, page_number) => {
  return array.slice((page_number - 1) * page_size, page_number * page_size); //data interval
};

const nextPage = () => {
  pageNumber++;
  showElements(dataApi);
};
const previousPage = () => {
  pageNumber--;
  showElements(dataApi);
};

const resetPaginate = () => {
  pageNumber = 1;
};
```
