# 🍺 `odoo-brewery-traceability` — ERP Cervecero, Trazabilidad & Dashboard Analítico (BIA)

![Odoo 18](https://img.shields.io/badge/Odoo-18.0-714B67?logo=odoo&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

Plataforma integral de **trazabilidad end-to-end para cervecería artesanal** construida sobre **Odoo 18.0** y **PostgreSQL 15**, acompañada de un **Dashboard Analítico externo (FastAPI + Chart.js)** y un asistente conversacional de IA (**Don Pilsen / BIA**) para consulta operativa, auditoría de lotes y simulación de márgenes.

---

## 📸 Dashboard Analítico (Modo Oscuro)

![Dashboard Analítico Cervecero (Modo Oscuro)](docs/dashboard_dark.png)

---

## ✨ Capacidades Principales

- **Trazabilidad lote a lote (`cerveceria_odoo`)**: recetas maestras, lotes de insumos con alertas preventivas de stock bajo ($\le 2\times$ consumo promedio), flujo de cocción por estados (`draft` → `mashing` → `fermenting` → `ready` → `done`), control de calidad y rendimiento ($\text{L/Kg}$).
- **Control comercial y financiero**: herencia sobre `product.template` y `sale.order.line` con precios diferenciados **B2B / B2C**, bloqueo de sobreventa sobre litros disponibles, validación de NIF único, control de rango de rentabilidad (`1.2x` – `2.5x`) e inmutabilidad en lotes terminados.
- **Analítica interna y externa**: vistas Pivot/Graph y Top 3 dentro de Odoo, más un dashboard oscuro externo con filtros dinámicos, exportación a PDF y chat streaming con *Don Pilsen*.

---

## 🏗️ Arquitectura de Contenedores

```mermaid
flowchart LR
    UI["Frontend Dashboard\n(HTML / Chart.js)"] -->|REST + SSE| API["FastAPI + Agente BIA\n(:8000)"]
    Odoo["Odoo 18.0 ERP\n(cerveceria_odoo :8069)"] <-->|ORM| DB[("PostgreSQL 15\n(:5432)")]
    API -->|SQL directo| DB
    API -->|LLM Inference| LLM["Ollama (:11434)\n/ Groq API"]
```

---

## ⚖️ Decisiones de Diseño y Trade-offs

- **Lectura directa a PostgreSQL desde FastAPI**: se priorizó baja latencia y flexibilidad en agregaciones analíticas SQL frente al uso del ORM de Odoo, asumiendo como trade-off que estas consultas omiten reglas de registro (`ir.rule`) y validaciones de negocio del ERP.
- **Acciones del LLM en entorno demo (`cancelar_lote`, `vender_lote`)**: las escrituras directas ejecutadas por *Don Pilsen* están pensadas únicamente para demostración ágil; en un entorno productivo deben pasar por la API/ORM de Odoo y exigir confirmación **human-in-the-loop** antes de mutar datos críticos.

---

## 📦 Estructura del Repositorio

- `addons_custom/cerveceria_odoo/`: Módulo principal de Odoo 18 (*Trazabilidad Cervecera ERP*).
- `dashboard_externo/`: API RESTful en FastAPI (`main.py`) y frontend estático (`index.html`, `app.js`).
- `config/odoo.conf` y `docker-compose.yml`: Definición de servicios Docker (Odoo 18, PostgreSQL 15 y Ollama).
- `.env.example`: Plantilla de variables de entorno para base de datos y proveedor LLM.

---

## 🚀 Puesta en Marcha Rápida

1. **Configurar variables de entorno y credenciales**:
   ```bash
   cp .env.example .env
   ```
   Edita `.env` con tus contraseñas y API key, y actualiza `admin_passwd` y `db_password` en `config/odoo.conf`.

2. **Levantar contenedores (Odoo, PostgreSQL y Ollama)**:
   ```bash
   docker compose up -d
   ```

3. **Ejecutar el Dashboard Analítico externo**:
   ```bash
   cd dashboard_externo
   pip install -r requirements.txt
   uvicorn main:app --reload
   ```
   Luego abre `dashboard_externo/index.html` en tu navegador.

---

## 📄 Licencia

Distribuido bajo licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
