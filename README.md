# 💧 Smart Water Meter & Analytics System

Sistema inteligente de monitoreo de consumo de agua desarrollado con Python, Flask, SQLite y Arduino.

El proyecto permite visualizar lecturas de flujo de agua en tiempo real, almacenar históricos de consumo, generar predicciones y mostrar alertas mediante un dashboard web.

---

# 📌 Características principales

* 📡 Lectura de flujo de agua en tiempo real
* 📊 Dashboard web interactivo
* 🗄️ Almacenamiento de datos en SQLite
* 🤖 Predicción de consumo usando análisis de datos
* 🚨 Sistema de alertas por consumo elevado
* 🔌 Integración con Arduino y pantalla LCD
* 📈 Histórico de consumo por hora, día, semana, mes y año
* 🌐 API REST con Flask

---

# 🛠️ Tecnologías utilizadas

## Backend

* Python 3
* Flask
* SQLite

## Frontend

* HTML
* CSS
* JavaScript

## Hardware

* Arduino
* Sensor de flujo de agua
* Pantalla LCD

---

# 📂 Estructura del proyecto

```bash
smart_water_meter/
│
├── app.py
├── requirements.txt
├── watermeter.db
├── serial_sender.py
│
├── models/
│   ├── gestor_alertas.py
│   ├── gestor_consumo.py
│   ├── modelo_predictivo.py
│   └── sensor_real.py
│
├── utils/
│   └── inicializador_db.py
│
├── templates/
│   └── index.html
│
└── arduino/
```

---

# ⚙️ Instalación

## 1. Clonar el repositorio

```bash
git clone https://github.com/RoyEspinosa/smart_water_meter.git
cd smart_water_meter
```

## 2. Crear entorno virtual

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### macOS / Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

---

# 📦 Instalar dependencias

```bash
pip install -r requirements.txt
```

---

# ▶️ Ejecutar el proyecto

```bash
python app.py
```

Servidor disponible en:

```bash
http://localhost:5001
```

---

# 📡 Endpoints de la API

| Método | Endpoint                    | Descripción                    |
| ------ | --------------------------- | ------------------------------ |
| GET    | `/api/lectura-actual`       | Obtiene lectura en tiempo real |
| GET    | `/api/historico/<periodo>`  | Histórico de consumo           |
| GET    | `/api/prediccion/<periodo>` | Predicción de consumo          |
| GET    | `/api/resumen`              | Estadísticas generales         |
| GET    | `/api/estado-sensor`        | Estado del sensor              |
| GET    | `/api/alertas`              | Historial de alertas           |

---

# 📊 Dashboard

El dashboard web permite:

* Visualizar consumo en tiempo real
* Consultar históricos
* Mostrar alertas
* Analizar tendencias de consumo
* Supervisar el estado del sensor

---

# 🔌 Integración con Arduino

El proyecto está preparado para conectarse con Arduino y recibir datos desde un sensor de flujo.

La comunicación se realiza mediante puerto serial USB.

## Funcionalidades actuales

* Simulación de flujo de agua
* Envío de datos al Arduino
* Visualización en pantalla LCD
* Comunicación en tiempo real

---

# 🧠 Arquitectura del sistema

```text
Sensor de Flujo
       ↓
Arduino + LCD
       ↓
Puerto Serial USB
       ↓
Python / Flask
       ↓
SQLite Database
       ↓
Dashboard Web
```

---

# 🚀 Futuras mejoras

* Integración con ESP32
* Comunicación MQTT
* Alertas por correo o SMS
* Autenticación de usuarios
* Panel administrativo
* Machine Learning avanzado
* Aplicación móvil

---

# 👨‍💻 Equipo de desarrollo

Proyecto desarrollado por el Equipo 7 — UPAEP.

### Integrantes

* Rodrigo Espinosa
* Manuel Castillo
* Jesus Pineda
---

# 📄 Licencia

Este proyecto es de uso académico y educativo.

---

# ⭐ Recomendación

Si el proyecto te resulta útil o interesante:

* Dale una estrella ⭐ al repositorio
* Comparte el proyecto
* Contribuye con mejoras
