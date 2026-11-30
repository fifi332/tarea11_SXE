# Tarea 11 

---

## 1. Ejecicio 1 — Dependencias

Al instalar únicamente la aplicación **Facturación** desde el menú de Aplicaciones, Odoo instala automáticamente 57 módulos necesarios para la gestión contable, impuestos, formatos electrónicos y comunicaciones.

Entre los principales módulos que quedan instalados:
* `mail` (Conversaciones)
* `analytic` (Contabilidad analítica)
* `account_payment` (Pago - Cuenta)
* `account_edi_ubl_cii` (Importar o exportar facturas electrónicas con UBL/CII)
* `account_peppol` y `account_peppol_response` (Peppol)
* `account_qr_code_sepa` (Código QR de cuenta SEPA)
* `account_add_gln` y `account_edi_proxy_client`
* Módulos técnicos de autenticación, portal y base (`auth_signup`, `auth_passkey`, `portal`, `web`, `base`, etc.)
![3.1.png](capturas/3.1.png)

Despues se instalaron **Contactos**, **Ventas**, **Compra** e **Inventario**, completando las 5 aplicaciones principales:

![3.2.png](capturas/3.2.png)

---

## 2. Ejercicio 2 — Configuración de la empresa y contabilidad

### Datos de la compañía
En *Ajustes → Usuarios y compañías → Compañías* se configuraron los datos fiscales y de contacto de **ParguelaPlus S.L.**

![4.1.png](capturas/4.1.png)

### Localización fiscal e impuestos por defecto
En *Facturación → Configuración → Ajustes* se verificó el paquete fiscal **España - PyMEs (2008)** y se dejaron configurados por defecto tanto en ventas como en compras el **IVA 21% B** (bienes) con redondeo por impuesto:

![4.2.1.png](capturas/4.2.1.png)

![4.2.2.png](capturas/4.2.2.png)

### Diario de banco y diseño de documentos
En el diario **Banco** se registró la cuenta bancaria de la empresa y se configuró el diseño *Striped* con los datos fiscales en el pie de página para la impresión de facturas:

![4.3.png](capturas/4.3.png)
![4.4.png](capturas/4.4.png)

### Permisos contables
Con el modo desarrollador activado (`?debug=1`), en la ficha del usuario administrador se activó la opción **Mostrar características de contabilidad completas** para habilitar el plan contable, los asientos y las cuentas en categorías y productos:

![4.5.png](capturas/4.5.png)

---

## 3. Ejercicio 3 — Importación de contactos y productos

### Orden de carga seguido
Para respetar las dependencias entre registros y evitar errores de referencia, se siguió este orden estricto usando ID externos con prefijo `parguela_`:
1. **Etiquetas de contacto** (`01_etiquetas_parguelaplus.xlsx`): 13 etiquetas únicas importadas antes que los terceros.
2. **Empresas y autónomos**: clientes y proveedores con sus etiquetas, NIF con prefijo `ES` y distinción entre compañía (`True`) e individuo (`False`).
3. **Personas de contacto**: vinculadas a su empresa matriz mediante `parent_id/id`.
4. **Categorías de producto** (`04_categorias_producto_parguelaplus.xlsx`): asignando la cuenta `700000` / `600000` a mercaderías y `705000` / `600000` a servicios.
5. **Productos**: catálogo completo de 14 referencias con sus impuestos de venta/compra y proveedor habitual.

### Errores detectados y corregidos antes de importar
* **Formato de NIF:** Se añadió el prefijo de país (`ES`) a los NIF españoles para superar la validación de Odoo y se verificó el NIF portugués (`PT512345678`) de *Tecnologias do Minho Lda.*
* **Tipo de contacto:** *Ferretería O Castro* se configuró como **Individuo** (autónomo minorista) en lugar de compañía.
* **Cuentas contables:** Se usaron los códigos completos de 6 dígitos del PGC español (`700000`, `705000`, `600000`) tras activar las funciones contables.

### Evidencias de importación y ajustes manuales

**1. Etiquetas de contacto (13 registros importados):**

![5.1.1.png](capturas/5.1.1.png)

![5.1.2.png](capturas/5.1.2.png)

**2. Contactos y personas vinculadas (30 registros totales):**

![5.1.3.png](capturas/5.1.3.png)

![5.4.png](capturas/5.4.png)

**3. Categorías de producto y cuentas contables:**

![5.5.png](capturas/5.5.png)

![5.5.1.png](capturas/5.5.1.png)

**4. Catálogo de productos (14 referencias) y configuración del Pack `KIT-001`:**

![5.7.png](capturas/5.7.png)

El pack `[KIT-001] Pack puesto de trabajo` se configuró como tipo **Combinación** con sus 4 componentes obligatorios a precio extra `0,00 €` (`HW-001`, `HW-003`, `HW-004` y `SV-002`):

![5.8.1.png](capturas/5.8.1.png)

![5.8.2.png](capturas/5.8.2.png)

![5.8.3.png](capturas/5.8.3.png)

![5.8.4.png](capturas/5.8.4.png)

**5. Posiciones fiscales y unidades de medida:**
Se asignó manualmente la posición **Recargo de Equivalencia** a *Ferretería O Castro* (activando *Detectar automáticamente* en la posición fiscal) y **Régimen Intracomunitario** a *Tecnologias do Minho Lda.* Además, se ajustó la unidad de medida de `SV-001` a **Horas**:

![5.8.5.png](capturas/5.8.5.png)

![5.8.6.png](capturas/5.8.6.png)

![5.8.7.png](capturas/5.8.7.png)

![5.8.png](capturas/5.8.png)

---

## 4. Ejercicio 4 — Numeración de facturas

Antes de confirmar la primera factura se realizó un duplicado de seguridad de la base de datos llamado **`real_antes_facturas`** desde el gestor de bases de datos. En la primera factura (`02/10/2026`, *Distribuciones Atlántico S.L.*) se introdujo manualmente el número **`F2026-0101`** antes de confirmarla, continuando Odoo la serie correlativa hasta la **`F2026-0106`** sin huecos.

![5.1.png](capturas/5.1.png)

---

## 5. Ejercicio 5 — Facturas emitidas y recibidas (octubre 2026)

### Facturas emitidas a clientes
Se registraron y confirmaron las 6 facturas de octubre en orden cronológico, verificando la aplicación del recargo de equivalencia del `5,2%` en `F2026-0103` (*Ferretería O Castro*), la exención intracomunitaria `0%` en `F2026-0104` (*Tecnologias do Minho Lda.*) y el IVA superreducido del `4%` en `F2026-0106` (*Clínica Dental Miramar S.L.*):

* **Base imponible total ventas:** `9.140,00 €`
* **Total facturas emitidas (con IVA y RE):** `10.507,25 €`

![7.1.png](capturas/7.1.png)

![7.2.png](capturas/7.2.png)

### Facturas recibidas de proveedores
Se introdujeron las 5 facturas de proveedores consignando el número original de cada proveedor en el campo **Referencia de factura** y aplicando las retenciones de IRPF correspondientes (`-15%` en servicios profesionales de *Marta Gómez Fernández* y `-19%` en arrendamiento urbano de *Inmobiliaria Bouzas S.L.*):

* **Base imponible total compras:** `8.542,00 €`
* **Total a pagar proveedores (IVA incluido y descontando IRPF):** `10.089,32 €`

![7.3.png](capturas/7.3.png)

![7.4.png](capturas/7.4.png)

---

## 6. Ejercicio 6 — Exportación y verificación

Se exportaron los registros desde la vista de lista de cada modelo en formato `.xlsx` compatible con importación (guardados en `datos/exportacion/`) y se cotejaron los totales y tres fichas de contacto campo a campo contra la hoja original:

| Modelo | Filas en origen | Registros en Odoo | Diferencia y causa |
| :--- | :---: | :---: | :--- |
| **Clientes y Proveedores** | 13 | 13 | `0` — Todos los terceros cargados sin duplicados |
| **Personas de contacto** | 15 | 15 | `0` — Todas vinculadas a su empresa matriz (`30` contactos totales sumando terceros + `Administrator` + `John Doe`) |
| **Productos** | 14 | 14 | `0` — Catálogo completo incluyendo `KIT-001` |
| **Facturas emitidas** | 6 | 6 | `0` — Total `10.507,25 €` cuadrado al céntimo |
| **Facturas recibidas** | 5 | 5 | `0` — Total `10.089,32 €` cuadrado al céntimo |

### Exportación para gestoría (minimización de datos RGPD)
Siguiendo el principio de minimización de datos, se generó un archivo específico para la gestoría externa exportando **únicamente** `Nombre`, `NIF` y `Dirección` de los clientes, omitiendo teléfonos y correos electrónicos personales.

---

## 7. Ejercicio 7 — Módulo adicional: Proyecto (`project`)

Se instaló el módulo **Proyecto** (`project`) para gestionar la ejecución técnica de los servicios de instalación y soporte que vende la empresa.

* **Funciones en Odoo 19 Community:** Incluye tableros Kanban con etapas personalizables, creación de tareas y subtareas, asignación de responsables, fechas límite, etiquetas y partes de horas básicos por tarea (quedando la vista Gantt y la facturación avanzada por hojas de horas para Enterprise/módulos externos).
* **Justificación frente a Punto de venta y Empleados:** ParguelaPlus trabaja con ventas B2B bajo pedido y servicios técnicos (`SV-001`, `SV-002`, `SV-003`), por lo que no requiere un TPV de mostrador. Frente a *Empleados*, *Proyecto* aporta trazabilidad operativa directa sobre los servicios facturados en octubre.
* **Datos cargados:** Se crearon dos proyectos reales vinculados a clientes facturados: **Implantación Puestos TI - Distribuciones Atlántico** y **Soporte Técnico Mensual - Academia Castelao** (con 3 tareas cada uno), y se vinculó el servicio `SV-002` para generar tareas automáticamente al confirmar pedidos.

![7.5.png](capturas/7.5.png)

---

## 8. Copia de seguridad final

Antes de iniciar cualquier movimiento de cobros o pagos, se generó una copia de seguridad completa desde el gestor de bases de datos (`/web/database/manager`) incluyendo el *filestore*:

* **Base de datos:** `real`
* **Formato:** `.zip` (con *filestore* incluido)
* **Archivo generado:** `real_2026-10-31.zip` *(ajustar al nombre exacto descargado si incluye marca horaria)*
* **Ubicación:** Subido directamente a la tarea del aula virtual (excluido del repositorio por seguridad y tamaño).

![10.png](capturas/10.png)

---

## 9. Incidencias resueltas

| Fecha | Síntoma | Causa | Solución |
| :--- | :--- | :--- | :--- |
| Octubre 2026 | No aparecían los campos de cuentas contables en categorías ni el plan de cuentas | El usuario administrador no tenía activo el permiso técnico de contabilidad | Se activó *Mostrar características de contabilidad completas* en el usuario con modo desarrollador |
| Octubre 2026 | El recargo de equivalencia del `5,2%` no se aplicaba automáticamente en la factura de *Ferretería O Castro* | La posición fiscal tenía desmarcada la detección automática | Se marcó *Detectar automáticamente* en *Facturación → Configuración → Posiciones fiscales → Recargo de Equivalencia* |
| Octubre 2026 | Se instaló el módulo *Empleados* (`hr`) de forma adicional junto con *Proyecto* | Prueba de módulos adicionales durante la revisión del apartado 9 | Se desinstaló `hr` (y `hr_skills`) para mantener únicamente las aplicaciones requeridas por la implantación |

---

## 10. Declaración de uso de IA

* **Herramienta utilizada:** Gemini.
* **Finalidad:** Resolución de dudas sobre la localización española en Odoo 19 (configuración de recargo de equivalencia, retenciones de IRPF en compras y creación de productos tipo combinación), verificación de los totales contables de octubre y estructuración de este `README.md`.
* **Revisión y modificaciones realizadas:** Todos los importes, cuentas contables del PGC, configuraciones de módulos y capturas de pantalla fueron ejecutados y verificados directamente sobre la instancia local de Odoo 19 (`real`), ajustando los nombres de archivos y detalles de configuración a los datos reales de la práctica.