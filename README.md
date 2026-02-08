# 📊Análisis de reacción y recuperación del mercado basado en eventos (SQL)

## 📌Descripción

Este proyecto reúne una colección de análisis cuantitativos orientados a eventos negativos de mercado, desarrollados íntegramente en SQL, con foco en reacción del precio, volatilidad, tendencia y velocidad de recuperación tras shocks informativos.

El repositorio busca entender cómo, cuánto y cuán rápido se recuperan los activos luego de eventos adversos como downgrades, integrando señales técnicas y contexto de mercado.

## 🎯Objetivos del Proyecto

- Analizar la reacción del mercado a eventos negativos
- Medir la duración de la fase de recuperación
- Estudiar la correlación entre severidad del evento y tiempo de recuperación
- Integrar eventos con tendencia y volatilidad
- Detectar regímenes de riesgo y resiliencia
- Demostrar uso avanzado de SQL aplicado a finanzas

## 🧠Enfoque Analítico

El proyecto combina:
- Eventos negativos (downgrades, noticias adversas)
- Medición de días hasta recuperación
- Análisis de correlaciones
- Indicadores técnicos (tendencia y volatilidad)
- Análisis pre y post evento
- Agregación a nivel activo, industria y sector

Preguntas clave:
- ¿Cuánto tarda un activo en recuperarse tras un downgrade?
- ¿Existe relación entre severidad del evento y recuperación?
- ¿Qué sectores son más resilientes?
- ¿Cómo influye el régimen de mercado?

## 🗂️Contenido del Repositorio

📁 Insights Principales

- Clasificación de Tickers por Robustez de la Tendencia (ADX)
- Confirmación de Tendencia Fuerte
- Clasificación de Eventos por Volatilidad Post-Evento
- Cobertura de la Volatilidad Sectorial por Eventos
- Cobertura de Noticias y Volatilidad Implícita (Kurtosis)
- Coincidencia de Eventos Negativos en la Industria
- Coincidencia de Extremos Técnicos y Noticias
- Compresión de Volatilidad previa a M&A
- Correlación de Días de Recuperación tras Downgrades
- Cada análisis está implementado como un query SQL independiente, enfocado en una dimensión específica del comportamiento post-evento.

## 🧮Tecnologías Utilizadas

- SQL
- Bases de datos relacionales
- Compatible con PostgreSQL / MySQL / BigQuery

## 🗃️Modelo de Datos (conceptual)

- tickers
- ticker_id
- nombre_empresa
- sector
- industria
- eventos / downgrades
- ticker_id
- fecha_evento
- tipo_evento
- severidad
- indicadores_tecnicos
- ticker_id
- fecha
- tendencia, volatilidad

## 📈Casos de Uso

- Análisis de resiliencia de activos
- Evaluación de riesgo post-downgrade
- Research event-driven
- Comparación sectorial de recuperación
- Soporte a gestión de riesgo

## ⚠️Consideraciones

- La recuperación depende del contexto de mercado
- La correlación no implica causalidad
- Recomendado complementar con:
- análisis macroeconómico
- validación histórica
- gestión de riesgo

## 🚀Posibles Extensiones

- Score de resiliencia por activo
- Modelos predictivos de recuperación
- Integración con Python / BI
- Visualización de curvas de recuperación

## 👤Autor

Flavia Hepp
Event-Driven Market Reaction & Recovery Analytics · SQL
