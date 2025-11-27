# Google Business Profile AI Responder (n8n)

Este proyecto contiene un flujo de trabajo de **n8n** diseñado para automatizar la gestión y respuesta de reseñas en **Google Business Profile** utilizando inteligencia artificial (**Google Gemini**).

El flujo está dividido en dos partes principales:
1.  **Modo Prueba (Test)**: Simula reseñas con datos ficticios para verificar la lógica de análisis y generación de respuestas.
2.  **Modo Real (Producción)**: Obtiene reseñas reales de tu perfil de negocio y genera respuestas automáticas.

## Características

-   **Análisis de Sentimiento**: Clasifica las reseñas en positivas, neutrales o negativas.
-   **Generación de Respuestas con IA**: Utiliza Google Gemini para redactar respuestas profesionales, empáticas y personalizadas.
-   **Reglas de Negocio**: Aplica reglas específicas según la puntuación (estrellas) y el contenido (e.g., invitar a contactar en caso de quejas).
-   **Registro en Google Sheets**: Guarda un registro de las reseñas analizadas y las respuestas generadas (en el flujo de prueba).

## Requisitos Previos

Para utilizar este flujo de trabajo necesitas:

-   Una instancia de **n8n** (versión reciente).
-   Credenciales de **Google Cloud Platform** configuradas en n8n para:
    -   **Google Business Profile API** (para leer reseñas).
    -   **Google Sheets API** (para guardar registros).
    -   **Google Gemini (PaLM) API** (para generar las respuestas).

## Instalación y Configuración

1.  **Descarga** el archivo `workflow.json` de este repositorio.
2.  **Importa** el flujo en tu instancia de n8n (**Workflows** > **Import from File**).
3.  **Configura las Credenciales**:
    -   Asegúrate de tener configuradas las credenciales de Google (Sheets, Business Profile, Gemini) en n8n.
4.  **Actualiza los Nodos**:
    -   Busca los nodos de **Google Sheets** y reemplaza `YOUR_SPREADSHEET_ID` con el ID de tu hoja de cálculo.
    -   Busca el nodo de **Google Business Profile** y selecciona tu cuenta y ubicación real (los valores `YOUR_ACCOUNT_ID` y `YOUR_LOCATION_ID` son marcadores de posición).

## Estructura del Flujo

### 1. Flujo de Prueba (Test)
-   **Trigger**: Manual (al hacer clic en "Execute Workflow").
-   **Datos**: Genera un conjunto de reseñas falsas (Code Node) que cubren varios casos (éxito, quejas, spam, idioma extranjero, etc.).
-   **Proceso**: Analiza cada reseña con Gemini y guarda el resultado en una hoja de cálculo de Google Sheets.

### 2. Flujo Real (Producción)
-   **Trigger**: Programado (Schedule Trigger) cada 15 minutos.
-   **Datos**: Obtiene las reseñas reales de tu cuenta de Google Business Profile.
-   **Proceso**: Filtra las reseñas que ya tienen respuesta (para no duplicar) y utiliza Gemini para generar una respuesta adecuada.
    -   *Nota: Actualmente el flujo genera la respuesta pero requiere un nodo final para publicarla automáticamente en Google Business Profile o guardarla para revisión.*

## Personalización

Puedes modificar el "System Prompt" en los nodos de **Google Gemini** para ajustar el tono de voz, las reglas de respuesta o el idioma predeterminado de tu negocio.
