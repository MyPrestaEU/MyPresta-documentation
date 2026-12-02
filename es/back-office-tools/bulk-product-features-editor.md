---
title: Editor masivo de características de productos - documentación y manual de usuario
sidebar:
  label: Editor masivo de características de productos - documentación y manual de usuario
description: Manual de configuración y resolución de problemas para tiendas que ya tienen instalado Editor masivo de características de productos.
---

> ⚠️ **Notice:** This is the documentación oficial del módulo de PrestaShop.
> - 🛒 **Puede encontrar la especificación comercial completa, el registro de cambios y las opciones de compra en la página oficial del producto en MyPresta.eu:** [Comprar módulo Bulk Product Features Editor en MyPresta.eu](https://mypresta.eu/modules/administration-tools/bulk-product-features-editor.html)
> - 🌐 **Centro de documentación oficial en línea:** [Leer la documentación interactiva en MyPresta.eu](https://mypresta.eu/docs/es/back-office-tools/bulk-product-features-editor/)
>
> ---


## 1. Requisitos

Este módulo funciona dentro de PrestaShop y le permite editar características en masa sin herramientas externas.

- PrestaShop 1.7.6.0 hasta PrestaShop 9. PrestaShop 1.7, PrestaShop 8 y PrestaShop 9 utilizan este mismo paquete y las mismas pantallas del back office.
- Versión de PHP exigida por la versión de PrestaShop instalada, con soporte estándar de JSON y la extensión de base de datos utilizada por PrestaShop.
- cURL (o acceso remoto a URL habilitado en el servidor) se utiliza únicamente en la pestaña **Updates** al comprobar si existe una versión más reciente del módulo.
- No requiere ningún otro módulo.
- No requiere cuenta externa ni clave API.

Los catálogos grandes se procesan en lotes AJAX secuenciales de 100 productos por solicitud, por lo que una modificación masiva de características sobre miles de productos finaliza sin superar el tiempo máximo de ejecución de PHP. Mantenga abierta la página **Run** hasta que la barra de progreso alcance el 100%.

## 2. Instalación

1. En el back office abra **Módulos** y luego **Gestor de módulos**.
2. Suba el archivo ZIP del módulo y haga clic en **Instalar**.
3. Localice el módulo en **Gestor de módulos** y haga clic en **Configurar**. La página se abre en la pestaña **Operation**. La barra superior muestra también **Products**, **Run**, **History** y **Updates**.
4. El módulo no añade una entrada propia en el menú izquierdo de PrestaShop. Siempre puede abrirlo desde **Módulos**, **Gestor de módulos**, **Configurar**.
5. La instalación no borra la caché de la tienda. Tras finalizar cada ejecución masiva o reversión, el módulo vacía la caché Smarty automáticamente.

Para desactivar el módulo temporalmente, utilice la opción de desactivación en **Gestor de módulos**. Sus conjuntos guardados de opciones, plantillas de condiciones y el historial de ejecuciones permanecen en la base de datos y vuelven a estar disponibles al reactivarlo.

Para eliminar el módulo, haga clic en **Desinstalar** y confirme. La desinstalación elimina el historial de ejecuciones del módulo, los conjuntos de opciones guardados, las plantillas de condiciones y su configuración. Las características ya asignadas a los productos del catálogo permanecen intactas. Al reinstalar, el historial y las listas de plantillas empiezan vacíos.

## 3. Configuración y trabajo diario

Nota sobre el idioma de la interfaz: las capturas de pantalla siguientes provienen del back office en inglés. Los nombres de las pestañas y botones en su tienda siguen el idioma activo de su back office de PrestaShop.

El flujo de trabajo sigue tres pasos en la barra superior, seguidos por el historial:

1. En **Operation**, seleccione los cambios que desea aplicar: añadir características a varios productos (o crear una nueva característica multiidioma), reemplazar valores de características existentes o eliminar características completas, valores concretos o todas las características. Puede combinar las tres acciones en una sola ejecución.
2. En **Products**, utilice el constructor de condiciones para elegir qué artículos se modificarán, o deje el árbol vacío para actuar sobre todo el catálogo de la tienda.
3. En **Run**, revise el resumen, utilice la vista previa para previsualizar cambios de características o compruebe un producto concreto sin escribir nada en la base de datos, y después inicie la ejecución por lotes.
4. En **History**, consulte las últimas 50 ejecuciones y haga clic en **Undo** en cualquier ejecución finalizada para deshacer cambios masivos y restaurar los valores anteriores producto por producto.

Abra **Módulos**, **Gestor de módulos**, busque el módulo y haga clic en **Configurar**. La barra de texto situada bajo la navegación del módulo explica el paso activo.

### 3.1. Operation

![Conjuntos de opciones guardados](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-saved-sets.webp)

La pestaña **Operation** permite guardar configuraciones reutilizables y elegir una o varias acciones para la ejecución actual. Cuando se combinan varias acciones en una misma ejecución, el módulo aplica primero la eliminación, después la adición y por último el reemplazo, de modo que los valores recién añadidos o sustituidos nunca se eliminan en el mismo proceso.

![Tarjetas de acciones](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-tiles.webp)

Haga clic en cualquier tarjeta de acción (**Add features**, **Replace features**, **Remove features**) para activarla. Su panel de ajustes se despliega justo debajo.

![Ajustes de Add features](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-add.webp)

![Crear nueva característica](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-new-feature.webp)

![Ajustes de Replace features](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-replace.webp)

![Ajustes de Remove features](https://mypresta.eu/docs/images/docs/massfeaturespro-operation-remove.webp)

| Campo | Al inicio | Qué hace |
|---|---|---|
| **Saved option sets** | Lista vacía | Muestra sus conjuntos de acciones guardados con fecha de creación y modificación. Use **Load** para cargarlos en el formulario, **Rename** para cambiar el nombre interno, **Update** para actualizar el conjunto con los ajustes actuales o **Delete** para borrarlo. |
| **Internal name** | Vacío | Etiqueta para guardar las acciones actuales como plantilla mediante **Save as template**. Solo es visible en el back office. |
| **Add features** | Sin marcar | Añade valores de características seleccionados, o una nueva característica multiidioma con sus valores, a los productos coincidentes. Use **Add another entry** para añadir varios bloques con reglas de conflicto independientes. |
| **Feature values** | Vacío | Busque por nombre de característica o valor para asignar valores existentes a los productos. Los valores elegidos aparecen debajo como etiquetas extraíbles. |
| **If the product already has this feature with another value** | Replace it with the new values | **Replace it with the new values** sobrescribe el valor existente de esa característica en el producto. **Keep its current value** mantiene sin cambios los productos que ya tienen un valor. |
| **Add new feature** | Oculto | Abre un bloque donde puede indicar el nombre de una nueva característica y uno o más valores en cada idioma activo de la tienda. Cualquier idioma vacío hereda el idioma predeterminado. Use **Add new feature value** para añadir más valores y **Remove new feature** para quitar el bloque. |
| **Replace features** | Sin marcar | Retira los valores elegidos en **Values to take off** y asigna los de **New values to put on** en un solo paso. Admite varias entradas con **Add another entry** y permite crear una característica nueva como destino del reemplazo. |
| **If the product does not have the values to take off** | Add the new values | **Add the new values** asigna los nuevos valores a productos que no tienen el valor antiguo. **Do nothing** omite esos productos. |
| **Remove features** | Sin marcar | Permite eliminar características completas, valores seleccionados o todas las características de los productos coincidentes. |
| **Remove all features from the products** | Sin marcar | Si está marcada, se eliminan todas las características de los productos coincidentes y los selectores **Whole features** y **Only these feature values** dejan de aplicarse. |
| **Whole features** | Vacío | Elimina todos los valores pertenecientes a las características seleccionadas en los productos coincidentes. |
| **Only these feature values** | Vacío | Elimina únicamente los valores concretos elegidos y mantiene intactos el resto de valores del producto. |
| **Save and continue** | Botón | Guarda el paso Operation y avanza directamente a **Products** cuando las acciones están completas. |

### 3.2. Products

![Condiciones de productos](https://mypresta.eu/docs/images/docs/massfeaturespro-products-conditions.webp)

La pestaña **Products** define qué productos reciben los cambios de características. Puede combinar condiciones en grupos anidados AND/OR hasta 6 niveles de profundidad (hasta 200 condiciones en total), arrastrar elementos para reordenarlos, revisar el resumen legible en **Products match when**, editar la estructura en bruto con **Edit as JSON** y guardar plantillas reutilizables en **Condition templates**. Si deja el constructor vacío, se seleccionan todos los productos de la tienda.

| Campo | Al inicio | Qué hace |
|---|---|---|
| **Add condition** | Botón | Añade una nueva fila de condición al grupo. Elija un campo, un operador y un valor. |
| **Add group** | Botón | Crea un grupo anidado de condiciones conectadas mediante **AND** u **OR**. |
| **Campos de condición** | Price (tax excl.) | Admite 11 campos: **Price (tax excl.)** (lt, lte, eq, gte, gt, neq, between), **Virtual product**, **Active product**, **Product feature** (has, not_has), **Feature value** (in, not_in), **Product tag** (has, not_has), **Product attribute** (in, not_in), **Categories** (in, not_in), **Manufacturers** (in, not_in), **Suppliers** (in, not_in) y **Selected products** (in, not_in). |
| **Products match when** | Sin condiciones | Vista previa en lenguaje natural de todo el árbol de condiciones para confirmar la lógica del filtro antes de modificar productos. |
| **Edit as JSON** | Contraído | Abre un área de texto con el árbol de condiciones en JSON para copiar, pegar o ajustar reglas manteniendo sincronizada la vista previa. |
| **Condition templates** | Lista vacía | Guarde conjuntos ilimitados de condiciones mediante **Template name** y **Save as template**. Cada fila ofrece **Load**, **Rename**, **Update** y **Delete**. |
| **Only active products** | Activado | Cuando está activado, los productos desactivados quedan siempre excluidos independientemente del árbol de condiciones. Desactívelo para incluir también productos inactivos. |
| **Save and continue** | Botón | Guarda las condiciones de productos y pasa a la pestaña **Run**. |

### 3.3. Run

![Vista previa en Run](https://mypresta.eu/docs/images/docs/massfeaturespro-run-preview.webp)

La pestaña **Run** resume el plan guardado, verifica los requisitos previos, ofrece una simulación sin escritura en la base de datos, permite comprobar un producto individual e inicia la ejecución por lotes.

![Comprobar un producto concreto](https://mypresta.eu/docs/images/docs/massfeaturespro-run-check-product.webp)

| Elemento | Al inicio | Qué hace |
|---|---|---|
| **Summary** | Plan guardado | Muestra cada acción guardada en orden, el resumen de condiciones de productos y el estado de **Only active products**. |
| **Before you run** | 4 comprobaciones | Verifica que las acciones estén completas, que los productos estén configurados, que al menos un producto coincida y que no haya otra ejecución en curso. El botón **Run** permanece desactivado hasta que los cuatro indicadores estén en verde. |
| **Preview (dry run)** | Botón | Evalúa todos los productos coincidentes sin guardar cambios. Muestra contadores de **Matching products**, **Will be changed** y **Already right**, además de una tabla con las diferencias de los 10 primeros productos. |
| **Check the result for a specific product** | Lista vacía | Busque cualquier producto por nombre o referencia para ver qué cambios exactos de características aplicarían las acciones guardadas. Aquí no se evalúan las condiciones de producto y no se guarda nada. |
| **Run** | Botón | Abre una ventana de confirmación con el resumen de cambios previstos. Al hacer clic en **Run now** comienza la ejecución por lotes (100 productos por solicitud) con barra de progreso en vivo, tiempo transcurrido y contadores de productos modificados y omitidos. |

### 3.4. History

![Historial y deshacer](https://mypresta.eu/docs/images/docs/massfeaturespro-history-undo.webp)

La pestaña **History** enumera las últimas 50 ejecuciones de la más reciente a la más antigua. Antes de modificar cualquier característica en la tienda, el módulo guarda los valores anteriores de cada producto en su historial. Si falla el guardado de ese registro de reversión, no se escribe ningún cambio en ese lote.

| Columna / Acción | Qué muestra o hace |
|---|---|
| **# / Date / Operation / Feature and value** | Identificador de la ejecución, fecha y hora de inicio, tipo de acción y resumen legible de los cambios de características aplicados. |
| **Products / Changed** | Total de productos coincidentes y cuántos se actualizaron realmente (los productos que ya cumplían el estado objetivo se omiten). |
| **Status** | Estado actual de la ejecución: running, finished, failed, reverting o undone. |
| **Report** | Abre la tarjeta de informe en la pestaña **Run** con los contadores finales de **Changed** y **Skipped** y cualquier mensaje de error. |
| **Undo** | Disponible en ejecuciones finalizadas o fallidas que hayan registrado cambios. Tras confirmar, elimina los valores añadidos por esa ejecución y restaura los sustituidos o eliminados lote por lote. Los cambios manuales realizados en esos productos después de la ejecución no se sobrescriben. |

### 3.5. Updates

![Actualizaciones del módulo](https://mypresta.eu/docs/images/docs/massfeaturespro-updates.webp)

| Campo | Al inicio | Qué hace |
|---|---|---|
| **Manual Check** | Botón | Haga clic en **Check Now** para comprobar si hay disponible una versión más reciente del módulo. |
| **Automatic Notifications** | Activado | Activa o desactiva las comprobaciones periódicas de actualización en el back office. Haga clic en **Save** para guardar los cambios. |
| **Product Page** | Enlace | Abre la página del módulo. |

## 4. Tienda (front office)

El módulo no registra ningún hook de front office ni muestra bloques o plantillas personalizadas en la tienda. Las características actualizadas se almacenan directamente en las tablas estándar de características de producto de PrestaShop, por lo que las fichas de producto y los filtros de navegación por facetas las muestran en cuanto finaliza una ejecución. No se incluye ninguna captura del front office porque el módulo no añade ninguna interfaz propia en la tienda.

## 5. Resolución de problemas

- **"The actions are not complete. Finish the Operation step."** - No hay ninguna tarjeta de acción seleccionada o una entrada activa no tiene valores elegidos ni un nombre y valor válidos para una nueva característica. Abra **Operation**, complete la entrada y haga clic en **Save and continue**.
- **"No products match the conditions."** - El árbol de filtros de **Products** (o el interruptor **Only active products**) excluye todos los productos de la tienda. Abra **Products**, ajuste o simplifique las condiciones, revise **Products match when** y haga clic en **Save and continue**.
- **"Another run is in progress. Wait until it finishes."** - Solo puede ejecutarse un proceso masivo o una reversión a la vez para proteger la integridad del catálogo. Espere a que termine el proceso activo. Si se cerró la pestaña del navegador a mitad de una ejecución, el bloqueo se libera automáticamente tras 15 minutos sin actividad y marca la ejecución bloqueada como fallida.
- **"Your session has expired. Reload the page and try again."** - El token de seguridad del back office caducó mientras la pestaña permanecía abierta. Recargue la página de configuración y repita la acción.
- **"Could not save the undo information. Nothing was changed for this batch."** - Falló la escritura en la tabla de elementos del historial, por lo que el módulo se detuvo antes de tocar las características de los productos. Compruebe los permisos de la base de datos y el espacio libre en disco, y vuelva a intentarlo.
- **"There are no features yet."** - El catálogo de la tienda aún no tiene características definidas. Haga clic en **Open Features** para crearlas en el catálogo de PrestaShop o use **Add new feature** dentro de **Add features** para crear una característica durante la ejecución.
- **Las características actualizadas no aparecen de inmediato en la tienda** - El módulo vacía la caché Smarty al finalizar cada ejecución, pero si su tienda utiliza una caché de página completa externa o un índice de búsqueda por facetas, limpie esa caché o reconstruya el índice de navegación por facetas.

## 6. Para desarrolladores

### 6.1. Descripción general

- Clase principal: `Massfeaturespro` (`massfeaturespro.php`, 245 líneas)
- Nombre técnico: `massfeaturespro`
- Versión: `1.0.0`
- Pestaña: `administration`
- Autor: `MyPresta.eu`
- Compatibilidad: `ps_versions_compliancy = array('min' => '1.7.6.0', 'max' => '9.99.99')`
- Flujo de datos: `MassfeatureproAdminBo` guarda el JSON del plan activo en `MASSFEATURESPRO_PLAN`; `MassfeatureproConditions` convierte el árbol de condiciones en IDs de producto mediante SQL; `MassfeatureproEngine::evaluate()` calcula en memoria las diferencias por producto (`remove` -> `add` -> `replace`); `MassfeatureproEngine::apply()` escribe primero las instantáneas de reversión en `massfeaturespro_history_item` y luego actualiza `feature_product`; `MassfeatureproHistory` gestiona los lotes AJAX de 100 productos tanto hacia delante como al deshacer.

### 6.2. Archivos

- `massfeaturespro.php` - clase principal del módulo, instalación/desinstalación, `ensureSchema()`, enrutamiento en `getContent()`.
- `classes/MassfeatureproAdminBo.php` - contenedor del back office, 5 pestañas, constructor HelperForm, renderizado de plantillas y cajón de ayuda.
- `classes/MassfeatureproAjax.php` - despachador AJAX con comprobación de token de administrador y 12 acciones `mfp_action`.
- `classes/MassfeatureproConditions.php` - saneamiento del árbol de condiciones, 11 definiciones de campos, constructor SQL y búsquedas de catálogo.
- `classes/MassfeatureproEngine.php` - evaluador puro de estado (`evaluate()`), escritor por lotes (`apply()`), `preview()` y `checkProduct()`.
- `classes/MassfeatureproHistory.php` - ciclo de vida de ejecuciones, bloqueo de ejecución única (`STALE_SECONDS = 900`), `forwardBatch()` y `revertBatch()`.
- `classes/MassfeatureproI18n.php` - asistente de traducción sobre la instancia activa del módulo.
- `classes/MassfeatureproPlan.php` - valores por defecto del plan, análisis POST (`operationsFromPost()`), validación y resúmenes legibles.
- `classes/MassfeatureproTemplates.php` / `MassfeatureproTemplateList.php` - CRUD y HelperList para plantillas de condiciones guardadas.
- `classes/MassfeatureproOpTemplates.php` / `MassfeatureproOpTemplateList.php` - CRUD y HelperList para conjuntos guardados de opciones de Operation.
- `lib/searchTool/searchTool.php` - proveedor de búsqueda AJAX para productos, categorías, fabricantes, proveedores, características y valores de características.
- `lib/UpdatesChecker.php` - asistente `massfeaturesproUpdate` para comprobación de actualizaciones.
- `views/templates/admin/*.tpl` - plantillas Smarty para el contenedor (`tabs.tpl`), 5 pestañas (`tab_*.tpl`), tarjetas/paneles de acción (`op_*.tpl`) y constructor de condiciones (`conditionBuilder.tpl`).
- `views/js/*.js` y `views/css/*.css` - interacción del back office, constructor de condiciones, plantillas de opciones, comprobación de un producto y estilos.

### 6.3. Controladores

No se registra ningún controlador independiente de administración ni de front office. Todas las pantallas se ejecutan a través de `AdminModules&configure=massfeaturespro`:

- Parámetro de pestaña: `mfp_tab` (`operation`, `products`, `run`, `history`, `updates`).
- Parámetros tras guardado: `mfp_saved`, `mfp_report`.
- Punto AJAX: `ajax=1&mfp_action=<accion>`, requiere `token` o `_token` (devuelve HTTP `403` si falta y `400` ante acción desconocida). Acciones admitidas: `start`, `batch`, `revert_start`, `product_check`, `op_template_list`, `op_template_save`, `op_template_load`, `op_template_delete`, `template_list`, `template_get`, `template_save`, `template_delete`.
- Punto AJAX de búsqueda: `ajax=1&searchType=<tipo>&q=<termino>` atendido por `searchToolmassfeaturespro`.

### 6.4. Hooks

No se registra ningún hook durante `install()`. El módulo no expone hooks propios ni sobrescribe `enable()` o `disable()`.

### 6.5. Overrides

El módulo no contiene ningún override de clases ni de controladores.

### 6.6. Base de datos

| Tabla | Contenido |
|---|---|
| `massfeaturespro_history` | Metadatos de ejecución: `id_history`, `date_add`, `date_upd`, `id_employee`, `operation`, `id_feature`, `feature_name`, `value`, `params`, `product_ids`, `total`, `processed`, `changed`, `skipped`, `status`, `message`. |
| `massfeaturespro_history_item` | Registro de reversión por producto y característica: `id_item`, `id_history`, `id_product`, `id_feature`, `action`, `old_values`, `new_values`. |
| `massfeaturespro_template` | Árboles de condiciones de producto guardados: `id_template`, `name`, `conditions`, `date_add`, `date_upd`. |
| `massfeaturespro_op_template` | Conjuntos guardados de opciones de Operation: `id_template`, `name`, `operations`, `date_add`, `date_upd`. |

`ensureSchema()` se ejecuta en la instalación y en la primera llamada a `getContent()` siempre que `MASSFEATURESPRO_SCHEMA` difiera de `Massfeaturespro::SCHEMA_VERSION` (`2`), añadiendo automáticamente columnas faltantes (`changed`, `skipped`, `new_values`). `uninstall()` elimina las cuatro tablas.

### 6.7. Claves de configuración y traducciones

- `MASSFEATURESPRO_PLAN` - JSON del plan actual de Operation y Products (valor inicial desde `MassfeatureproPlan::defaults()`, se elimina al desinstalar).
- `MASSFEATURESPRO_SCHEMA` - versión almacenada del esquema (`2`, se elimina al desinstalar).
- `update_massfeaturespro`, `updatev_massfeaturespro` - marcas de tiempo y versión del comprobador de actualizaciones (se eliminan al desinstalar).
- `mypresta_updates` - indicador global de notificaciones automáticas de actualización (por defecto `1`, se conserva al desinstalar).
- Las traducciones residen en `translations/{iso}.php` (se incluyen `en.php` y `pl.php`). Las cadenas de interfaz pasan por `$this->l(...)` y Smarty `{l s='...' mod='massfeaturespro'}`; las cadenas de JavaScript se entregan mediante atributos JSON `data-i18n` desde `MassfeatureproAdminBo`.

### 6.8. Extensibilidad

Como el módulo no renderiza plantillas de front office, los temas no tienen archivos de tienda que sobrescribir. Las plantillas del back office se encuentran en `views/templates/admin/` y se cargan por ruta de archivo en `Massfeaturespro::renderTemplate()` con respaldo en `module:massfeaturespro/...`.

## 7. Ayuda

Página del producto: [https://mypresta.eu/es/services/servicios-de-administracion/editor-masivo-de-caracteristicas-de-productos.html](https://mypresta.eu/es/services/servicios-de-administracion/editor-masivo-de-caracteristicas-de-productos.html)

Si necesita asistencia técnica, inicie sesión en su cuenta de cliente en [mypresta.eu](https://mypresta.eu), vaya a la página de contacto y elija **Support for paid modules**. El formulario exige haber iniciado sesión para los módulos de pago; a continuación podrá seleccionar este módulo directamente desde su historial de compras.
