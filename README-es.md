# Iceberg Law
**Sistema de Extracción y Auditoría Legal Automatizada para Documentación Notarial**

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_3_Flash-1A73E8?style=for-the-badge&logo=google&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scraping](https://img.shields.io/badge/BeautifulSoup_&_Requests-FF9900?style=for-the-badge&logo=python&logoColor=white)
![PyMuPDF](https://img.shields.io/badge/PyMuPDF_&_pdfplumber-CC0000?style=for-the-badge&logo=adobe-acrobat-reader&logoColor=white)

> **Iceberg Law** es un motor SaaS B2B de procesamiento documental diseñado para transformar jerga legal desestructurada en bases de datos accionables. Combina LLMs multimodales de última generación con web scraping en tiempo real para extraer, estandarizar y auditar activos inmobiliarios y facturación en milisegundos.

---

## El Problema Legal y Administrativo
Los despachos de abogados, notarías y gestorías pierden cientos de horas facturables en la lectura y transcripción manual de escrituras, inventarios y facturas en formato PDF. 

Este proceso se agrava al lidiar con datos no estandarizados, unidades de medida arcaicas (hanegadas, brazas) y errores tipográficos humanos en referencias oficiales. El resultado es un cuello de botella administrativo severo, falta de trazabilidad y bases de datos obsoletas que impiden el análisis financiero de los activos.

## La Solución
Iceberg Law automatiza la extracción de datos complejos y su validación gubernamental mediante un flujo de trabajo híbrido. Elimina el error de transcripción humano, estandariza las métricas y convierte archivos estáticos (PDFs) en inteligencia de negocio dinámica.

---

## Arquitectura Técnica (Pipeline de 4 Fases)

El proyecto opera mediante un pipeline robusto de ingeniería de datos en Python que orquesta Inteligencia Artificial, visión por computador y extracción web.

### Fase 1: Ingesta Híbrida y Extracción Multimodal
El sistema recibe documentos crudos (PDFs multipágina o archivos de texto). Se utiliza **pdfplumber** para la extracción de texto estructurado y **PyMuPDF** para aislar imágenes. Todo el contexto se envía a **Gemini 3 Flash Preview** (vía OpenRouter) utilizando *Prompt Engineering* altamente restrictivo para forzar una salida JSON determinista.

### Fase 2: Auditoría en Tiempo Real (Scraping Oficial)
El motor aísla entidades críticas (como la Referencia Catastral) y ejecuta un script de Web Scraping automático utilizando **Requests** y **BeautifulSoup** contra la Sede Electrónica del Catastro. Se extrae el HTML crudo oficial para validar la existencia, titularidad y características reales de la parcela frente a lo dictado por el notario.

### Fase 3: Motor Algorítmico y Transformación de Negocio
El sistema procesa el JSON validado y ejecuta scripts de conversión algorítmica. 
- Normaliza unidades históricas de superficie (ej. convierte *Hanegadas* a metros cuadrados).
- Calcula desviaciones porcentuales entre la superficie registrada en la escritura y la superficie real reportada por el Catastro.
- Clasifica la naturaleza del activo y el régimen económico.

### Fase 4: Volcado Estructurado (ETL)
Utilizando **Pandas** y expresiones regulares (Regex) para la limpieza final, la información auditada se vuelca automáticamente en bases de datos locales (archivos Excel estructurados), identificando automáticamente si un activo es de nueva inserción, una actualización histórica o un registro duplicado.

---

## Impacto y Resultados

| Métrica | Proceso Tradicional | Con Iceberg Law |
| :--- | :--- | :--- |
| **Tiempo de Procesamiento** | Horas por expediente | **< 3 segundos por documento** |
| **Validación de Activos** | Confianza ciega en la escritura | **Auditoría cruzada en tiempo real (Catastro)** |
| **Formato de Datos** | PDFs estáticos y papel | **Bases de datos relacionales y JSON dinámicos** |

## Stack Tecnológico
* **Backend & Data Engineering:** Python 3.10+, Pandas, Regex.
* **IA & NLP:** Gemini 3 Flash Preview (OpenRouter API), Prompt Engineering estricto.
* **Visión Artificial:** PyMuPDF (fitz), pdfplumber.
* **Web Scraping:** Requests, BeautifulSoup 4.

---
*Aviso de Privacidad: El código fuente es privado por ser propiedad intelectual de Iceberg Datum.*
