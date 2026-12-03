# 🗄️ Gestor de tablas SQLite

Aplicación de escritorio en Python para crear tablas en SQLite, insertar y actualizar registros y exportarlos a CSV.

## Características

- 🏗️ **Creación Dinámica de Tablas:** Permite inicializar y estructurar tablas personalizadas en SQLite (`BaseDatos.db`) orientadas a gestión de datos y registros (socios, planes, pesos, proteínas, asistencias).
- 📝 **Inserción de Registros:** Ventana modal interactiva (*Toplevel*) para agregar nuevos datos de forma limpia y controlada.
- 🔄 **Actualización en Tiempo Real:** Modificación rápida de campos específicos mediante el ID del registro y consultas `UPDATE` automatizadas.
- 🗑️ **Gestión y Limpieza de Tablas:** Opción para eliminar tablas completas (`DROP TABLE`) y reiniciar secuencias de autoincremento.
- 💾 **Exportación a CSV:** Funcionalidad para guardar el contenido visualizado de la tabla directamente en un archivo `.csv` con compatibilidad de codificación utf-8.

## Instalación

```bash
git clone https://github.com/IamNotReal12/Dynamic-table-creator.git
cd Dynamic-table-creator
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

## Ejecución

```bash
python DataBase.py
```

## Estructura de cada tabla

```sql
CREATE TABLE nombre (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    socio       TEXT    NOT NULL,
    plan        TEXT    NOT NULL,
    peso_kg     REAL    NOT NULL,
    proteina_g  INTEGER NOT NULL,
    asistencias INTEGER DEFAULT 0
);
```

## Limitación conocida

El nombre de la tabla y del campo se insertan directamente en la consulta SQL. Es un proyecto académico: no lo uses con datos de terceros.

## Licencia

[MIT](LICENSE)
