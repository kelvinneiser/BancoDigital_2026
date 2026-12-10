## 🏦 Proyecto Big Data – Gestión de Datos Bancarios con Python, MongoDB y GitHub
## 📘 Descripción General

Este proyecto tiene como objetivo enseñar a los estudiantes los conceptos fundamentales de Big Data, integrando herramientas modernas de desarrollo como Python, MongoDB, Git, y Visual Studio Code.

El proyecto simula un caso real del sector bancario, desde la creación y depuración de datos, hasta su almacenamiento en una base de datos NoSQL y visualización analítica, aplicando buenas prácticas de versionamiento con GitHub.

## 🚀 Fases del Proyecto

### 🧩 1. Preparación del entorno
### 📁 2. Generación y limpieza de datos
### 🍃 3. Almacenamiento en MongoDB
### 📊 4. Visualización de datos

## 🧠 Competencias a Desarrollar

- Dominio básico de Big Data y NoSQL.
- Manejo de Git y GitHub en proyectos colaborativos.
- Uso de Visual Studio Code como entorno profesional.
- Creación, limpieza y análisis de datos con Python, Pandas y Numpy.
- Conexión y manipulación de bases de datos MongoDB.
- Visualización de datos usando Matplotlib.

## 🗂️ Estructura del Proyecto

```bash
BancoDigital_2026/
│
├── scripts/
│   ├── 1_Create_files.ipynb
│   ├── 2_Create_base.ipynb
│   ├── 3_Random_data_banco.ipynb
│   ├── 4_ETL_bank.ipynb
│   ├── 5_Integrated_NoSQL.ipynb
│   └── 6_Visualization_report.ipynb
│
├── data/
├── database/
├── docs/
├── evidence/
├── jenkins/
├── myenv/
├── .gitignore
└── README.md
```

### Ejecucion de los notebooks

Instala las dependencias con `pip install -r requirements.txt` y ejecuta los notebooks en orden del 1 al 6. El notebook 2 crea `data/base.csv` con las columnas `Num_Cta`, `Cli_Codigo`, `TipoCuenta`, `Sucursal`, `FechaApertura` y `Saldo`. El notebook 3 genera un millon de registros sinteticos en `data/bancos.csv`; el 4 valida y limpia los datos en `data/bancos_etl.csv`. El notebook 5 carga las cuentas en MongoDB y requiere una instancia activa; permite configurar `MONGODB_URI` y `MONGODB_DATABASE` como variables de entorno. El notebook 6 genera indicadores, tablas y graficos dentro de `evidence/`.
