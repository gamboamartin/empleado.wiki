## init_datatable

Este método se utiliza para inicializar la configuración de una tabla en el contexto de DataTables.


### Signatura

```php
private function init_datatable(): stdClass
```
### Parámetros
**Sin parametros**

### Retorna
* **stdClass**:   Retorna un objeto stdClass que contiene la configuración inicial de la tabla.

### Explicación Detallada

1. **Definición de columnas**:
   - Se define un array asociativo llamado `$columns` que contiene las columnas de la tabla. Cada columna se identifica por su nombre y se asigna un título. Además, algunas columnas también pueden tener un array adicional llamado "campos" que especifica los campos que deben concatenarse para mostrar el contenido de la columna.

2. **Definición de filtros**:
   - Se define un array llamado `$filtro` que contiene los nombres de las columnas que se utilizarán como filtros en la tabla.

3. **Creación del objeto DataTables**:
   - Se crea un objeto stdClass llamado `$datatables`.
   - Se asignan los arrays de columnas y filtros al objeto `$datatables`.

4. **Retorno**:
   - Se retorna el objeto `$datatables` que contiene la configuración inicial de la tabla.


### Ejemplos
```php
// Ejemplo: Inicialización de la configuración de DataTables
$datatables_config = $objeto->init_datatable();

echo "Configuración inicial de DataTables:";
print_r($datatables_config);

```

### Código de la Función
```php
private function init_datatable(): stdClass
    {
        $columns["em_abono_anticipo_id"]["titulo"] = "Id";
        $columns["em_empleado_nombre"]["titulo"] = "Empleado";
        $columns["em_empleado_nombre"]["campos"] = array("em_empleado_ap","em_empleado_am");
        $columns["em_tipo_abono_anticipo_descripcion"]["titulo"] = "Tipo Abono";
        $columns["em_anticipo_codigo"]["titulo"] = "Anticipo";
        $columns["em_abono_anticipo_monto"]["titulo"] = "Monto";
        $columns["em_abono_anticipo_fecha"]["titulo"] = "Fecha";

        $filtro = array("em_abono_anticipo.id", "em_empleado.codigo", "em_tipo_abono_anticipo.descripcion",
            "em_anticipo.codigo","cat_sat_forma_pago.descripcion");

        $datatables = new stdClass();
        $datatables->columns = $columns;
        $datatables->filtro = $filtro;

        return $datatables;
    }
```