# EcoSmart Budget

EcoSmart Budget es una aplicación web hecha con Django para gestionar finanzas personales. Permite registrar ingresos y gastos, organizar movimientos por categorías, crear presupuestos mensuales, revisar el dinero restante, analizar hábitos de gasto, definir objetivos de ahorro y exportar reportes en PDF o Excel.

El proyecto está preparado como entrega académica: mantiene una estructura sencilla, código separado por responsabilidades y documentación en español para que sea fácil de revisar.

## Funcionalidades

| Código | Funcionalidad | Estado |
| --- | --- | --- |
| FR1 | Registro de usuarios | Completado |
| FR2 | Inicio y cierre de sesión | Completado |
| FR3 | Registro de ingresos | Completado |
| FR4 | Registro de gastos | Completado |
| FR5 | Presupuestos mensuales por categoría | Completado |
| FR6 | Historial de transacciones | Completado |
| FR7 | Gráficas de ingresos y gastos | Completado |
| FR8 | Gestión de categorías personalizadas | Completado |
| FR9 | Validación de datos financieros | Completado |
| FR10 | Cálculo de presupuesto restante | Completado |
| FR11 | Dashboard financiero | Completado |
| FR15 | Objetivos de ahorro | Completado |
| FR16 | Seguimiento del progreso de ahorro | Completado |
| FR18 | Filtros por tipo, categoría y fechas | Completado |
| FR20 | Estadísticas financieras | Completado |

## Tecnologías

- Python
- Django
- SQLite
- Bootstrap Icons
- Chart.js
- ReportLab para PDF
- OpenPyXL para Excel

## Instalación

Desde la raíz del repositorio:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
```

Si ya existe el entorno virtual del proyecto, se puede usar directamente:

```bash
./.venv/bin/python manage.py migrate
```

## Ejecución

```bash
./.venv/bin/python manage.py runserver
```

Después abre:

```text
http://127.0.0.1:8000/
```

## Pruebas

```bash
./.venv/bin/python manage.py check
./.venv/bin/python manage.py test budget
```

Las pruebas cubren:

- Totales de ingresos y gastos aislados por usuario.
- Validación de montos positivos.
- Estados del presupuesto: OK, Crítico y Tope Máximo.
- Filtros del historial por tipo, categoría y fechas.
- Progreso de objetivos de ahorro.

## Estructura del proyecto

```text
EcoSmart-Budget/
├── manage.py
├── requirements.txt
├── README.md
└── EcoSmart/
    ├── EcoSmart/
    │   ├── settings.py
    │   ├── urls.py
    │   ├── asgi.py
    │   └── wsgi.py
    ├── budget/
    │   ├── models.py
    │   ├── formularios.py
    │   ├── servicios.py
    │   ├── reportes.py
    │   ├── views.py
    │   ├── urls.py
    │   └── tests.py
    ├── static/
    │   ├── css/
    │   └── img/
    └── templates/
        ├── base.html
        └── budget/
```

## Rutas principales

| Ruta | Descripción |
| --- | --- |
| `/` | Dashboard principal |
| `/login/` | Inicio de sesión |
| `/registro/` | Registro de usuario |
| `/ingreso/` | Registro y listado de ingresos |
| `/gasto/` | Registro y listado de gastos |
| `/historial/` | Historial de transacciones con filtros |
| `/categorias/` | Gestión de categorías |
| `/presupuesto/` | Creación de presupuestos |
| `/presupuesto/restante/` | Presupuesto restante del mes actual |
| `/estadisticas/` | Indicadores financieros |
| `/analizar-habitos/` | Análisis de hábitos de gasto |
| `/ahorro/objetivo/` | Objetivos de ahorro |
| `/reportes/pdf/` | Centro de descarga de reportes |

## Refactorización aplicada

La lógica se separó para que el código sea más fácil de explicar:

- `formularios.py`: contiene validaciones de ingresos, gastos, presupuestos, categorías y ahorro.
- `servicios.py`: contiene cálculos financieros, filtros, estadísticas, estados de presupuesto y progreso de ahorro.
- `reportes.py`: contiene la generación de PDF y Excel.
- `views.py`: queda como capa de coordinación entre formularios, servicios, plantillas y respuestas HTTP.

También se configuró el idioma en español de Colombia y la zona horaria de Bogotá en `EcoSmart/EcoSmart/settings.py`.

## Notas para entrega

- La base de datos SQLite local no debe subirse al repositorio.
- Los archivos `__pycache__` y `.pyc` son generados por Python y no forman parte del código fuente.
- La estructura canónica usa el `manage.py` de la raíz del repositorio.
