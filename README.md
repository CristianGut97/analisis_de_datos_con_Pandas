# 📈 Análisis de Datos de Acciones con Pandas y Automatización

Este proyecto realiza un análisis técnico básico de acciones financieras utilizando la librería `yfinance` y automatiza el envío de los resultados por correo electrónico mediante herramientas de automatización de interfaz de usuario (`pyautogui`).

---

## 🚀 Funcionalidades

*   **🔍 Obtención de Datos:** Descarga automática de historiales de cotización desde Yahoo Finance.
*   **📊 Análisis Técnico:**
    *   Cálculo de Cotización Máxima.
    *   Cálculo de Cotización Mínima.
    *   Cálculo del Valor Medio.
*   **📉 Visualización:** Gráficos de evolución de precios mediante `matplotlib`.
*   **📧 Automatización de Reportes:** Envío automático de los resultados vía email interactuando con el navegador.

---

## 🛠️ Requisitos Técnico

El proyecto requiere las siguientes librerías de Python:

*   `pandas`: Para el manejo y análisis de estructuras de datos.
*   `yfinance`: Para acceder a la API de Yahoo Finance.
*   `matplotlib`: Para la generación de gráficos.
*   `pyautogui` & `pyperclip`: Para la automatización del envío de correos.

---

## 📁 Estructura del Repositorio

```text
.
├── notebooks/
│   └── Analisis_de_datos.ipynb  # Notebook principal con el análisis
├── .gitignore                   # Archivos ignorados por Git
├── requirements.txt             # Dependencias del proyecto
└── README.md                    # Documentación del proyecto
```

---

## ⚙️ Instalación y Uso

1.  **Clonar el repositorio:**
    ```bash
    git clone <url-del-repo>
    cd analisis_de_datos_con_Pandas
    ```

2.  **Instalar dependencias:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Ejecutar el Notebook:**
    Abre el archivo `notebooks/Analisis_de_datos.ipynb` en tu entorno de Jupyter (VS Code, JupyterLab, etc.) y ejecuta las celdas secuencialmente.

---

## ⚠️ Notas de Automatización

El módulo de envío de correo utiliza `pyautogui`, lo que significa que tomará el control del ratón y el teclado de tu computadora. Asegúrate de:
*   Tener el navegador abierto en la página de tu correo.
*   No mover el ratón manualmente mientras el script está en ejecución.

---

Desarrollado con ❤️ para el análisis de datos.
