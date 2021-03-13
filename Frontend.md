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
***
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

### Archivos JavaScript - app.js
***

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

_Está función es muy importante, ya que se encarga de mostrar cada elemento, es decir, está función se llama cada vez que hacemos una búsqueda o elegimos otra categoría. Por su parte, se encarga de resolver la promesa de la ``dataApi``. Al momento de llamarla, comprueba si los datos no vienen vacíos, si el caso, muestra que no se encontraron resultados, además si los elementos tardan en llegar muestra un preloader. El código está comentado paso por paso._

```js
const showElements = async (data) => {
  const dataApi = await data;
  const spinn = document.querySelector("#loading-spinner");
  if (dataApi.length > 0) {
    //delete spinn
    spinn.classList.add("none-element");

    let pagination = paginate(dataApi, pageSize, pageNumber);
    const coursesDiv = document.querySelector("#courses"); //courses Div
    let pageCont = Math.ceil(dataApi.length / pageSize); //round out

    //show categories
    let indexPagination = dataApi.indexOf(pagination[0]); //data index
    const childCategories = document.querySelector(".length-data");
    //create child
    const divCategories = document.querySelector(".select_content");
    let paragraph = document.createElement("p"); // paragraph element
    paragraph.classList.add("length-data"); //add class
    let contentParagraph = document.createTextNode(`
    Mostrando ${indexPagination + 1}–${
      indexPagination + pagination.length
    } de ${dataApi.length} resultados
  `); //content
    paragraph.appendChild(contentParagraph); //append to parent
    childCategories && divCategories.removeChild(childCategories); //delete if true

    divCategories.appendChild(paragraph); //add  paragraph element
    /* prevent url_image undefined */
    const urlDefault =
      "https://www.sinrumbofijo.com/wp-content/uploads/2016/05/default-placeholder.png";

    //clean courses
    let content = "";
    pagination.map(({ url_image, name, price, discount, id }) => {
      content += `
      <div class="animate__animated animate__fadeIn curso ">
      <img class="imagen-curso" src="${url_image || urlDefault}" />
      <div class="info-curso">
        <h4>${name}</h4>
        <div class="precio">
        <p class="regular">$${price}</p>
          <p class="oferta">$${price - (discount * price) / 100}</p>
        </div>
        <button  type="button" onclick="addProductCart(event)" class="boton" value="${id}">Agregar Al Carrito</button>
      </div>
      </div>
          `;
    });
    //delete next o previous
    content += '<div class="paginate">';
    content +=
      pageNumber > 1
        ? " <button class='btn-page' onclick='previousPage()'>Anterior</button>"
        : "";
    content +=
      pageNumber < pageCont
        ? " <button class='btn-page' onclick='nextPage()'>Siguiente</button>"
        : "";
    content += "</div>";
    coursesDiv.innerHTML = content;
  } else {
    //show spin
    spinn.classList.remove("none-element");

    //when no results
    document.querySelector("#courses").innerHTML = "";
    document.querySelector(".length-data").innerHTML =
      '<p class="text-center">No results</p>';
  }
};
```
_Esta función es llamada recién se carga el elemento. Lo que hace es realizar una petición asíncrona al endpoint ``"api/category"`` para traer las categorías y así mostrarlas en un ``Select`` , el cual con sus valores, permite que podemos consultar a la API según la categoría enviada_
```js
const showCategories = async () => {
  //categories
  const res = await fetch("api/category");
  const categories = await res.json();

  //create option for select
  categories.map((res) => {
    let content = document.createElement("option"); //option element
    content.value = res.id;
    textContent = document.createTextNode(res.name);
    content.appendChild(textContent);
    document.querySelector("select").appendChild(content);
  });
};

```

_Esta función se activa con el evento ``onchange`` del ``select``. Dispara una petición a ``'/api/category/${optionSelected}'`` siendo ``optionSelected`` la categoría selecionada y llama a la funciones ``showElements(dataApi)``; para mostrar todos elementos de la petición y ``resetPaginate()`` para resetear el valor de la paginación_
```js
//select in onchange event
const change = async (e) => {
  const optionSelected = e.target.value;
  if (optionSelected.trim() !== "") {
    const res = await fetch(`/api/category/${optionSelected}`);
    const data = await res.json();
    showElements(data);
    resetPaginate();
  } else {
    showElements(dataApi); //call function if select default option
    resetPaginate();
  }
};
```
_Esta función se activa con el evento ``onkeyup`` del input de búsqueda o ``onsubmit`` del form. Permite hacer una búsqueda por el valor que tenga el input, es decir al momento de ingresar contenido. Si la opción por defecto del  ``select`` está activa, este buscará entre todos los elementos sin importar la categoría, pero si alguna otra opción del ``select`` está activa, este filtrará la búsqueda por los resultados que coincidan con la categoría seleccionada._

_La función ``redirect()`` se activa cuando se da click al carrito de compras, para redirigirlo a la vista del carrito. Por último se debe proceder a llamar a ``showElements(dataApi)`` ``showCategories()`` porque son lo primero que se debe mostrar al usuario._

```js
//search
const searchElement = async (e) => {
  //if onsubmit exists
  if (e) {
    e.preventDefault();
  }

  const inputValue = document.querySelector("#inputSearch").value.trim();
  let optionSelected = document.querySelector("#select").value;
  if (inputValue.length > 0 && optionSelected.length > 0) {
    const res = await fetch(`api/search/${inputValue}`);
    const data = await res.json();

    //filter by category
    const dataFilter = data.filter(
      (products) => products.category == optionSelected
    );
    showElements(dataFilter);
    resetPaginate();
  } else if (optionSelected.length == 0) {
    //if obtionDefaul exist, search all
    if (inputValue.trim().length > 0) {
      const res = await fetch(`api/search/${inputValue}`);
      const data = await res.json();
      showElements(data);
      resetPaginate();
    }
  }
};

const redirect = () => {
  window.location.href = "/cart.html";
};

//call functions
showElements(dataApi);
showCategories();
```
_Esta función, aunque es del carrito de compras, el porqué de que este en este archivo, es que se debe comunicar con la otra vista, y esa forma es enviar los valores que el usuario seleccione para almacenarlos en el ``LocalStorage``. Por eso la función recibe por medio de un evento  ``onclick`` la ``id`` del elemento para añadirlo al carrito. Seguidamente realiza una petición a ``'/api/${id}'``. Con esto, el servidor responderá con un objeto, que es único; por eso utilizamos la ``ìd``. El objeto de respuesta, lo guarda en el ``LocalStorage`` y si el usuario vuelve a seleccionar el mismo elemento, este no se agregará, ya que no puede estar repetido. Así que cuando haya ese error se lanzará una alerta con la librería **SweetAlert2**, y también si el proceso de inserción es correcto. Este objeto lo leeremos desde la otra vista para que sea funcional el carrito._

```js
/* CART */
const addProductCart = async (e) => {
  const id = e.target.value;
  const res = await fetch(`api/product/${id}`);
  let data = await res.json();
  //items localstorage
  let cart = JSON.parse(localStorage.getItem("product-value")) || [];

  //no repeat same element in the array
  const validate = cart.find((element) => element.id === data.id);
  if (!validate) {
    cart.unshift(data);
    localStorage.setItem("product-value", JSON.stringify(cart));
    //show alert
    swal({
      title: "Se ha agregado el producto al carrito",
      text: "¡Revisa tus compras!",
      icon: "success",
      button: "¡Ok!",
    });
  } else {
    swal("¡Hubo un error!", "Ya ha añadido este elemento a su carrito", "warning");
  }
};
```

### Archivos JavaScript - cart.js
***
_El archivo ``\public\js\cart.js`` es el encargado de realizar la lógica relacionada con el carrito. Obtiente los productos provinientes de la vista principal por medio del ``LocalStorage``. Así que los productos en el carrito serán persistentes en la máquina del usuario. Las funcionabilidades son:_

* Generación de productos a partir de un JSON.
* Añadir producto al carrito.
* Enumerar los productos del carrito, evitando repeticiones.
* Enumerar los productos del carrito, evitando repeticiones.
* Eliminar productos del carrito.
* Vacía el carrito.
* Calcular precio total.
