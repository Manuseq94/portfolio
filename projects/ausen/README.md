<div align="center">

# 🍃 AUSEN
### Sistema de Gestión de Vacaciones y Licencias

**🌐 Web Oficial:** [www.ausen.com.ar](https://www.ausen.com.ar)

---

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.2-092E20?style=for-the-badge&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Neon-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Alpine.js](https://img.shields.io/badge/Alpine.js-3.x-8BC0D0?style=for-the-badge&logo=alpine.js&logoColor=white)
![Status](https://img.shields.io/badge/Status-En_Producción-success?style=for-the-badge)

<br>

<img src="screenshots/inicio.png" alt="Inicio de AUSEN" width="100%">

</div>

---

## 📋 Descripción

**AUSEN** es una solución integral desarrollada para optimizar la gestión de recursos humanos en cooperativas y PyMES. El sistema digitaliza el proceso de solicitud, aprobación y seguimiento de vacaciones y licencias, reemplazando las planillas manuales por una interfaz web intuitiva, reactiva y automatizada.

El objetivo principal es brindar transparencia a los empleados sobre sus días disponibles y facilitar a la administración el control del ausentismo mediante métricas en tiempo real.

## ✨ Características Principales

* **📱 Pedir desde el celular:** Antes de enviar, el empleado ve cuántos días descuenta y con qué saldo queda. La app se puede instalar en el teléfono y avisa en el dispositivo.
* **📥 Bandeja de aprobaciones:** Muestra el saldo antes y después, quién más del sector falta esas fechas y si una licencia corta vacaciones en curso. Se puede aprobar de a varios.
* **⚡ Días corridos o hábiles:** Cada empleado tiene su régimen (por ejemplo, corridos en un sector y hábiles en otro), sin contar feriados nacionales ni los propios de la empresa. RRHH puede cambiarlo al aprobar.
* **🧮 Saldos según la LCT:** Los días de vacaciones salen de la antigüedad (Ley de Contrato de Trabajo, arts. 150 y 153), con carga anual automática desde el 1 de octubre y descuento de adelantos. Cada movimiento queda explicado por período.
* **🗓️ Mapa, nómina y legajo:** Mapa de ausencias por sector y mes, nómina con el estado de hoy y legajo con documentos protegidos.
* **📊 Reportes:** Filtros comunes (ausentismo, saldos, certificados pendientes, licencias médicas, entre otros) y descarga en Excel o CSV.
* **📩 Notificaciones:** En la campana del sistema, por mail y por WhatsApp. Los envíos salen de una cola y se reintentan si fallan.
* **📄 Constancias en PDF:** De vacaciones, licencias y permisos, listas para imprimir y firmar.
* **🧾 Nada se borra sin rastro:** Las ausencias se anulan con motivo, los empleados se dan de baja sin perder su historial y cada cambio queda en una auditoría con el valor anterior y el nuevo.
* **🔒 Cierre mensual y reemplazos:** Cada mes liquidado guarda una foto de sus ausencias y lo posterior queda como ajuste. RRHH puede dejar a otra persona aprobando entre dos fechas.
* **🔐 Seguridad:** Verificación en dos pasos, bloqueo por intentos fallidos, roles (RRHH, jefes, lectura, empleados) y varias empresas en la misma instalación sin mezclar datos.
* **🎨 Interfaz:** Modo oscuro, diseño adaptado al celular y tipografía Atkinson Hyperlegible.

---

## 📸 Tour del Sistema

### Inicio y Bandeja de Aprobaciones
| Inicio | Bandeja de aprobaciones |
| :---: | :---: |
| <img src="screenshots/inicio.png" alt="Inicio" width="100%"> | <img src="screenshots/bandeja.png" alt="Bandeja de aprobaciones" width="100%"> |

### Mapa de Ausencias y Reportes
| Mapa de ausencias | Reportes |
| :---: | :---: |
| <img src="screenshots/mapa.png" alt="Mapa de ausencias" width="100%"> | <img src="screenshots/reportes.png" alt="Reportes" width="100%"> |

### Gestión del Personal y Perfiles
| Nómina de empleados | Legajo del empleado |
| :---: | :---: |
| <img src="screenshots/nomina.png" alt="Nómina de empleados" width="100%"> | <img src="screenshots/legajo.png" alt="Legajo del empleado" width="100%"> |

### Configuración, Modo Oscuro y Móvil
| Configuración | Portal en modo oscuro |
| :---: | :---: |
| <img src="screenshots/configuracion.png" alt="Configuración" width="100%"> | <img src="screenshots/portal_oscuro.png" alt="Portal en modo oscuro" width="100%"> |

<div align="center">
  <img src="screenshots/pedir_movil.png" alt="Pedido de ausencia desde el celular" width="30%">
  <p><i>Solicitud de ausencia desde el celular</i></p>
</div>

---

## 🛠️ Stack Tecnológico

* **Backend:** Python 3.11, Django 5.2. Las reglas de negocio viven en servicios separados de las vistas.
* **Frontend:** Plantillas de Django, **HTMX**, **Alpine.js 3** y **Tailwind CSS 3** compilado, todo servido desde el propio servidor (sin CDNs). PWA instalable con avisos Web Push.
* **Base de Datos:** PostgreSQL en Neon (producción) / SQLite (desarrollo).
* **Librerías Clave:** `holidays` (feriados nacionales), `xhtml2pdf` / `pycairo` (constancias en PDF), `openpyxl` (Excel), `pywebpush` (avisos en el dispositivo).
* **Producción:** Docker Compose en un servidor Linux (imagen `python:3.11-slim` con Cairo), Gunicorn, WhiteNoise para los estáticos, tareas diarias y backups con timers de systemd.
* **Calidad:** Tests en GitHub Actions en cada push (PostgreSQL 18), monitoreo de errores con Sentry y chequeo de salud para monitores externos.

---

## 👤 Autor

**Emanuel Sequeira**
* Full Stack Developer
* [LinkedIn](https://www.linkedin.com/in/emanuel-sequeria-a8360b231?utm_source=share_via&utm_content=profile&utm_medium=member_ios)
* [GitHub](https://github.com/Manuseq94)

---
<div align="center">
  <sub>Desarrollado con ❤️ para la gestión eficiente de equipos.</sub>
</div>
