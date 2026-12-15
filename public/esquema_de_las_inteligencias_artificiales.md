# Organigrama de la Inteligencia Artificial (IA)

> Esquema jerárquico de las clasificaciones, ramas y tecnologías de la IA.

```mermaid
graph TD
    classDef root fill:#0284c7,stroke:#38bdf8,stroke-width:2px,color:#fff,font-weight:bold;
    classDef c1 fill:#0891b2,stroke:#22d3ee,stroke-width:2px,color:#fff,font-weight:bold;
    classDef c2 fill:#7c3aed,stroke:#a78bfa,stroke-width:2px,color:#fff,font-weight:bold;
    classDef c3 fill:#059669,stroke:#34d399,stroke-width:2px,color:#fff,font-weight:bold;
    classDef c4 fill:#ea580c,stroke:#fb923c,stroke-width:2px,color:#fff,font-weight:bold;
    classDef node fill:#1e293b,stroke:#64748b,stroke-width:1px,color:#f8fafc;

    IA["INTELIGENCIA ARTIFICIAL (IA)<br/>Simulación de procesos de inteligencia humana"]:::root

    IA --> R1["1. POR CAPACIDAD (Teórica)"]:::c1
    IA --> R2["2. POR FUNCIONAMIENTO"]:::c2
    IA --> R3["3. RAMAS TECNOLÓGICAS"]:::c3
    IA --> R4["4. IA GENERATIVA (GenAI)"]:::c4

    R1 --> R1A["IA Débil / Estrecha (ANI)<br/>Tareas específicas: asistentes, traductores"]:::node
    R1 --> R1B["IA General (AGI)<br/>Razonamiento humano (teórica)"]:::node
    R1 --> R1C["Superinteligencia (ASI)<br/>Supera capacidad humana (hipotética)"]:::node

    R2 --> R2A["Máquinas Reactivas<br/>Sin memoria (ej. Deep Blue)"]:::node
    R2 --> R2B["Memoria Limitada<br/>Datos históricos (autos autónomos, LLMs)"]:::node
    R2 --> R2C["Teoría de la Mente<br/>Emociones y creencias (en desarrollo)"]:::node
    R2 --> R2D["Autoconciencia<br/>Conciencia propia (hipotética)"]:::node

    R3 --> ML["Machine Learning<br/>Supervisado / No Supervisado / Refuerzo"]:::node
    R3 --> DL["Deep Learning<br/>ANN / CNN (Visión) / Transformers (GPT)"]:::node
    R3 --> NLP["Procesamiento de Lenguaje (NLP)<br/>Traducción, chatbots, análisis"]:::node
    R3 --> CV["Visión por Computadora<br/>Detección de objetos, OCR"]:::node
    R3 --> ROB["Robótica y Sistemas Autónomos<br/>Control, navegación, automatización"]:::node

    R4 --> R4A["Modelos de Lenguaje (LLMs)<br/>Generación de texto y código"]:::node
    R4 --> R4B["Difusión y GANs<br/>Imágenes, video y audio"]:::node
    R4 --> R4C["Sistemas Multimodales<br/>Texto + Imagen + Audio + Código"]:::node