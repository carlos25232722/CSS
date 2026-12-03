# Catálogo Semántico - Muebles Júpiter

Proyecto web desarrollado para el programa **Análisis y Desarrollo de Software (ADSO)** del SENA (Ficha: 3234206). Consiste en un prototipo de catálogo comercial estructurado bajo normas semánticas de HTML5 y un diseño modular en CSS enfocado en la mantenibilidad y la jerarquía de especificidad.

---

## 📂 Estructura de Archivos
* **`index.html`**: Contiene la arquitectura semántica del sitio (`header`, `nav`, `main`, `aside`, `section`, `article`, `footer`).
* **`estilos.css`**: Hoja de estilos encargada de la herencia global, el aislamiento de zonas mediante selectores combinados y la estandarización de un sistema plano de clases.
* **`README.md`**: Documentación técnica del proyecto y cálculo de pesos de especificidad.

---

## 📐 Cálculo y Gestión de Especificidad en CSS
Para mantener un código limpio, predecible y evitar colisiones visuales sin recurrir a la mala práctica de `!important` o selectores rígidos de ID, la hoja de estilos se rige bajo la siguiente jerarquía de puntos:

| Tipo de Selector | Puntuación | Ejemplo | Criterio de Uso en el Proyecto |
| :--- | :---: | :--- | :--- |
| **Etiquetas (Tags)** | **1 pt** | `body`, `header`, `p` | Usado para herencia global y tipografía base. |
| **Clases (Classes)** | **10 pts** | `.btn-comprar`, `.destacado` | **Sistema principal:** Usado para componentes reutilizables y variantes visuales de forma plana. |
| **Identificadores (IDs)** | **100 pts** | `#btn-destacado` | *Evaluado en fase de conflicto y descartado en la refactorización final* por generar excesiva rigidez y romper la cascada natural. |

---

## 🛠️ Flujo de Trabajo y Control de Versiones (Git)
El proyecto se estructuró y respaldó local y remotamente siguiendo buenas prácticas de desarrollo:
1. Inicialización de repositorio local (`git init`) y conexión con GitHub (`git remote add origin`).
2. Creación y gestión de la rama de trabajo (`develop`).
3. Registro de avances mediante commits atómicos y estructurados (**Conventional Commits**):
   * `chore(base): inicializar estructura html y conectar hoja de estilos`
   * `feat(html): maquetar catalogo semantico con header, main, aside y footer`
   * `feat(styles): aplicar herencia global en body y selectores combinados por zonas`
   * `feat(styles): maquetar catalogo semantico y aplicar jerarquia CSS`

## Hallazgos: El Modelo de Caja (Box Model)

1. **Diferencia práctica entre Margin y Padding:**
   - **Padding (Relleno interno):** Es el espacio que existe entre el contenido de la caja (texto, imágenes) y su borde. El color o fondo de la caja se extiende abarcando esta zona.
   - **Margin (Margen externo):** Es el espacio invisible que separa una caja de los demás elementos vecinos (elementos hermanos), funcionando como un "campo de fuerza" para evitar choques visuales.

2. **¿Por qué es obligatorio usar `box-sizing: border-box`?:**
   - Por defecto, los navegadores calculan el tamaño sumando el contenido más el padding y los bordes, lo que desborda las medidas previstas. Al implementar `box-sizing: border-box`, logramos que cualquier relleno o borde crezca *hacia adentro*, garantizando que la caja mantenga exactamente el ancho y alto programados sin romper la estructura.

3. **Efecto en los elementos hermanos al aplicar un margen grande:**
   - Cuando se incrementa considerablemente el `margin` de un elemento, este ejerce mayor presión o separación sobre sus elementos contiguos, obligándolos a alejarse o, si el espacio horizontal del contenedor padre se agota, provocando que bajen de línea automáticamente.

   ## Hallazgos: Centralización de Identidad Visual y Espaciado

1. **Lista completa de variables declaradas:**
   - **Colores:** `--color-primario` (#1d4ed8), `--color-secundario` (#047857), `--color-terciario` (#b91c1c), `--color-fondo` (#faf8f5), `--color-texto` (#333333), `--color-filtrar-categoria` (#fef3c7), `--color-footer` (#fee2e2), `--color-blanco` (#ffffff), y `--color-borde` (#e2e8f0).
   - **Tipografía:** `--fuente-principal` ('Inter', sans-serif).
   - **Espaciados:** `--espaciado-pequeno` (10px), `--espaciado-medio` (20px), y `--espaciado-grande` (25px).

2. **Ventaja de reutilizar medidas de margen y relleno:**
   Permite mantener una proporción visual estricta y armónica ("consistencia de aire") en todos los componentes. Si se requiere ajustar el espaciado general de las tarjetas o secciones, basta con modificar un único valor en la central de mando `:root` en lugar de buscar y cambiar múltiples selectores manualmente.

3. **Prevención de colisiones visuales:**
   La centralización en `:root` evita la duplicación de código (deuda técnica) y asegura que, a medida que la hoja de estilos crezca con nuevos elementos, todos hereden las mismas reglas de diseño base. Esto elimina el riesgo de desajustes visuales o valores arbitrarios dispersos por todo el código CSS.

## Hallazgos: Pseudoclases y Pseudoelementos

1. **Diferencia funcional entre Pseudoclase y Pseudoelemento:**
   - **Pseudoclases (`:hover`, `:active`, `:focus`):** Se encargan de reaccionar a estados dinámicos o eventos de interacción desencadenados por el usuario sobre la interfaz (como pasar el cursor, hacer clic o navegar con el teclado).
   - **Pseudoelementos (`::before`, `::after`):** Permiten la inyección de contenido virtual o decorativo dentro del DOM (por ejemplo, indicadores visuales o insignias) sin modificar la estructura del archivo HTML.

2. **Importancia técnica de `:focus` para la Accesibilidad Web (UX/UI):**
   - La pseudoclase `:focus` garantiza una navegación clara y accesible para usuarios que interactúan mediante la tecla `Tab` o tecnologías de asistencia. Al aplicar un contorno visible (`outline`), el navegador proporciona una pista visual inconfundible sobre el elemento activo en pantalla.

3. **Inyección decorativa desde CSS vs. HTML:**
   - Inyectar detalles visuales con `::before` o `::after` desde la hoja de estilos evita la acumulación de etiquetas HTML vacías o innecesarias. Esto mantiene el código semántico, limpio, mantenible y enfocado únicamente en la estructura del contenido.

   ## Hallazgos: Arquitectura BEM y Modularidad

1. **¿Qué significa la sigla BEM y cómo se escribe visualmente?**
   BEM responde a **Block, Element, Modifier** (Bloque, Elemento y Modificador). Se escribe utilizando una convención de nombres estricta basada en guiones: `.bloque__elemento--modificador` (dos guiones bajos para separar el elemento del bloque, y dos guiones medios para separar el modificador).

2. **¿Por qué dividir el CSS en varios archivos facilita el trabajo colaborativo?**
   Permite que varios desarrolladores trabajen de forma concurrente en componentes específicos (`tarjeta.css`, `botones.css`) sin colisionar en un único archivo maestro gigante, facilitando las revisiones y la fusión de cambios en Git.

3. **¿Cómo esta metodología evita la guerra de especificidad (Cascada) al mantener un peso plano?**
   Al prescindir de selectores anidados complejos, todas las clases BEM se estructuran en un nivel plano con un peso de especificidad constante (una sola clase de valor 10), impidiendo que unas reglas sobrescriban a otras por accidente.

   ## Hallazgos: Arquitectura Total con Flexbox

1. **Control del pie de página (`min-height: 100vh` y `flex-direction: column`):** 
   Se aplicaron estas propiedades al contenedor global para forzar que la página ocupe siempre toda la altura de la pantalla, logrando que el pie de página se mantenga anclado abajo de forma automática.

2. **Uso de la propiedad `gap` en la navegación:** 
   Permitió eliminar el uso repetitivo de márgenes laterales en los elementos de las listas, garantizando una separación uniforme y controlada mediante variables.

3. **Resistencia de la tarjeta de producto:** 
   La combinación de Flexbox (`flex-direction: column` y `flex-grow: 1` en la descripción) permitió que las tarjetas mantengan una altura simétrica y que el botón de compra siempre quede alineado de manera uniforme en la parte inferior, sin importar la longitud del texto.

   ## Hallazgos: Mobile First y Media Queries

Al hacer esta actividad me di cuenta de varias cosas que no tenía tan claras:

* **El meta viewport es obligatorio:** Si no lo pongo, el celular cree que es una pantalla de computador y encoge todo. Es lo primero que hay que asegurar para que el diseño funcione en teléfonos.

* **La magia de las Media Queries:** Aprendí que con un solo `@media (min-width: 768px)` puedo cambiar todo. En celular dejo el menú apilado, y cuando la pantalla crece a tablet o PC, el mismo código lo pone en fila y mueve el menú lateral a la izquierda. Es como tener dos diseños en un solo archivo, pero sin duplicar el HTML.

* **Rendimiento con min-width:** Es mejor programar pensando primero en el celular. Si uso `max-width` (Desktop First), el celular se ve obligado a cargar las reglas de escritorio y luego sobrescribirlas, lo que gasta más batería y CPU. Con `min-width` el celular solo carga lo básico, es más rápido y eficiente.

* **Grid Areas sin mover el HTML:** Me sorprendió que puedo cambiar de posición el header, el aside y el footer solo cambiando nombres en el CSS, sin tener que mover ni una etiqueta en el HTML. Solo reescribo el `grid-template-areas` y listo.

* **El truco del `min-width: 0`:** Tuve problemas con las tarjetas que se salían de la pantalla. Descubrí que ponerle `min-width: 0` a las tarjetas y `1fr` al grid las obliga a encogerse y adaptarse, quitando el scroll horizontal en celular.