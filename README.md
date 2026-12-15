# Credit Risk Scoring | Machine Learning & Generative AI

Sistema de evaluación del riesgo crediticio que integra modelos tradicionales de Machine Learning con capacidades de IA generativa mediante APIs REST y Model Context Protocol (MCP).

## Descripción del proyecto

El proyecto muestra cómo combinar modelos predictivos y modelos de lenguaje (LLMs) para facilitar la toma de decisiones en la gestión del riesgo crediticio.

La solución permite estimar la pérdida esperada de una operación de crédito y, ante escenarios de riesgo elevado, generar y evaluar alternativas que permitan reducir el riesgo, acompañadas de explicaciones en lenguaje natural.

## Demo interactiva

- [Acceder a la aplicación — Streamlit](https://credit-risk-streamlit.onrender.com)
- [Consultar la documentación de la API — FastAPI](https://credit-risk-scoring-f923.onrender.com/docs)

La aplicación está desplegada en el plan gratuito de Render, por lo que la primera carga puede demorarse debido al arranque en frío de los servicios.

## Contexto de negocio

Las entidades financieras necesitan evaluar el riesgo asociado a las operaciones de crédito y estimar las posibles pérdidas derivadas del incumplimiento de los préstamos.

El sistema utiliza tres modelos predictivos para estimar los principales componentes del riesgo crediticio:

| Métrica | Descripción |
|---|---|
| PD | Probabilidad de incumplimiento (Probability of Default). |
| EAD | Exposición en el momento del incumplimiento (Exposure at Default). |
| LGD | Pérdida en caso de incumplimiento (Loss Given Default). |
| EL | Pérdida esperada (Expected Loss), calculada a partir de las métricas anteriores. |

La combinación de estas métricas permite cuantificar la pérdida esperada asociada a cada operación simulada.

## Arquitectura de la solución

El proyecto integra tres áreas tecnológicas:

- **Machine Learning:** modelos predictivos para la estimación de PD, EAD y LGD.
- **ML Deployment:** despliegue de modelos mediante una API REST desarrollada con FastAPI y una aplicación interactiva en Streamlit.
- **IA generativa:** integración de OpenAI Responses API con un servidor MCP personalizado.

<img width="1448" height="1086" alt="image" src="https://github.com/user-attachments/assets/d974cb60-cb71-40bb-a4cf-511210e824e5" />


El servidor MCP reutiliza los modelos predictivos existentes para generar, evaluar, filtrar y ordenar escenarios alternativos de financiación.

El LLM interpreta y explica los resultados obtenidos, sin sustituir los modelos predictivos ni realizar directamente los cálculos de riesgo.

## Principales funcionalidades

- Simulación interactiva de operaciones de crédito.
- Evaluación del riesgo mediante modelos de Machine Learning.
- Cálculo y visualización de la pérdida esperada.
- Activación de un asistente de IA ante escenarios de riesgo elevado.
- Generación automática de alternativas modificando el importe y el plazo del préstamo.
- Evaluación y ranking de escenarios mediante criterios deterministas.
- Interpretación de resultados en lenguaje natural.
- Autenticación del servidor MCP y mecanismos de control de consumo de la API.
- Despliegue de la solución en la nube.

## Tecnologías utilizadas

| Área | Tecnologías |
|---|---|
| Programación | Python |
| Procesamiento de datos | pandas, NumPy |
| Machine Learning | scikit-learn |
| Backend | FastAPI, Uvicorn |
| Frontend | Streamlit, ECharts |
| IA generativa | OpenAI Responses API |
| Integración de IA | Model Context Protocol (MCP) |
| Despliegue | Render |
| Control de versiones | Git, GitHub |

## Contexto del proyecto

El proyecto tiene su origen en un caso práctico desarrollado en el entorno formativo de Data Science for Business (DS4B), ampliado posteriormente para explorar la integración de modelos tradicionales de Machine Learning con las nuevas capacidades de IA generativa mediante APIs y MCP.

Este repositorio público recoge la documentación y presentación del proyecto, así como el acceso a la demostración funcional. El código fuente, los modelos entrenados y los recursos de implementación se mantienen en un repositorio privado.

## Consideraciones y limitaciones

La aplicación tiene una finalidad formativa y demostrativa. Utiliza perfiles de clientes sintéticos y los modelos no están validados para su utilización en operaciones crediticias reales.

Las explicaciones generadas mediante IA facilitan la interpretación de los resultados, pero no sustituyen el criterio humano ni constituyen decisiones de concesión de crédito.

## Autor

**Jorge Arias**

Data Science · Machine Learning · Applied AI
