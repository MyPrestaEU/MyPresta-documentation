---
title: My Migration - documentación y manual de usuario del módulo de migración PrestaShop
sidebar:
  label: My Migration - documentación y manual de usuario del módulo de migración PrestaShop
description: Manual de configuración y resolución de problemas para tiendas que ya tienen My Migration y trasladan datos de una tienda PrestaShop a otra.
---

> ⚠️ **Notice:** This is the documentación oficial del módulo de PrestaShop.
> - 🛒 **Puede encontrar la especificación comercial completa, el registro de cambios y las opciones de compra en la página oficial del producto en MyPresta.eu:** [Comprar módulo My Migration - shop to shop migration en MyPresta.eu](https://mypresta.eu/modules/administration-tools/my-migration-shop-to-shop-migration.html)
> - 🌐 **Centro de documentación oficial en línea:** [Leer la documentación interactiva en MyPresta.eu](https://mypresta.eu/docs/es/back-office-tools/my-migration-shop-to-shop-migration/)
>
> ---


## 1. Requisitos

My Migration se instala en dos tiendas: la tienda antigua de la que saca los datos y la tienda nueva a la que los lleva.

- PrestaShop 1.7.0.0 hasta PrestaShop 9. Las dos tiendas pueden tener versiones distintas, por ejemplo 1.7 en la antigua y 9 en la nueva.
- PHP 7.0 o superior y, como mínimo, la versión de PHP que exige su versión de PrestaShop.
- cURL en el servidor de la tienda nueva. Si falta cURL, el módulo lee la tienda antigua con la lectura de direcciones de PHP (`allow_url_fopen`). Si faltan los dos, la importación queda bloqueada.
- La extensión Zip es necesaria para crear, subir y descargar paquetes, para instalar plugins y para descargar una copia de seguridad en un solo zip. La conexión directa entre las tiendas funciona sin Zip.
- Se recomienda un límite de memoria de PHP de 256M o más y un tiempo máximo de ejecución de al menos 30 segundos.
- La misma versión de My Migration en las dos tiendas. Una versión distinta aparece como aviso antes de importar.
- No necesita ningún otro módulo.
- Si los servidores no pueden conectarse entre sí, los datos se trasladan con un archivo de paquete que usted descarga en la tienda antigua y sube en la nueva.

La importación avanza en lotes pequeños, por lo que un catálogo grande no choca con el límite de tiempo de PHP. Tarda más cuantos más productos, imágenes y pedidos haya. Las imágenes y los archivos se envían en lotes más pequeños que los registros. La tienda nueva necesita espacio libre en disco para las imágenes y los archivos de la antigua. La comprobación previa compara el espacio libre con el tamaño de los datos que se van a transferir.

## 2. Instalación

1. En las dos tiendas abra **Módulos** y luego **Gestor de módulos**.
2. Suba el zip del módulo y haga clic en **Instalar**.
3. Haga clic en **Configurar** en **My Migration**. La primera página pregunta por el rol de la tienda.

My Migration no añade ninguna entrada al menú de la izquierda. Todo el trabajo se hace en la página de configuración. La instalación no vacía la caché de la tienda.

![Elección del rol](https://mypresta.eu/docs/images/docs/mymigration-role-choose.webp)

Para desactivar el módulo use el interruptor del **Gestor de módulos**. Mientras está desactivado, las redirecciones 301 creadas por una importación no funcionan, y los clientes y empleados que siguen con una contraseña de la tienda antigua no pueden iniciar sesión.

Para eliminarlo haga clic en **Desinstalar** y confirme. La desinstalación borra el rol, la conexión, los mapeos, el historial de importaciones, los datos para revertir, las redirecciones 301 y la configuración de los plugins. La dirección de lectura de la tienda antigua deja de funcionar porque se elimina su token. Los datos ya importados se quedan en la tienda. Las copias de seguridad, los paquetes, los paquetes subidos y los plugins instalados se quedan en el servidor. Las reglas de transformación y el ajuste de comprobación de actualizaciones también se conservan. Al instalar de nuevo, el módulo empieza sin rol y con el historial vacío. Las importaciones anteriores ya no se pueden revertir.

## 3. Configuración y trabajo diario

Las capturas de pantalla son de un back office en inglés. En el texto aparecen los rótulos que usted ve en el back office en español.

Una migración siempre lleva los datos de la tienda A (origen) a la tienda B (destino). El proceso completo es este:

1. En las dos tiendas abra **Configurar** y elija el rol. La tienda antigua es **Esta tienda es el origen** y la nueva es **Esta tienda es el destino**.
2. En la tienda de origen abra **Conexión**, active **API de lectura**, haga clic en **Guardar** y copie la **Dirección de lectura**.
3. En la tienda de destino abra **Conexión**, pegue la dirección y haga clic en **Conectar**. Si las tiendas no se ven, cree un paquete en la tienda de origen en **Exportar paquete**, descárguelo y súbalo en la tienda de destino en **O usar un archivo de paquete**.
4. En la tienda de destino abra **Mapeo**. Decida solo sobre lo que no se emparejó automáticamente: idiomas, monedas y tiendas.
5. Opcional: abra **Reglas** y añada cambios que deban aplicarse durante la importación, por ejemplo multiplicar precios.
6. Abra **Alcance**. Elija los datos, los filtros y las opciones. Haga clic primero en **Ejecutar simulacro**. Muestra lo que pasaría y no cambia nada.
7. Haga clic en **Iniciar importación**. La pestaña **Importar** muestra el progreso. Manténgala abierta hasta que termine el trabajo.
8. Revise el informe y los errores. Reintente los registros fallidos. Si algo salió mal, revierta la importación desde **Importar** o **Historial**.
9. Al terminar, desactive la **API de lectura** en la tienda de origen.

La tienda de origen nunca se modifica. Solo la tienda de destino escribe datos. El proceso termina con los datos en la tienda de destino, un informe en **Historial** y, si deja activado **Crear redirecciones 301**, redirecciones de las direcciones antiguas a las páginas nuevas.

### 3.1 Rol de la tienda

Abra **Módulos**, **Gestor de módulos**, **My Migration**, **Configurar**. Mientras no haya rol, la barra superior muestra **Rol** con **Seleccionado: No seleccionado** y la página muestra dos tarjetas.

| Opción | Al inicio | Qué hace |
|---|---|---|
| **Esta tienda es el origen** | sin elegir | La tienda DESDE la que se muda. El módulo publica una dirección privada de solo lectura, protegida por un token secreto. A través de ella la tienda de destino lee el catálogo, los clientes, los pedidos, la configuración y los archivos (imágenes de productos, adjuntos, logotipos). En esta tienda no se borra, modifica ni bloquea nada. Elíjala en la tienda actual (antigua) cuando deba seguir funcionando sin cambios durante la migración. |
| **Esta tienda es el destino** | sin elegir | La tienda A la que se muda. Recoge los datos y los archivos y los guarda aquí. Usted pega la dirección de la tienda de origen y el módulo comprueba la conexión. Idiomas, monedas, tiendas, transportistas y estados se emparejan con lo que ya existe, así nada se duplica. Usted elige qué transferir, hasta tipos de datos individuales, e inicia la importación. Avanza en lotes pequeños y se puede pausar, reanudar y revertir. |

Haga clic en **Guardar rol**. La página muestra **Rol guardado.** y abre la pestaña **Instrucciones**. Si hace clic en **Guardar rol** sin elegir una tarjeta, aparece **Elige si esta tienda es el origen o el destino.**

Debajo de las tarjetas, el recuadro **Cómo funciona una migración** muestra los cuatro pasos: instalar el módulo en las dos tiendas, conectar, mapear y elegir el alcance, importar.

Para cambiar el rol más tarde, haga clic en el recuadro **Rol** de la barra superior. El módulo pregunta **Cambiar el rol borra la conexión guardada. ¿Continuar?** Cambiar el rol borra la conexión y el mapeo guardados. Los datos ya importados se quedan.

### 3.2 Barra superior y ayuda

La barra superior muestra el nombre del módulo, el recuadro **Rol** y las pestañas del rol elegido. **Actualizaciones** está siempre a la derecha. En la tienda de destino, un punto verde junto a **Conexión**, **Mapeo** e **Importar** indica que el paso está hecho.

Cada pestaña tiene el botón **Ayuda** en la esquina inferior derecha. Abre un panel con las secciones **Qué hace esta página** y **Qué configurar** para la pestaña abierta. La línea bajo la barra describe la pestaña en una frase.

### 3.3 Tienda de origen: Instrucciones

![Instrucciones en la tienda de origen](https://mypresta.eu/docs/images/docs/mymigration-source-instructions.webp)

La **Lista de verificación para la tienda de origen** muestra el estado de cada paso: **Rol seleccionado: origen**, **Activar la API de lectura** (con **La API está activada** cuando está hecho), **Copiar la dirección de lectura**, **Opcional: compartir la clave de contraseñas** y **Cambiar a la tienda de destino**. El botón **Abrir Conexión** lleva al paso siguiente.

Debajo, la página explica qué se transfiere, qué hacer antes de empezar, las herramientas adicionales, qué no se transfiere, cómo funciona la reversión y qué hacer después de importar. Los mismos temas se describen en los capítulos 3.7 a 3.13 de este manual.

### 3.4 Tienda de origen: Conexión

![Conexión en la tienda de origen](https://mypresta.eu/docs/images/docs/mymigration-source-connection.webp)

Este formulario decide si la tienda de destino puede leer los datos de esta tienda.

| Campo | Al inicio | Qué hace |
|---|---|---|
| **API de lectura** | No | Permite a la tienda de destino leer los datos de esta tienda. Desactívela al terminar la migración. Mientras está desactivada, la tienda de destino no puede conectarse ni continuar una importación. |
| **Compartir la clave de contraseña** | No | La tienda de destino comprueba las contraseñas antiguas con esta clave, así clientes y empleados conservan sus contraseñas. Actívela si las cuentas deben funcionar con la contraseña antigua. Si está desactivada, en la tienda nueva clientes y empleados deben usar la recuperación de contraseña. |
| **Dirección de lectura** | rellenada tras la instalación | La dirección que se pega en la tienda de destino. **Copiar** la pone en el portapapeles. Contiene un token secreto. Compártala solo con la tienda de destino. |
| **Renovar dirección** | un botón | Crea un token nuevo. La dirección antigua deja de funcionar al instante. La página muestra **Dirección renovada. Cópiala de nuevo.** Pegue la nueva dirección en la tienda de destino. |

Haga clic en **Guardar**. La página muestra **Configuración guardada.** Si la tienda de origen está en modo mantenimiento, añada la IP del servidor de destino en **Parámetros de la tienda**, **Configuración**, **Mantenimiento**.

### 3.5 Tienda de origen: Exportar paquete

![Exportar paquete](https://mypresta.eu/docs/images/docs/mymigration-source-export-package.webp)

Use un paquete cuando el servidor de destino no pueda llegar a la tienda de origen, por ejemplo una tienda en un ordenador local o detrás de un cortafuegos. Un paquete es un zip con los datos y los archivos de esta tienda. Se escribe en pasos pequeños, por lo que funciona también con tiendas grandes.

**Datos a transferir** funciona igual que en la pestaña **Alcance** de la tienda de destino (capítulo 3.11): **Toda la tienda**, grupos y **Detalles** con tipos de datos individuales. Los **Filtros de exportación** también son los mismos. Idiomas y monedas se incluyen siempre.

Haga clic en **Crear paquete**. La página muestra **Se está creando el paquete.** y una barra de progreso. Mantenga la página abierta hasta que aparezca **El paquete está listo**.

![Paquete listo](https://mypresta.eu/docs/images/docs/mymigration-source-package-ready.webp)

| Elemento | Qué hace |
|---|---|
| **Descargar** | Descarga el zip. Súbalo en la tienda de destino en **Conexión**, **O usar un archivo de paquete**. |
| **Paquetes** | Todos los paquetes creados, con **Fecha**, **Estado**, **Registros** y **Tamaño**. |
| **Abrir** | Muestra el progreso o el resultado de ese paquete. |
| **Eliminar** | Tras la pregunta **¿Eliminar el paquete?** borra los archivos del paquete del servidor. |

Si falta la extensión Zip, el módulo deja el paquete como carpeta en el servidor y muestra **El paquete es una carpeta**. Copie esa carpeta al servidor de destino (por ejemplo por FTP) e indique su ruta en la tienda de destino.

Si hace clic en **Crear paquete** sin datos elegidos, aparece **Selecciona al menos un tipo de dato para transferir.**

### 3.6 Tienda de origen: Plugins

![Plugins](https://mypresta.eu/docs/images/docs/mymigration-source-plugins.webp)

Un plugin añade datos que PrestaShop no tiene de serie, por ejemplo los datos de un módulo de terceros. El mismo plugin debe estar instalado y activado en las dos tiendas.

| Elemento | Qué hace |
|---|---|
| **Subir un plugin (.zip)** | Instala un plugin desde un zip. El módulo avisa antes de que un plugin es código PHP que se ejecuta con los mismos permisos que la tienda. Instale solo plugins de MyPresta.eu o de un desarrollador de confianza y haga antes una copia de seguridad. |
| **Comprobar el catálogo de plugins** | Descarga la lista de plugins de MyPresta.eu. Los plugins instalables aparecen en **Disponible para instalar** con el botón **Instalar**. Una versión más nueva muestra **Actualizar**. Antes de la primera comprobación aparece **El catálogo aún no se ha comprobado.** |
| **Transferencia activada** / **Transferencia desactivada** | Activa o desactiva los datos del plugin. En la tienda de origen significa exportarlos, en la de destino importarlos. |
| **Configuración del plugin** | Abre la configuración del plugin, si la tiene. Si no, muestra **Este plugin no tiene configuración.** |
| **Desinstalar el plugin** | Borra los archivos del plugin del servidor. Los datos guardados por importaciones anteriores se quedan en la tienda, pero este plugin ya no puede usarse para revertir. |

Todos los botones funcionan sin recargar la página. El recuadro **¿Necesita migrar un conjunto de datos no estándar?** lleva a **Contáctenos** cuando necesite un plugin para sus datos.

### 3.7 Tienda de destino: Instrucciones

![Instrucciones en la tienda de destino](https://mypresta.eu/docs/images/docs/mymigration-target-instructions.webp)

La **Lista de verificación para la tienda de destino** muestra **Rol seleccionado: destino**, **Conectar con el origen**, **Emparejar idiomas, monedas y tiendas**, **Elegir el alcance y las opciones** y **Ejecutar la importación**. Cada paso tiene un botón que abre su pestaña. Verde significa hecho.

La página explica además:

- **Qué se transfiere**: los archivos viajan con sus registros: imágenes y miniaturas de productos, adjuntos, archivos de productos virtuales, imágenes de categorías, marcas, proveedores y tiendas, imágenes CMS, archivos de personalización y archivos del servicio al cliente.
- **Antes de empezar**: copia de seguridad completa de la tienda de destino, la misma versión del módulo en las dos tiendas, el servidor de destino debe llegar al origen y debe haber espacio en disco.
- **No se transfiere**: plantillas, archivos de módulos y datos de otros módulos (salvo que un plugin los gestione), secretos de la configuración (contraseñas SMTP y de pago, claves API, dominios de la tienda). Las contraseñas de clientes y empleados sí se transfieren. Un cliente cuyo correo ya existe en el destino se omite, no se reemplaza.
- **Después de la importación**: revise los errores y reintente los registros fallidos, vacíe la caché, reconstruya el índice de búsqueda, regenere las miniaturas si cambió los tamaños de imagen, descargue el archivo de redirecciones y desactive la API del origen.

### 3.8 Tienda de destino: Conexión

![Conexión en la tienda de destino](https://mypresta.eu/docs/images/docs/mymigration-target-connection.webp)

La sección **Tienda de origen** conecta esta tienda con el origen.

| Campo | Al inicio | Qué hace |
|---|---|---|
| **Dirección de origen** | vacío | Pegue la dirección copiada en la tienda de origen (pestaña **Conexión**). Debe empezar por http:// o https://. |
| **Verificar el certificado SSL** | Sí | Déjelo activado. Desactívelo solo si el origen tiene un certificado autofirmado o caducado y confía en la conexión. |

Haga clic en **Conectar**. El módulo lee el resumen del origen: versión de PrestaShop, idiomas, monedas, tiendas y número de registros. La página muestra **Conectado.** y un recuadro verde con el nombre de la tienda, la versión de PrestaShop y **Los datos están listos para importarse.** Antes de la primera conexión el recuadro muestra **No conectado**.

La sección **O usar un archivo de paquete** es el segundo camino:

| Campo | Al inicio | Qué hace |
|---|---|---|
| **Archivo de paquete (zip)** | vacío | El zip creado en la tienda de origen en **Exportar paquete**. Los archivos grandes se envían por partes, así que el límite de subida de PHP no importa. Al terminar la subida aparece **Subido. Pulsa Usar este paquete.** |
| **Ruta en el servidor** | vacío | En lugar de subirlo: la ruta completa de un zip de paquete o de una carpeta de paquete descomprimida que usted haya colocado en este servidor (por ejemplo por FTP). |

Haga clic en **Usar este paquete**. La página muestra **Conectado.** A partir de ahora el paquete es el origen de la importación.

### 3.9 Tienda de destino: Mapeo

![Mapeo](https://mypresta.eu/docs/images/docs/mymigration-target-mapping.webp)

El mapeo empareja los idiomas, monedas y tiendas del origen con los que ya existen aquí, para que la importación no cree duplicados. Los elementos con el mismo código ISO se emparejan automáticamente y no aparecen en la lista. Cuando todo está emparejado, la página muestra **Todo está asociado**.

Lo que no se pudo emparejar aparece en el formulario **Elementos a emparejar**:

| Campo | Al inicio | Qué hace |
|---|---|---|
| **Idiomas** | **Crear** | Elija un idioma existente de esta tienda o **Crear** para añadirlo durante la importación. |
| **Divisas** | **Crear** | Elija una moneda existente o **Crear** para añadirla. |
| **Tiendas**, **Método** | **Vincular a una tienda existente** | **Vincular a una tienda existente** escribe los datos de la tienda de origen en la tienda elegida en **Tienda de destino**. **Crear una tienda nueva** añade una tienda nueva durante la importación. |
| **Dominio**, **Dominio SSL**, **Ruta** | vacío | Solo con **Crear una tienda nueva**. Escriba el dominio solo cuando cree una tienda nueva. |

Haga clic en **Guardar**. La página muestra **Mapeo guardado.** y abre **Alcance**.

**Todos los mapeos** muestra cada pareja de idiomas, monedas, tiendas, grupos de clientes, estados de pedido, transportistas, grupos de reglas de impuestos y perfiles de empleados. **Emparejados** significa que se usa un elemento existente de esta tienda. **Se creará** significa que el elemento se añade durante la importación.

**Coincidencias guardadas** es la memoria del módulo. Recuerda qué registro del origen corresponde a qué registro de esta tienda. Así evita duplicados y mantiene las relaciones, por ejemplo un pedido sigue con su cliente.

| Botón | Qué hace |
|---|---|
| **Borrar coincidencias con registros existentes** | Olvida las coincidencias con registros que ya existían aquí. Los registros creados por importaciones anteriores y su reversión no se ven afectados. La próxima importación los vuelve a emparejar. Úselo cuando falte un registro o una importación omitió algo que no debía. |
| **Borrar todas las coincidencias guardadas** | Olvida todas las coincidencias de este origen, también con registros creados por importaciones anteriores. Esas importaciones ya no se pueden revertir y la siguiente vuelve a añadir los registros, así que puede haber duplicados. Úselo solo para empezar de cero. |

Tras ambos botones la página muestra **Asociaciones guardadas borradas.**

La sección **Perfiles sin permisos** aparece cuando perfiles de empleados de esta tienda no tienen permisos, por ejemplo después de una reversión anterior. Sus empleados no pueden entrar en el back office. **Copiar permisos del origen** copia los permisos de los perfiles correspondientes del origen en estos perfiles vacíos. Los perfiles que ya tienen permisos y el perfil de administrador no cambian. La página indica a cuántos perfiles se copiaron los permisos.

### 3.10 Tienda de destino: Reglas

![Reglas](https://mypresta.eu/docs/images/docs/mymigration-target-rules.webp)

Las reglas cambian valores durante la importación. Se aplican a cada registro justo antes de guardarlo en esta tienda, en el orden de la lista.

Haga clic en **Añadir una regla** y complete la entrada:

| Campo | Al inicio | Qué hace |
|---|---|---|
| casilla | marcada | La regla se aplica. Desmárquela para conservar la regla sin aplicarla. |
| **Tipo de dato** | - | Qué datos cambia la regla, por ejemplo productos o clientes. |
| **Se aplica a** | **Columna** | **Columna** cambia un campo del registro. **Texto traducido** cambia un texto en todos los idiomas, por ejemplo el nombre de un producto. |
| **Campo** | vacío | El nombre del campo. La lista sugiere los campos de esta tienda para el tipo de dato elegido. |
| **Operación** | **Establecer en** | Qué hacer con el valor. |
| **Valor** | vacío | El valor de la operación. |

| Operación | Valor | Efecto |
|---|---|---|
| **Establecer en** | **Nuevo valor** | Sustituye el valor por el que usted escribe. |
| **Reemplazar texto** | **Buscar**, **Reemplazar con** | Sustituye un fragmento de texto. |
| **Añadir delante** | **Texto** | Añade texto al principio, por ejemplo un prefijo de la referencia. |
| **Añadir detrás** | **Texto** | Añade texto al final. |
| **Multiplicar por** | **Factor, p. ej. 1.23** | Multiplica un número, por ejemplo un precio. |
| **Redondear** | **Decimales, p. ej. 2** | Redondea un número. |
| **Cambiar valor** | **antiguo=nuevo; antiguo2=nuevo2** | Cambia los valores indicados por otros. |
| **Omitir el registro si coincide** | **Expresión regular** | No importa un registro cuyo valor coincide. Estas reglas miran los valores originales. |

Haga clic en **Guardar reglas**. La página muestra **Reglas guardadas.** El icono de papelera elimina una regla. **Exportar reglas** guarda las reglas en un archivo e **Importar reglas** lee ese archivo en otra tienda. Un archivo sin reglas muestra **Este archivo no contiene reglas.** Un simulacro muestra ejemplos de lo que cambia cada regla.

### 3.11 Tienda de destino: Alcance

La pestaña **Alcance** decide qué se transfiere e inicia la importación. Sin conexión muestra **Conecte primero la tienda de origen.**

#### 3.11.1 Comprobaciones antes de la importación

![Comprobaciones y datos a transferir](https://mypresta.eu/docs/images/docs/mymigration-target-scope-data.webp)

**Comprobaciones antes de la importación** revisa este servidor y el origen: versión de PHP, límite de memoria, tiempo máximo de ejecución, cURL, Zip, permisos de escritura de las carpetas (img, upload, download y la carpeta de datos del módulo), espacio libre frente a los datos a transferir, modo estricto de la base de datos, versiones de PrestaShop, versión del módulo en el origen, plugins en el origen y tiempo de respuesta del origen. Una marca verde está bien, una amarilla es un aviso, una roja bloquea la importación. **Comprobar de nuevo** repite la prueba. Una comprobación fallida bloquea la importación. Aun así puede ejecutar un simulacro.

#### 3.11.2 Datos a transferir

| Campo | Al inicio | Qué hace |
|---|---|---|
| **Toda la tienda** | No | Todos los datos de la tienda. Desactívelo para elegir grupos. |
| **Catálogo** | No | Productos, categorías, marcas, características, atributos e imágenes. |
| **Almacenes** | No | Existencias, almacenes, ubicaciones y pedidos de suministro. |
| **Envío** | No | Transportistas, zonas, países e impuestos. |
| **CMS** | No | Categorías de contenido, páginas y sus imágenes. |
| **Clientes** | No | Cuentas, grupos y direcciones. |
| **Reglas de carrito y precios** | No | Cupones, precios específicos y descuentos de grupo. |
| **Personalización** | No | Campos de personalización de productos y entradas de los clientes. |
| **Pedidos** | No | Pedidos, estados, facturas rectificativas y devoluciones. |
| **Empleados** | No | Cuentas del back office y perfiles de permisos. |
| **Multitienda** | No | Grupos de tiendas, tiendas y sus URL. |
| **Configuración** | No | Configuración, SEO, contactos, módulos y webservice. |
| **Módulos** | No | Datos de otros módulos instalados en las dos tiendas: suscriptores del boletín, opiniones de productos y listas de deseos. |
| **Funciones no predeterminadas** | No | Datos añadidos por plugins. El mismo plugin debe estar en la tienda de origen. El grupo aparece cuando un plugin está activado. |

**Detalles** abre un grupo para marcar tipos de datos individuales. **Tipos de datos seleccionados** cuenta los marcados. Idiomas y monedas se transfieren siempre. Los tipos que necesita otro tipo elegido se añaden automáticamente. Los grupos marcados **Incluido** los requiere **Pedidos**: un pedido remite a su cliente, direcciones, productos, transportistas y campos de personalización, por eso esos grupos quedan bloqueados mientras **Pedidos** esté activado. Desactive **Pedidos** para elegirlos libremente. Sin nada marcado aparece **Selecciona al menos un tipo de dato para transferir.**

#### 3.11.3 Configuración de un grupo

El icono de engranaje junto a un grupo abre **Configuración de este alcance**. Estas opciones cambian cómo se importan tipos de datos concretos:

| Campo | Al inicio | Qué hace |
|---|---|---|
| **Importar como inactivo** | No | Productos, categorías, páginas CMS, reglas de carrito, transportistas y cuentas de clientes y empleados se crean desactivados, para revisarlos antes de que sean visibles o utilizables. |
| **Contraseñas** | **Mantener las contraseñas antiguas** | Clientes y empleados. **Mantener las contraseñas antiguas** conserva los hashes, y las contraseñas antiguas funcionan si se comparte la clave. **Forzar el restablecimiento de contraseña** bloquea las antiguas y cada persona debe recuperar su contraseña. |
| **Cuando el correo electrónico ya existe aquí** | **Informar de un error y no reemplazarla** | Clientes y empleados. **Asociarla con la cuenta existente** une la cuenta del origen con la de esta tienda. **Omitirla en silencio** la omite sin error. |
| **Consentimiento de boletín y ofertas** | **Mantener el consentimiento** | **Borrar el consentimiento** lo elimina y los clientes deben aceptar de nuevo (RGPD). |
| **Prefijo de correo electrónico** | vacío | Se añade delante de cada correo nuevo de cliente, por ejemplo "test-" en una tienda de pruebas, para que ninguna persona real reciba mensajes. Déjelo vacío para conservar los correos. |
| **Omitir direcciones eliminadas** | Sí | Las direcciones borradas por el cliente o la tienda (quedan en la base de datos solo por pedidos antiguos) no se importan. |
| **Omitir productos sin referencia** | No | Los productos con la referencia vacía no se importan. |
| **Solo la imagen de portada** | No | Solo se importa la portada de cada producto. Más rápido y más ligero. |
| **Omitir precios caducados** | Sí | Los precios específicos cuya fecha de fin ya pasó no se importan. |
| **Cantidades** | **Importar las cantidades** | **Establecer todas las cantidades a cero** crea las existencias a cero. |
| **Adjuntar bajo el ID de categoría** | vacío | Las categorías que en el origen cuelgan directamente de Inicio se colocan bajo esta categoría. Déjelo vacío para colgarlas de Inicio. |
| **Omitir reglas de carrito caducadas** | Sí | Las reglas de carrito cuya fecha de fin ya pasó no se importan. |
| **Cuando la referencia del pedido ya está en uso** | **Informar de un error y omitir el pedido** | **Importarlo con una referencia modificada** importa el pedido con otra referencia. |
| **Crear registros faltantes** | Sí | Zonas, países, provincias e impuestos. Desactivado, solo se emparejan registros que ya existen aquí. No se crea nada nuevo y la configuración de esta tienda no cambia. |
| **No importar perfiles SuperAdmin** | Sí | El perfil SuperAdmin del origen se empareja con el SuperAdmin de esta tienda. Nunca se crea, modifica ni sobrescribe. |
| **No importar empleados SuperAdmin** | Sí | Las cuentas con perfil SuperAdmin en el origen se omiten, para que ningún administrador se reemplace o se añada por error. El empleado que ejecuta la importación nunca cambia. |
| **Nunca sobrescribir estos ajustes** | lista de ajustes protegidos | Un nombre por línea, * equivale a cualquier texto. La importación nunca cambia estos ajustes: servidor de correo, correo de la tienda, idioma, moneda y país por defecto, claves de pago y API. |

Las opciones marcadas **Protección** protegen cuentas y ajustes de esta tienda. Al desactivar una, el módulo pregunta **¿Desactivar esta protección?** Haga clic en **Desactivarla** solo si conoce el efecto y tiene una copia de seguridad.

#### 3.11.4 Funciones no predeterminadas

![Plugins en la pestaña Alcance](https://mypresta.eu/docs/images/docs/mymigration-target-scope-plugins.webp)

Este recuadro lista los plugins de esta tienda y su estado en la tienda de origen, por ejemplo **Tienda de origen: el plugin está instalado**, **Tienda de origen: otra versión del plugin** o **Tienda de origen: el plugin NO está instalado o no está activado, por lo que no hay nada que importar.** Los botones funcionan como en la pestaña **Plugins** (capítulo 3.6). Al activar un plugin que el origen no tiene, el módulo pregunta antes. Puede elegir **Activar de todos modos**, pero no se transfiere nada hasta que la tienda de origen tenga el plugin.

#### 3.11.5 Filtros de exportación

![Filtros de exportación](https://mypresta.eu/docs/images/docs/mymigration-target-scope-filters.webp)

Los filtros se aplican en la tienda de origen, así que solo se envían los registros que coinciden y sus archivos. Un campo vacío no filtra.

| Campo | Al inicio | Qué hace |
|---|---|---|
| **Pedidos desde** | vacío | Solo pedidos realizados ese día o después. También se omiten facturas rectificativas, devoluciones, hilos de servicio al cliente y movimientos de stock de otros pedidos. |
| **Pedidos hasta** | vacío | Solo pedidos realizados ese día o antes. |
| **Solo productos activos** | No | Omite los productos desactivados con sus combinaciones, imágenes, archivos y precios. |
| **Productos modificados desde** | vacío | Solo productos modificados ese día o después. |
| **Solo categorías de la tienda de origen** | ninguna | Solo se importan los productos asignados a las categorías marcadas de la tienda de origen, con sus imágenes, combinaciones y precios. Las subcategorías se incluyen automáticamente. Los pedidos y carritos que apuntan a productos omitidos se importan sin ese vínculo. Use **Buscar categorías**, **Expandir todo**, **Contraer todo** y **Borrar**. Déjelo vacío para todas las categorías. |

#### 3.11.6 Opciones de la importación

![Opciones de la importación](https://mypresta.eu/docs/images/docs/mymigration-target-scope-options.webp)

El recuadro **Cómo funciona la reversión** recuerda lo que una reversión puede y no puede deshacer (capítulo 3.12).

| Campo | Al inicio | Qué hace |
|---|---|---|
| **Importar solo los elementos faltantes** | No | Añade solo lo que aún no existe en esta tienda. Lo que ya está (misma referencia, nombre, correo o número de pedido) se empareja y no se toca, igual que sus imágenes, combinaciones y direcciones. En este modo se ignora **Sobrescribir registros existentes**. |
| **Crear redirecciones 301** | Sí | Las direcciones antiguas de productos, categorías, páginas CMS, marcas y proveedores de la tienda de origen redirigen a las nuevas de esta tienda, así los buscadores y los enlaces antiguos siguen funcionando. Se crean al final de la importación y una reversión las elimina. |
| **Hacer copia de seguridad primero** | Sí | Antes del primer registro se guardan en un archivo las tablas que tocará la importación, y se aparta una copia de cada archivo que se sobrescriba. Una reversión devuelve los archivos, y la copia se descarga en **Historial**. En tiendas grandes añade tiempo y espacio en disco. Una copia completa de toda la tienda sigue siendo lo más seguro. |
| **Omitir IDs que ya existen** | No | Para cada elemento, la importación comprueba si esta tienda ya tiene uno con el mismo ID. Si es así, no se importa y el existente lo sustituye en las relaciones. Útil si traslada datos en varias rondas y quiere mantener la numeración. |
| **Conservar IDs originales** | No | Mantiene los ID de la tienda de origen (productos, clientes, pedidos, categorías, etc.), por ejemplo al trasladar una tienda cuando la numeración importa. Funciona mejor en una tienda vacía. Si un ID está ocupado, el registro recibe un ID nuevo y la importación lo anota. Idiomas, monedas, tiendas, las categorías raíz e inicio y los elementos emparejados mantienen los ID de esta tienda. |
| **Sobrescribir registros existentes** | No | Desactivado: los registros que ya existen se conservan y se omiten. Activado: se reemplazan con los datos del origen. Una reversión restaura los valores anteriores, pero no los archivos sobrescritos. |
| **Tamaño del lote** | 20 registros | Registros por petición (1-100). Redúzcalo en un servidor lento. Imágenes y archivos usan siempre lotes más pequeños. |

**Ejecutar simulacro** muestra lo que se crearía, emparejaría, omitiría o quedaría en conflicto, sin cambiar nada. **Iniciar importación** inicia la importación real y abre la pestaña **Importar**. Si una comprobación falló, aparece **Algunas comprobaciones fallaron. Corrígelas (ver las comprobaciones encima de las opciones) o ejecuta primero una simulación.**

### 3.12 Tienda de destino: Importar

![Importación e informe](https://mypresta.eu/docs/images/docs/mymigration-target-import.webp)

La pestaña **Importar** muestra el trabajo: **Simulacro** o **Importar**, el estado, la barra de progreso y el **Plan de importación** con todos los tipos de datos en orden de importación. **requerido por** indica por qué se añadió un tipo. Un símbolo de aviso con un número señala problemas en ese tipo. Haga clic en él para verlos.

| Botón | Qué hace |
|---|---|
| **Pausar** / **Reanudar** | Detiene y continúa el trabajo. Si la página se cierra o se pierde la conexión, aparece **Se perdió la conexión con el back office. Reanuda la importación.** Abra de nuevo la pestaña y haga clic en **Reanudar**. |
| **Revertir** | Abre **¿Revertir esta importación?** con las listas **Se eliminarán (creados por esta importación)** y **Se restaurarán al estado anterior a la importación**. Confirme con **Revertir**. Una barra de progreso muestra el trabajo y termina con **Reversión finalizada**. |
| **Continuar reversión** | Aparece cuando una reversión se interrumpió y la continúa. |
| **Reintentar registros fallidos** | Vuelve a enviar solo los registros que terminaron con error. Si no hay, aparece **No hay registros fallidos para reintentar.** |

**Errores** lista los problemas con el tipo de dato y el motivo, por ejemplo que un correo ya existe en esta tienda. **Avisos de ID** lista los registros que no pudieron mantener su ID original porque estaba ocupado. Las relaciones se mantuvieron.

Cómo funciona la reversión:

- Elimina los registros que creó la importación.
- Los registros que la importación cambió o eliminó en datos existentes (posible con **Sobrescribir registros existentes**) vuelven a su estado anterior.
- Los registros que existían antes y no se tocaron, y los datos añadidos después, se quedan como están.
- Un registro del que depende algo ajeno a la importación (por ejemplo un producto de un pedido recibido después) se conserva y se anota.
- La reversión no restaura los archivos sobrescritos (por ejemplo imágenes). **Hacer copia de seguridad primero** los guarda y **Restaurar copia de seguridad** los devuelve.

Al terminar aparece el informe: **Informe de simulacro** o **Informe de importación**, con **Duración** y las fichas **Registros procesados**, **Creados** (**Se crearían**), **Emparejados con existentes** (**Se emparejarían**), **Actualizados**, **Omitidos** (**Se omitirían**), **Conflictos** y **Errores**. Cada grupo tiene una tabla por tipo de dato.

| Elemento | Qué hace |
|---|---|
| **Iniciar la importación real con esta configuración** | Tras un simulacro, inicia la importación real con los mismos datos y opciones. |
| **Redirecciones (CSV)** | Descarga la lista de direcciones antiguas y nuevas. |
| **Redirecciones 301** | Muestra cuántas redirecciones están **Activas** o **Desactivadas**. **Desactivar** y **Activar** lo cambian. Los enlaces .htaccess y nginx descargan las redirecciones como reglas de servidor. |
| **Ejemplos de valores modificados por sus reglas** | Muestra algunos valores antes y después de cada regla. |
| **Verificación** | **Ejecutar verificación** compara el número de registros y sus valores con el origen, y busca pedidos sin cliente, imágenes y archivos que faltan y productos sin categoría. El resultado es **Todas las comprobaciones superadas**, **Requiere revisión** o **Problemas encontrados**. **Ejecutar de nuevo** la repite. |
| **Nueva importación** | Abre **Alcance** para la siguiente importación. |

### 3.13 Tienda de destino: Historial

![Historial](https://mypresta.eu/docs/images/docs/mymigration-target-history.webp)

**Historial de importaciones** lista cada importación, la más reciente primero, con **Fecha**, **Origen**, **Estado**, **Registros**, **Errores**, **Duración** y **Acciones**. Un simulacro aparece marcado como **Simulacro**. La lista muestra también **ID originales conservados** y **Filtros de exportación utilizados** cuando se usaron. Sin importaciones la página muestra **Aún no hay importaciones**.

| Acción | Qué hace |
|---|---|
| **Ver informe** | Muestra el informe de esa importación, como en la pestaña **Importar**. |
| **Revertir** | Revierte la importación con la misma lista y pregunta que en la pestaña **Importar**. |
| **Copia de seguridad** | Descarga la copia de seguridad de esa importación (creada con **Hacer copia de seguridad primero**). |
| **Restaurar copia de seguridad** | Abre **¿Restaurar la tienda desde la copia de seguridad?** con la lista de tablas. Esas tablas vuelven a su estado anterior a la importación. Todo lo añadido o cambiado en ellas después (por ejemplo pedidos o clientes nuevos) se pierde, y los registros de esta importación se eliminan. Los archivos sobrescritos se devuelven. No se puede deshacer. Haga clic en **Restaurar**. El trabajo termina con **Restauración finalizada**. |
| **Eliminar** | Pregunta **¿Eliminar del historial?** La entrada desaparece y la importación ya no se puede revertir. Los datos importados se quedan en la tienda. La página muestra **Eliminado del historial.** Una importación en curso no se puede eliminar. |

Estados: **En curso**, **Pausado**, **Completado**, **Fallido**, **Revirtiendo**, **Revertido**.

### 3.14 Actualizaciones

![Actualizaciones](https://mypresta.eu/docs/images/docs/mymigration-updates.webp)

La pestaña **Actualizaciones** consulta en MyPresta.eu si hay una versión más nueva del módulo. **Notificaciones automáticas** activa o desactiva el aviso de nueva versión en el back office. Haga clic en **Guardar** para conservar la elección. **Comprobar ahora** consulta al instante y muestra **¡El módulo está actualizado!** o **¡Nueva versión disponible!** La consulta solo informa de la versión. El nuevo paquete lo descarga e instala usted.

## 4. Front office

My Migration no muestra nada a los clientes en la ficha de producto, el carrito ni la cuenta.

Tras una importación con **Crear redirecciones 301**, un cliente o un buscador que abre una dirección antigua de la tienda de origen (producto, categoría, página CMS, marca o proveedor) llega a la página nueva de esta tienda. Puede desactivar y activar estas redirecciones por importación en el informe.

Si se compartió la clave de contraseñas y **Contraseñas** está en **Mantener las contraseñas antiguas**, clientes y empleados inician sesión con su contraseña antigua. En el primer inicio de sesión correcto la tienda vuelve a guardar la contraseña en su propio formato. Con **Forzar el restablecimiento de contraseña** deben recuperarla.

La **Dirección de lectura** de la tienda de origen es solo para la tienda de destino. Abierta en un navegador muestra una breve respuesta técnica:

| Lo que ve | Qué hacer |
|---|---|
| **La API de migración está desactivada.** | Active la **API de lectura** en **Conexión** de la tienda de origen y haga clic en **Guardar**. |
| **Token no válido.** | La dirección está incompleta o se renovó. Cópiela de nuevo en la tienda de origen. |
| **La clave de contraseña no se comparte.** | Active **Compartir la clave de contraseña** en la tienda de origen si las cuentas deben conservar sus contraseñas. |

## 5. Problemas

**La tienda de destino muestra "Pega la dirección completa con el token, empezando por http:// o https://."**
El campo de dirección está vacío o incompleto. Copie la **Dirección de lectura** completa con **Copiar** en la tienda de origen y péguela de nuevo.

**Tras Conectar aparece "No se pudo conectar con el origen".**
El servidor de destino no llega al origen. Compruebe que la **API de lectura** está activada, que la dirección está completa y que el origen no está bloqueado por el modo mantenimiento, un cortafuegos o una autenticación HTTP. En modo mantenimiento añada la IP del servidor de destino en la tienda de origen. Si los servidores no se ven en absoluto, use **Exportar paquete** y **O usar un archivo de paquete**.

**El origen tiene un certificado autofirmado o caducado.**
Desactive **Verificar el certificado SSL** en la tienda de destino solo si confía en la conexión.

**"Algunas comprobaciones fallaron. Corrígelas (ver las comprobaciones encima de las opciones) o ejecuta primero una simulación."**
Una comprobación roja en la pestaña **Alcance** bloquea la importación. Dé permisos de escritura a las carpetas indicadas, libere espacio o pida cURL a su proveedor de alojamiento. Después haga clic en **Comprobar de nuevo**.

**"Falta la extensión zip en este servidor. Descomprime el paquete e introduce la carpeta."**
Descomprima el paquete en su ordenador, suba la carpeta por FTP e indique su ruta en **Ruta en el servidor**.

**"Este no es un paquete de My Migration (falta manifest.json)." o "El archivo no es un paquete zip válido."**
El archivo no procede de **Exportar paquete** o se dañó al transferirlo. Descárguelo otra vez en la tienda de origen.

**"El paquete contiene rutas no seguras."**
El zip contiene rutas que salen de la carpeta del paquete. Cree un paquete nuevo en la tienda de origen.

**La importación se detiene con "Se perdió la conexión con el back office. Reanuda la importación."**
Se cerró la pestaña, el ordenador entró en reposo o la sesión caducó. Abra **Importar** y haga clic en **Reanudar**.

**En los clientes aparece "La dirección ... ya existe en esta tienda. La cuenta no fue reemplazada."**
En la tienda de destino hay una cuenta con ese correo. En la configuración del grupo **Clientes** ponga **Cuando el correo electrónico ya existe aquí** en **Asociarla con la cuenta existente** u **Omitirla en silencio** e importe de nuevo, o deje la cuenta existente como está.

**Una importación omite un registro que debería importar, o falta un registro.**
El módulo aún recuerda una coincidencia antigua. Abra **Mapeo**, haga clic en **Borrar coincidencias con registros existentes** y vuelva a importar.

**Después de una reversión los empleados no pueden entrar en el back office.**
Su perfil perdió los permisos. Abra **Mapeo** y use **Copiar permisos del origen** en **Perfiles sin permisos**.

**Faltan imágenes después de la importación.**
Revise la lista **Errores** y el resultado de la **Verificación**, y haga clic en **Reintentar registros fallidos**. Regenere las miniaturas en **Diseño**, **Ajustes de imágenes** si los tamaños de imagen difieren entre las tiendas.

**Los enlaces antiguos muestran una página 404 tras la importación.**
Compruebe en el informe que las **Redirecciones 301** están **Activas** y que el módulo está activado. Solo hay redirecciones en importaciones con **Crear redirecciones 301**.

**"Selecciona al menos un tipo de dato para transferir."**
Active **Toda la tienda** o un grupo, o marque al menos un tipo de dato en **Detalles**.

**"Esta importación no se puede eliminar mientras está en curso."**
Pause la importación o espere a que termine, y luego haga clic en **Eliminar**.

**Un plugin muestra "Tienda de origen: el plugin NO está instalado o no está activado, por lo que no hay nada que importar."**
Instale el mismo plugin en la tienda de origen en **Plugins**, active **Transferencia activada** y vuelva a conectar en **Conexión**.

## 6. Para desarrolladores

### 6.1 Resumen

Clase principal `Mymigration` en `mymigration.php`, versión `1.4.0`, nombre en la lista **My Migration**, autor `MyPresta`, pestaña `administration`, `ps_versions_compliancy` de `1.7.0.0` a `9.99.99`, `need_instance` 0, `bootstrap` true.

La página de configuración (`getContent`) la genera `MymigrationAdminBo`. El rol se guarda en `MYMIGRATION_ROLE` (`source` / `target`). El origen expone el controlador de front `api`, protegido por un token. El destino lo lee con `MymigrationClient` (cURL, con stream como alternativa) mediante `MymigrationSourceFactory`, o lee una carpeta de paquete con `MymigrationPackageSource`. Los trabajos (`MymigrationJob`) avanzan en pasos que `admin.js` llama por AJAX al controlador `AdminMymigration`. `MymigrationImporter` escribe los registros, `MymigrationMap` guarda la correspondencia ID de origen a ID de destino y `MymigrationSchema::write` lleva el registro para revertir.

### 6.2 Archivos

```
mymigration.php                      clase principal, install, uninstall, hook, renderTemplate()
config.xml                           metadatos del módulo
classes/bootstrap.php                cargador de clases
classes/Admin/MymigrationAdminBo.php pestañas del back office, formularios, AJAX, textos de ayuda
classes/Job/MymigrationJob.php       trabajos, pasos, pausa, reanudación, reversión, restauración
classes/Transfer/MymigrationExporter.php   lee los datos en el origen (API y paquete)
classes/Transfer/MymigrationImporter.php   escribe los datos en el destino
classes/Transfer/MymigrationPlanner.php     plan del simulacro
classes/Plan/MymigrationCatalog.php  definición de cada tipo de dato (tabla, pk, lang, shop, archivos)
classes/Plan/MymigrationGraph.php    resolución de dependencias
classes/Plan/MymigrationPreflight.php     comprobaciones previas
classes/Plan/MymigrationScopeOptions.php  opciones por tipo (contraseñas, inactivo, ...)
classes/Map/MymigrationMap.php       correspondencia de ID origen -> destino
classes/Rules/MymigrationRules.php   reglas de transformación
classes/Security/MymigrationToken.php     token de la API y dirección de lectura
classes/Security/MymigrationPasswordBridge.php  comprobación de hashes antiguos
classes/Source/*.php                 origen API, origen paquete, fábrica
classes/Http/MymigrationClient.php   cliente HTTP
classes/Util/MymigrationBackup.php   copia y restauración de tablas
classes/Util/MymigrationPackage.php  escritura del paquete de exportación
classes/Util/MymigrationRedirects.php     redirecciones 301
classes/Util/MymigrationVerifier.php      verificación tras la importación
classes/Util/MymigrationFiles.php    copias de archivos, copia de archivos sobrescritos, protección de carpetas
classes/Util/MymigrationImageSets.php     tipos de imagen y miniaturas
classes/Plugin/MymigrationPlugins.php     gestor de plugins y catálogo
classes/Plugin/MymigrationPluginBase.php  clase base de los plugins
controllers/admin/AdminMymigrationController.php  AJAX: pasos, subidas, descargas, plugins
controllers/front/api.php            API de lectura de la tienda de origen
override/classes/Customer.php, Employee.php   inicio de sesión con hashes antiguos
sql/install.sql, sql/uninstall.sql   tablas
upgrade/upgrade-1.1.0.php ... 1.4.0  actualizaciones
views/templates/admin/*.tpl          pestañas y campos
views/js/admin.js, views/css/admin.css    scripts y estilos del back office
lib/UpdatesChecker.php               comprobación de actualizaciones de MyPresta
translations/*.php                   traducciones
```

### 6.3 Controladores

- `AdminMymigration` (`AdminMymigrationController`): pestaña oculta (`id_parent` -1), nombre **My Migration**, creada al instalar y borrada al desinstalar. Atiende las acciones AJAX de los trabajos (paso, pausa, reanudación, verificación, vista previa y pasos de reversión y restauración, columnas, registro de un paso), la subida del paquete por partes (`packageChunk`), las acciones de plugins (`plugin`, incluida `box`, que devuelve la lista de plugins actualizada) y las descargas (`downloadPackage`, copia de seguridad, redirecciones con `format` `csv`, `htaccess` o `nginx`).
- `api` (front, `index.php?fc=module&module=mymigration&controller=api&token=...`): parámetro `action` = `manifest`, `key`, `urls`, `aggregates`, `bytes`, `counts`, `export` (`entity`, `offset`, `limit`, `ids`), `file` (`type`, `id`, `index`); `filters` en JSON. Responde JSON con `X-Robots-Tag: noindex`. 403 si `MYMIGRATION_API_ENABLED` vale 0 o si se pide `key` con `MYMIGRATION_EXPOSE_KEY` a 0, 401 con un token incorrecto, 404 con un tipo, archivo o acción desconocidos, 500 con el mensaje ante excepciones.
- Las pestañas de la configuración se eligen con `mm_tab` (`role`, `home`, `api`, `package`, `plugins`, `connect`, `map`, `rules`, `scope`, `run`, `history`, `updates`). `id_job` elige un trabajo, `view` un informe del historial y `recheck=1` repite las comprobaciones.

### 6.4 Hooks

- `actionDispatcherBefore`: en el front, `MymigrationRedirects::handle()` envía las redirecciones 301 guardadas para la ruta actual. En el back office no hace nada.

El módulo no expone hooks propios. No tiene métodos `enable()` ni `disable()`. Los plugins lo amplían con los métodos de `MymigrationPluginBase`: `exportItem`, `skip`, `prepareItem`, `importItem`, `afterImport`, `onInstall`, `onUninstall`.

### 6.5 Overrides

- `Customer::getByEmail()` y `Employee::getByEmail()`: si la comprobación normal falla, `MymigrationPasswordBridge` verifica la contraseña con la antigua clave de cookie del origen (`MYMIGRATION_SOURCE_COOKIE_KEY`). Si es correcta, el hash se guarda de nuevo en el formato de esta tienda. Solo actúa con el módulo activado.

### 6.6 Base de datos

| Tabla | Contenido |
|---|---|
| `mymigration_job` | `id_job`, `status`, `source_key`, `entities`, `maps`, `options`, `stats`, `kind` (`import`, `dry`, `export`), `phase`, `cursor_entity`, `cursor_offset`, `total_units`, `done_units`, `error_count`, campos de bloqueo, `message`, fechas. |
| `mymigration_map` | `source_key`, `entity`, `source_id`, `target_id`, `created` (1 = creado por una importación, 0 = emparejado con uno existente), `id_job`, `note`. Único en `source_key`, `entity`, `source_id`. |
| `mymigration_undo` | Registro para revertir: `id_job`, `kind`, `tbl`, `data` (fila anterior). |
| `mymigration_redirect` | `id_job`, `source_path`, `path_hash` (único), `target_path`, `code` 301, `active`. |
| `mymigration_log` | `id_job`, `level`, `entity`, `source_id`, `message`, `date_add`. |

La desinstalación borra las cinco tablas. Las columnas que faltan de versiones antiguas las añade `ensureSchema()` al abrir la página de configuración. Los archivos están en `modules/mymigration/var/` (`backups/`, `packages/`, `packages-in/`, `uploads/`, `manifest.json`) y los plugins en `var/mymigration/plugins/` de la raíz de la tienda. Cada carpeta de datos recibe un `index.php` y, donde Apache lo lee, un `.htaccess` de denegación. La desinstalación borra solo `var/manifest.json`.

### 6.7 Claves y traducciones

| Clave | Por defecto | Significado |
|---|---|---|
| `MYMIGRATION_ROLE` | sin definir | `source` o `target`. |
| `MYMIGRATION_API_ENABLED` | 0 | API de lectura en el origen. |
| `MYMIGRATION_EXPOSE_KEY` | 0 | Compartir la clave de contraseñas. |
| `MYMIGRATION_TOKEN`, `MYMIGRATION_TOKEN_HASH` | generado al instalar | Token de la API y su hash. |
| `MYMIGRATION_SOURCE_URL` | sin definir | Dirección de lectura o `package:` con la ruta de la carpeta. |
| `MYMIGRATION_SOURCE_COOKIE_KEY` | sin definir | Clave de contraseñas leída del origen. |
| `MYMIGRATION_SSL_VERIFY` | 1 si no existe | Verificar el certificado SSL. |
| `MYMIGRATION_BATCH` | 20 | Tamaño del lote. |
| `MYMIGRATION_OVERWRITE` | 0 | Sobrescribir registros existentes. |
| `MYMIGRATION_MAPS` | sin definir | Mapeo guardado (JSON). |
| `MYMIGRATION_RULES` | sin definir | Reglas de transformación (JSON). La desinstalación no la borra. |
| `MYMIGRATION_PREFLIGHT` | sin definir | Caché de las comprobaciones. La desinstalación no la borra. |
| `MYMIGRATION_REDIRECTS` | sin definir | Estado de las redirecciones. |
| `MYMIGRATION_PLUGINS`, `MYMIGRATION_PLUGIN_FEED` | sin definir | Configuración de plugins y caché del catálogo (12 horas). |
| `MYMIGRATION_GUARD` | sin definir | Versión del módulo para la que se protegieron las carpetas. |
| `mypresta_updates` | 1 | Avisos de actualización. La desinstalación no la borra. |

Cambiar el rol borra `MYMIGRATION_SOURCE_URL`, `MYMIGRATION_SOURCE_COOKIE_KEY`, `MYMIGRATION_MAPS` y `var/manifest.json`.

Las traducciones están en `translations/{iso}.php` (cs, de, en, es, fr, it, nl, pl, pt, ro, sk, sv). Para añadir un idioma cree `translations/{iso}.php` o traduzca el módulo en **Internacional**, **Traducciones**. Las descripciones de los campos están en `MymigrationAdminBo` (`desc` del HelperForm, `helpDoc()`, `sectionBrief()`, `clientStrings()`) y en `MymigrationScopeOptions::definitions()`. Nombres y descripciones de los plugins vienen del propio plugin y del catálogo.

### 6.8 Ampliación

El front no tiene plantillas, así que en el tema no hay nada que sobrescribir. Los nuevos tipos de datos se añaden con plugins: una carpeta con `plugin.json` (alcances con `name`, `table`, `pk`, `requires`, `recommends`, `link`, `fk`, `lang`, `shop`, `files` y ajustes) y una clase `MymigrationPlugin_<slug>` que extiende `MymigrationPluginBase`. Se instala en las dos tiendas desde un zip o desde el catálogo. Las plantillas del back office se generan por ruta de archivo con `renderTemplate()`, que funciona en todas las versiones de PrestaShop desde la 1.7.0.

## 7. Ayuda

Página del módulo: [https://mypresta.eu/contact.html](https://mypresta.eu/contact.html)

Para consultar sobre este módulo, inicie sesión en su cuenta de cliente en [mypresta.eu](https://mypresta.eu), abra el formulario de contacto y elija el tema **Support for paid modules**. Con ese tema el formulario indica que es necesario iniciar sesión. Después de iniciar sesión, elija este módulo en su historial de compras.
