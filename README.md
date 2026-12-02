# Normalización de Bases de Datos 10

## Descripción

Este documento detalla el proceso de normalización de bases de datos para un sistema de gestión de flota vehicular, choferes, viajes, asignaciones de viaje, talleres mecánicos, mantenimientos y cargas de combustible, recorriendo desde la forma no normalizada (0FN) y la primera forma normal (1FN) hasta la segunda forma normal (2FN) y tercera forma normal (3FN).

---

## Proceso de Normalización

### Normalización Forma 0 (0FN)

Tabla inicial con valores múltiples o campos compuestos:

* `id_Patente`, `Vehiculo_datos / km`, `id_Legajo`, `Chofer_datos / licencia`, `id_Viaje`, `Viaje_fechas / ruta`, `Carga_viaje`, `Asignacion_datos`, `id_CUIT`, `Taller_datos / esp`, `id_Mantenimiento`, `Mantenimiento_datos`, `id_Carga`, `Combustible_datos`



### Primera Forma Normal (1FN)

Se atomizan los campos y se separan los registros en columnas individuales:

* `id_Patente`, `Marca`, `Modelo`, `Kilometraje_Actual`, `id_Legajo`, `Chofer_nombre`, `id_Viaje`, `Origen`, `Destino`, `Carga`, `RolChofer`, `Hora_conduccion`, `id_CUIT`, `Taller_nombre`, `id_Mantenimiento`, `Tipo_mantenimiento`, `Coste_Total`, `id_Carga`, `litros_Cargados`, `Coste_x_litro`



---

## Estructura de Tablas y Atributos (2FN)

### 1. Vehiculos_2FN

* **PK (Clave Primaria):** `id_Patente`
* **Atributos:**
* `NroChasis`
* `Año_fabricacion`
* `Marca`
* `Modelo` *(figura etiquetada como `Marca` en el diagrama)*
* `Kilometros`





### 2. Choferes_2FN

* **PK (Clave Primaria):** `id_Legajo`
* **Atributos:**
* `DNI`
* `nombre`
* `Fecha_nacimiento`
* `Categoria_Licencia`
* `vencimiento_licencia`





### 3. Viajes_2FN

* **PK (Clave Primaria):** `id_Viaje`
* **FK (Claves Foráneas):** `id_Patente` (asociado a Vehiculos)
* **Atributos:**
* `Fecha_hora_salida`
* `FechaHora_llegada`
* `Origen`
* `Destino`
* `Carga`





### 4. Asignacion_Viaje_2FN

* **FK (Claves Foráneas):**
* `id_Legajo` (asociado a Choferes)
* `id_Viaje` (asociado a Viajes)


* **Atributos:**
* `RolChofer`
* `Hora_conduccion`
* `Observacion`





### 5. Talleres_Mecanicos_2FN

* **PK (Clave Primaria):** `id_CUIT`
* **Atributos:**
* `nombre`
* `direccion`
* `telefono`
* `especialidad`





### 6. Mantenimientos_2FN

* **PK (Clave Primaria):** `id_Mantenimiento`
* **FK (Claves Foráneas):**
* `id_Patente` (asociado a Vehiculos)
* `id_CUIT` (asociado a Talleres_Mecanicos)


* **Atributos:**
* `Fecha_ingreso`
* `Tipo`
* `descripcion_trabajo`
* `Coste_Total`





### 7. Cargas_Combustible_2FN

* **PK (Clave Primaria):** `id_Carga`
* **FK (Claves Foráneas):** `id_Patente` (asociado a Vehiculos)
* **Atributos:**
* `fecha`
* `litros_Cargados`
* `Coste_x_litro`
* `odometro`





---

## Estructura de Tablas y Atributos (3FN)

### 1. Vehiculos_3FN

* **PK (Clave Primaria):** `id_Patente`
* **Atributos:**
* `NroChasis`
* `Año_fabricacion`
* `Marca`
* `Modelo` *(figura etiquetada como `Marca` en el diagrama)*
* `Kilometros`





### 2. Choferes_3FN

* **PK (Clave Primaria):** `id_Legajo`
* **Atributos:**
* `DNI`
* `nombre`
* `Fecha_nacimiento`
* `Categoria_Licencia`
* `vencimiento_licencia`





### 3. Viajes_3FN

* **PK (Clave Primaria):** `id_Viaje`
* **FK (Claves Foráneas):** `id_Patente` (asociado a Vehiculos)
* **Atributos:**
* `Fecha_hora_salida`
* `FechaHora_llegada`
* `Origen`
* `Destino`
* `Carga`





### 4. Asignacion_Viaje_3FN

* **FK (Claves Foráneas):**
* `id_Legajo` (asociado a Choferes)
* `id_Viaje` (asociado a Viajes)


* **Atributos:**
* `RolChofer`
* `Hora_conduccion`
* `Observacion`





### 5. Talleres_Mecanicos_3FN

* **PK (Clave Primaria):** `id_CUIT`
* **Atributos:**
* `nombre`
* `direccion`
* `telefono`
* `especialidad`





### 6. Mantenimientos_3FN

* **PK (Clave Primaria):** `id_Mantenimiento`
* **FK (Claves Foráneas):**
* `id_Patente` (asociado a Vehiculos)
* `id_CUIT` (asociado a Talleres_Mecanicos)


* **Atributos:**
* `Fecha_ingreso`
* `Tipo`
* `descripcion_trabajo`
* `Coste_Total`





### 7. Cargas_Combustible_2FN *(figura con este nombre en el bloque inferior derecho)*

* **PK (Clave Primaria):** `id_Carga`
* **FK (Claves Foráneas):** `id_Patente` (asociado a Vehiculos)
* **Atributos:**
* `fecha`
* `litros_Cargados`
* `Coste_x_litro`
* `odometro`





---

## Relaciones Principales

* **Vehiculos y Viajes:** Cada viaje se asocia a un vehículo identificado mediante `id_Patente`.
* **Choferes y Viajes (`Asignacion_Viaje`):** La asignación de choferes a los viajes, su rol, horas de conducción y observaciones se gestionan vinculando `id_Legajo` e `id_Viaje`.
* **Vehiculos, Talleres_Mecanicos y Mantenimientos:** Cada mantenimiento realizado a un vehículo se vincula mediante `id_Patente` y el taller interviniente mediante `id_CUIT`.
* **Vehiculos y Cargas_Combustible:** Las cargas de combustible y el registro de odómetro se asocian al vehículo correspondiente a través de `id_Patente`.




<img width="2352" height="922" alt="Normalizacion 10 drawio" src="https://github.com/user-attachments/assets/249fa8cd-9dad-41e8-8c29-47f883a6e568" />
