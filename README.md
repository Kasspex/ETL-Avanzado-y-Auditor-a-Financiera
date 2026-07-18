# 📊 ETL Avanzado y Auditoría Financiera en Power BI

Bienvenido a este repositorio. Aquí se agrupan dos proyectos prácticos de inteligencia de negocios orientados a la limpieza de datos complejos y la auditoría financiera, demostrando el ciclo completo de vida del dato: desde la extracción y transformación (ETL) hasta el modelado relacional y la creación de medidas analíticas.

## 🛠️ Tecnologías y Herramientas Utilizadas
* **Power BI Desktop:** Modelado de datos y visualización.
* **Power Query & Lenguaje M:** Procesamiento ETL, limpieza profunda y lógica condicional.
* **DAX (Data Analysis Expressions):** Creación de medidas avanzadas para auditoría y evaluación de métricas de negocio.
* **Modelado Relacional:** Estructuración de esquemas de datos (1 a muchos, filtros cruzados).

---

## 📁 Estructura del Repositorio

### 1. Limpieza de Datos - Dirty Cafe Sales (`/Limpieza_DirtyCafe`)
Este proyecto se centra en la ingeniería de características y la recuperación integral de un conjunto de datos transaccionales con múltiples valores nulos y errores de registro (10,000 filas).

* **Reto Técnico:** Aplicar una política estricta de "cero eliminación" (cero pérdida de datos).
* **Solución:** Se diseñó un pipeline ETL en Power Query utilizando lenguaje M para realizar imputaciones matemáticas condicionales en cascada sobre columnas críticas (`Precio`, `Cantidad`, `Total`, `Ubicación` y `Método de Pago`).
* **Impacto:** Transformación de un dataset "sucio" en una base de datos íntegra y lista para el consumo analítico, sin sacrificar el volumen histórico de la información.

### 2. Auditoría de Módulo de Caja (`/Auditoria-Caja`)
Este proyecto simula un entorno real de auditoría sobre un subsistema de ventas al retal extraído de una base de datos normalizada en Oracle 11g.

* **Reto Técnico:** Identificar y corregir descuadres financieros introducidos a propósito en las transacciones entre los montos pagados y los valores totales de venta.
* **Solución:** 
  * Estructuración de un modelo de datos relacional robusto garantizando la correcta propagación de filtros.
  * Desarrollo de métricas con funciones iterativas DAX (`SUMX`, `CALCULATE`) para la detección automatizada de los descuadres exactos por factura (`Valor_Cuadre`).
  * Aplicación de transformaciones correctivas dinámicas en Power Query (`if...then...else`) para ajustar los montos directamente en la fuente sin alterar el histórico de precios.
* **Impacto:** Automatización de un proceso de auditoría contable que garantiza cuadres de caja exactos ($0 de diferencia) y reporta métricas precisas sobre los medios de pago utilizados.

---

## 👨‍💻 Autor

**Andrés Felipe Homez Parada**  
*Ingeniero de Sistemas en formación & Desarrollador Full Stack*  
Enfocado en la creación de soluciones tecnológicas integrales, desde el desarrollo de software hasta el análisis de datos a gran escala.
