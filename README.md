# Agente de IA con n8n para consultar documentación de Flutter

Este proyecto es una práctica realizada como parte de la inmersión en Agentes de IA, enfocada en comprender cómo estructurar un agente usando n8n, herramientas externas y recuperación de información desde documentación técnica.

El objetivo principal fue construir un flujo en n8n donde un agente de IA pueda consultar la documentación oficial de Flutter y responder preguntas usando información obtenida desde páginas reales de la documentación.

---

## Objetivo del proyecto

El propósito de este proyecto fue crear un agente capaz de:

- Recibir preguntas desde un chat.
- Usar un modelo de lenguaje conectado al AI Agent.
- Consultar documentación externa mediante herramientas HTTP.
- Obtener páginas disponibles de la documentación oficial de Flutter.
- Leer una página específica cuando el agente necesite más contexto.
- Responder al usuario en español con base en la información consultada.

Este flujo es una primera aproximación a un sistema tipo RAG, aunque en esta versión todavía no se utiliza una base vectorial ni embeddings persistentes.

---

## ¿Qué intenté construir?

Intenté construir un agente en n8n que pudiera consultar la documentación oficial de Flutter de forma dinámica.

La idea inicial era que el agente no respondiera únicamente con el conocimiento interno del modelo, sino que pudiera usar herramientas para buscar información actual o específica dentro de la documentación.

Para eso conecté el AI Agent con dos herramientas HTTP:

1. Una herramienta para obtener el sitemap de Flutter.
2. Una herramienta para leer una página específica de la documentación.

---

## Arquitectura del flujo

El flujo principal está compuesto por los siguientes nodos:

```text
When chat message received
        ↓
     AI Agent
      ├── Chat Model
      ├── Simple Memory
      ├── obtener_sitemap_flutter
      └── leer_pagina_flutter