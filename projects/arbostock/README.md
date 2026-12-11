# 🌳 ArboStock - Sistema de Gestión de Stock

---

## 📋 Descripción

**ArboStock** es el sistema de stock de una cooperativa proveedora de Internet. Reemplaza las planillas de los depósitos: registra lo que entra y lo que sale, lo que está en camino y lo que hay que pedir, con el remito de cada operación.

Lo usan dos tipos de personas, todos los días:

- **En el depósito**, desde la PC o el celular: registran ingresos y egresos escaneando el código, confirman lo que llega y piden lo que se está terminando.
- **Quienes administran**: ven el stock de todos los depósitos, aprueban solicitudes, hacen la toma de inventario y sacan reportes de consumo y costos.

---

## 📸 Vistas del Sistema

Pantallas y funcionalidades del sistema en acción:

<div align="center">
  <img src="imagenes/login.png" alt="Ingreso" width="48%">
  <img src="imagenes/inicio.png" alt="Inicio" width="48%">
</div>
<br>
<div align="center">
  <img src="imagenes/dashboard.png" alt="Tablero con métricas" width="48%">
  <img src="imagenes/dashboard_oscuro.png" alt="Tablero en modo oscuro" width="48%">
</div>
<br>
<div align="center">
  <img src="imagenes/operar.png" alt="Registrar un ingreso o egreso" width="48%">
  <img src="imagenes/productos.png" alt="Lista de productos" width="48%">
</div>
<br>
<div align="center">
  <img src="imagenes/producto.png" alt="Ficha de un producto" width="48%">
  <img src="imagenes/stock.png" alt="Stock por depósito" width="48%">
</div>
<br>
<div align="center">
  <img src="imagenes/ordenes.png" alt="Órdenes" width="48%">
  <img src="imagenes/orden.png" alt="Detalle de una orden" width="48%">
</div>
<br>
<div align="center">
  <img src="imagenes/remito.png" alt="Remito en PDF" width="48%">
  <img src="imagenes/pendientes.png" alt="Ingresos pendientes" width="48%">
</div>
<br>
<div align="center">
  <img src="imagenes/reportes.png" alt="Reportes" width="48%">
  <img src="imagenes/usuarios.png" alt="Usuarios y permisos" width="48%">
</div>
<br>
<div align="center">
  <img src="imagenes/operar_movil.png" alt="Registrar desde el celular" width="30%">
  <img src="imagenes/inicio_movil.png" alt="Inicio en el celular" width="30%">
</div>

<sub>Capturas con datos ficticios.</sub>

---

## 🚀 Características Principales

* **🏠 Inicio con "Para hacer hoy":** envíos atrasados, recepciones por confirmar, solicitudes por aprobar y productos sin stock o bajo el mínimo, cada uno con su acción.
* **⚡ Operar desde una sola pantalla:** egreso, ingreso, pendiente, ajuste, compra o solicitud, buscando o escaneando el código. Cada tipo tiene su color y el botón resume lo que se va a registrar antes de confirmar.
* **🏢 Varios depósitos y empresas:** stock y mínimo por depósito, transferencias entre depósitos y empresas que no se mezclan.
* **🚚 Pendientes y órdenes de compra:** lo que se espera (de un proveedor o de otro depósito) se confirma al llegar, también en partes.
* **📄 Remitos:** cada orden tiene su remito en PDF, con firma en pantalla y QR de verificación.
* **📒 Historial inmutable:** las órdenes no se editan ni se borran; se corrigen con anulaciones y ajustes, y una conciliación verifica que el saldo coincida con los movimientos.
* **📋 Toma de inventario e importación desde Excel**, con vista previa antes de confirmar.
* **🔐 Permisos por depósito:** cada persona tiene, en cada depósito, un perfil (consulta, operador o administrador) o permisos sueltos: ver, ingresar, egresar, cargar y confirmar pendientes, administrar.
* **📊 Reportes y análisis:** dashboard, kardex, valorización al costo promedio, consumo por centro de costo, rotación y proyección de quiebre, en pantalla, Excel o PDF, y algunos programados por mail.
* **➕ Más:** equipos con número de serie, solicitudes internas, códigos de barras y etiquetas, alertas de stock mínimo, API con webhooks, verificación en dos pasos y ArboBot, un asistente que responde preguntas sobre el stock.
* **🎨 Interfaz propia:** las pantallas de uso diario tienen un sistema de diseño propio, con modo claro/oscuro y categorías con color, pensado tanto para la PC del depósito como para el celular, donde se instala como app. El admin de Django (Jazzmin) queda solo para configuración.

Cada función tiene su sección más abajo.

## 🛠️ Tecnologías Utilizadas

* **Lenguaje:** Python 3.10
* **Framework Web:** Django 5.2. Las reglas de negocio viven en una capa de servicios que usan todas las pantallas.
* **Base de Datos:** SQLite (local) / **PostgreSQL en Neon** (producción)
* **Frontend:** Plantillas de Django, **HTMX 2**, **Alpine.js 3**, **Tailwind CSS 3** compilado, Chart.js y tipografía Atkinson Hyperlegible Next, todo servido desde el propio servidor (sin CDNs).
* **Infraestructura:** Docker Compose en un servidor Linux, Gunicorn y WhiteNoise.
* **Librerías Clave:**
    * `xhtml2pdf` y `reportlab`: remitos, reportes y etiquetas con código de barras en PDF.
    * `openpyxl`: Reportes e importación en Excel.
    * `cloudinary`: Fotos de productos, firmas y logos fuera del servidor.
    * `django-jazzmin`: Admin de configuración.
    * `sentry-sdk`: Monitoreo de errores.
* **Calidad:** Tests en GitHub Actions en cada push (PostgreSQL 18) y verificación de que el CSS compilado esté al día.

## 💲 Costos y centros de costo

* **Costo promedio ponderado:** cada recepción de una orden de compra con precio actualiza el costo del producto: (stock × costo actual + cantidad × precio) / (stock + cantidad). Ese es el costo que usan la valorización y los análisis.
* Cada movimiento guarda su **costo unitario**: los egresos salen al costo promedio del momento; ajustes, cargas e inventarios se valorizan al promedio sin cambiarlo.
* **Centros de costo** (obras, proyectos, sectores) por empresa, en Administración → Mi empresa (o Empresas y depósitos). En un egreso se elige a cuál se imputa; **Reportes → Análisis → Consumo por centro de costo** muestra lo consumido valorizado.

## 🛒 Órdenes de compra

Quien administra el depósito arma el pedido desde **Operar → Compra** (proveedor y productos); queda como borrador para cargar precios y fecha estimada, y al **enviarla** el proveedor recibe el PDF por mail (si tiene email). Lo que llega se registra **contra la orden**, también en partes: cada recepción es un ingreso vinculado y la orden pasa a "Recibida en parte" o "Recibida". Si el resto no va a llegar, se cierra con faltantes.

## 🧰 Equipos con número de serie

En **Equipos**: herramientas y equipos con su número de serie. Quien administra el depósito da de alta las series de unidades que ya están en stock. **Asignar** un equipo a un empleado registra un egreso de 1 unidad a su nombre; la **devolución**, un ingreso; la **baja** (rotura, pérdida, robo) un ajuste con motivo. Cada equipo muestra quién lo tiene desde cuándo y todo su historial, y se puede filtrar por empleado.

## 📊 Análisis y reportes programados

En **Reportes → Análisis**: rotación de productos, stock sin movimiento (capital inmovilizado), consumo por técnico o cuadrilla y proyección de quiebre (en cuántos días se termina cada producto al ritmo actual). Cada uno se ve en pantalla, se descarga en Excel y se puede **recibir por mail** todos los días, una vez por semana o el primer día del mes, a las 7. Solo cuenta la operación real: anulaciones, ajustes, cargas e inventarios no son consumo.

## 🙋 Solicitudes internas

Un sector, obra o cuadrilla pide materiales desde **Operar → Solicitud** (cualquiera con acceso al depósito, también con perfil de consulta). Quien registra egresos en el depósito la **aprueba** (puede ajustar cantidades según el stock), la **rechaza** con motivo o la **entrega**: la entrega registra el egreso y queda vinculada. Los suscriptos a las alertas del depósito reciben un mail con cada solicitud nueva; quien pidió, con cada respuesta. La campanita muestra las que esperan aprobación.

## 🏷️ Códigos de barras, ubicaciones y escaneo

* Cada producto puede tener su **código de barras** (EAN, UPC o el de la etiqueta), único dentro de la empresa. El mostrador, la lista de productos y la toma de inventario lo encuentran al escanearlo.
* **Lector USB:** funciona en cualquier buscador (escribe el código y aprieta Enter).
* **Cámara del celular:** botón con el ícono de cámara junto al buscador. Usa el lector del navegador (Chrome/Android) o, si no lo tiene (iPhone), uno propio. **Requiere que ArboStock se abra con `https://`**: los navegadores no dan la cámara en páginas `http://` (salvo `localhost`).
* **Ubicación** (pasillo, estante) por depósito: se carga en la ficha del producto (junto al mínimo) o desde el Excel de importación. Se ve en el mostrador y ordena la toma de inventario.
* **Etiquetas:** botón "Etiquetas" en Productos (según los filtros) o "Etiqueta" en la ficha: PDF A4 de 3 × 8 con código de barras, nombre y ubicación. Si el producto no tiene código, se usa su número interno.

## ✍️ Remito con firma, QR y logo

* **Firma en pantalla:** en el detalle de la orden, quien retira o entrega firma con el dedo o el mouse y escribe su aclaración. Se firma una sola vez y queda en Actividad. La imagen se guarda en el almacenamiento de archivos (Cloudinary cuando está configurado).
* **QR de verificación:** cada remito impreso tiene un QR con un código imposible de adivinar. Escaneándolo, cualquiera (sin usuario) ve que el remito es auténtico, qué incluye, si está firmado y si se anuló.
* **Logo:** se carga en Administración → Mi empresa y aparece en el remito y en la página de verificación.

## 🔐 Seguridad de las cuentas

* **Verificación en dos pasos** (Mi perfil → Seguridad): se escanea un QR con Google Authenticator, Microsoft Authenticator o similar y, desde ahí, al entrar se pide también el código de 6 dígitos. Se entregan 8 códigos de respaldo de un solo uso por si se pierde el celular. Si se pierden ambos, el superadministrador la quita desde Administración → Todos los usuarios → (el usuario).
* **Contraseñas:** al menos 10 caracteres, con letras y números, no comunes ni parecidas al usuario. Rige para las contraseñas nuevas o al cambiarlas.
* **Bloqueo:** 5 intentos fallidos en 15 minutos bloquean ese usuario desde esa conexión hasta que pase el tiempo.

## 🔌 API y avisos a otros sistemas

Otro sistema (facturación, ERP) puede consultar productos, stock y órdenes, y registrar ingresos y egresos, con un **token** que se crea en *Mi empresa → Integraciones*. Los **webhooks** le avisan a ese sistema (POST JSON firmado con HMAC-SHA256) cada vez que se registra una orden o un producto llega a su mínimo.

## 🆕 Registro de empresas nuevas

Cuando el registro está habilitado, el login ofrece **Crear una cuenta**: alguien de una empresa nueva completa sus datos, recibe un mail de confirmación (vale 3 días) y al confirmarlo se crean su empresa, su primer depósito y su usuario administrador; entra directo a los primeros pasos.

En **Mi empresa** (menú Administración), quien administra la empresa cambia el nombre, el CUIT y el logo de los remitos, y crea depósitos nuevos.

## 🏢 Varias empresas

Cada depósito y cada producto pertenecen a una **empresa** (Administración → Empresas y depósitos para el superadministrador; Mi empresa para quien la administra). Los datos no se mezclan: las transferencias van solo a depósitos de la misma empresa y un producto se habilita solo en depósitos de su empresa. El remito lleva el nombre y el logo de la empresa del depósito.

Con una sola empresa, la app se ve igual que con varias, sin elementos de más.

## 📋 Toma de inventario físico

En **Inventario físico** (menú lateral):

1. Quien administra el depósito abre la toma: todos los productos activos o los de una categoría. Hay una sola abierta por depósito.
2. Todos los que operan en el depósito cargan lo que cuentan (desde el celular, buscando o escaneando el código; Enter guarda y pasa al siguiente). No ven el stock del sistema: el conteo es a ciegas. También se puede imprimir la planilla de conteo.
3. Quien administra ve las diferencias y aprueba: se registran como una orden de "Toma de inventario". Los productos sin contar no se tocan.

Se puede seguir operando durante la toma: cada conteo se compara con el stock del momento en que se contó, así un retiro posterior no se cuenta como faltante.

## 📥 Importar productos desde Excel

En **Productos → Importar** (para quien administra el depósito y el superadministrador):

1. Se descarga la plantilla, vacía o con el catálogo actual del depósito para editarlo en bloque.
2. Se completa: una fila por producto (código, nombre, categoría, descripción, precios, stock mínimo y stock). Una celda vacía deja el valor como está.
3. Se sube el `.xlsx` o `.csv` y se ve una vista previa con lo que se crea, lo que cambia y los errores fila por fila. Nada se guarda hasta confirmar; las filas con error se saltean.

La columna Stock es el stock contado: la diferencia entra como una orden de "Carga desde Excel" con motivo, así el historial explica el saldo. Hasta 2000 filas y 5 MB por archivo.

## 🔔 Stock mínimo por depósito y alertas

Cada depósito tiene su propio stock mínimo por producto. Se cambia desde la ficha del producto (bloque "Stock por depósito" → Cambiar), y pueden hacerlo quien administra ese depósito y el superadministrador. El "mínimo sugerido" del producto es el valor con el que arranca al habilitarlo en un depósito nuevo.

Cuando un producto queda en su mínimo o por debajo, se abre una alerta; al reponerlo, se cierra:

* **Campanita:** muestra en todo momento cuántos productos están bajo el mínimo o sin stock.
* **Mail:** se manda uno por cada cruce del mínimo (no uno por cada retiro) a quienes se suscriban al depósito en **Mi perfil → Alertas**. Usa la misma cuenta de mail que las invitaciones.

## 📒 Historial inmutable y conciliación del stock

Las órdenes y sus movimientos no se editan ni se borran: el stock ya cambió con ellos. Un producto con movimientos tampoco se puede borrar (se desactiva). Para corregir un error se anula la orden o se registra un ajuste.

Correcciones, para quien administra el depósito y el superadministrador:

* **Anular una orden** (botón en el detalle de la orden, con motivo): se registra la orden opuesta con los mismos productos. La original queda marcada como anulada. Una transferencia en camino descarta el pendiente del destino. Una transferencia ya recibida se revierte transfiriendo el material de vuelta.
* **Ajuste de stock** (Operar → Ajuste): se escribe el stock contado de cada producto y el motivo; la diferencia se registra como un ajuste que suma y/o uno que resta.
* **Actividad** (menú lateral): historial de quién hizo qué y cuándo (órdenes, anulaciones, ajustes, pendientes y productos). No se edita ni se borra.

Las anulaciones, los ajustes y las órdenes anuladas no cuentan en las métricas de consumo y compras (dashboard, ficha del producto). El kardex sí los muestra, porque explican el saldo.

Una herramienta de conciliación compara el stock de cada depósito con la suma de sus movimientos (ingresos − egresos), lista las diferencias y permite regularizarlas con ajustes que las explican **sin cambiar el saldo**.

## 👥 Gestión de Usuarios y Roles

Los accesos se dan **por depósito**, desde *Administración → Usuarios del depósito*:
* **Superadministrador:** ve y configura todo, incluidas las empresas y los depósitos.
* **Administrador de depósito:** opera, corrige, aprueba solicitudes y da acceso a otras personas en su depósito.
* **Operador:** registra ingresos, egresos y pendientes.
* **Consulta:** ve el stock y puede pedir materiales con una solicitud interna.

Cada perfil es un punto de partida: los permisos se pueden ajustar uno por uno. Un usuario solo ve los depósitos a los que tiene acceso. Los usuarios nuevos reciben una invitación por mail para crear su contraseña.

## 🐳 Arquitectura y Despliegue en Producción

* **Aplicación Django única** en contenedores Docker (`Dockerfile` y `entrypoint.sh`, que migra la base, junta los estáticos y arranca Gunicorn). Un servicio `worker` opcional procesa las tareas en segundo plano, como los reportes programados que salen por mail.
* **Servidor Linux propio** con Docker Compose, detrás de un proxy. Cada despliegue se hace después de un backup.
* **Base de datos en Neon (PostgreSQL)**, conectada por `DATABASE_URL`. Backups todas las noches, con restauraciones de prueba.
* **Archivos en Cloudinary** (fotos, firmas y logos), así el contenedor no guarda nada propio.
* **Vigilancia:** un chequeo de salud, avisos por mail ante errores o si falla un backup, y el tiempo de cada pedido en el encabezado `Server-Timing`.
* **Integridad del stock:** el saldo solo cambia con movimientos, y una herramienta de conciliación verifica que coincidan.

---

## 👤 Autor

**Emanuel Sequeira**
* Full Stack Developer
* [LinkedIn](https://www.linkedin.com/in/emanuel-sequeria-a8360b231)
* [GitHub](https://github.com/Manuseq94)
