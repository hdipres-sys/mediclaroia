# MediClaro AI: Traductor y Simplificador de Documentos Médicos
Building AI course project

## Summary
Una aplicación impulsada por IA que permite a los pacientes fotografiar sus recetas, informes o análisis clínicos para traducir la jerga médica a lenguaje cotidiano, explicar valores fuera de rango y generar preguntas clave para su próxima consulta médica.

## Background
Recibir resultados de laboratorio, informes de diagnóstico o recetas suele generar incertidumbre y ansiedad en los pacientes. La barrera del lenguaje médico técnico provoca problemas frecuentes en el sistema de salud:

* **Falta de comprensión:** Los pacientes no entienden qué significan términos complejos o siglas en sus análisis de sangre.
* **Errores en la medicación:** Las instrucciones poco claras o la caligrafía médica difícil de leer aumentan el riesgo de tomar dosis incorrectas.
* **Consultas poco aprovechadas:** Al no comprender su estado previo, los pacientes olvidan hacer preguntas relevantes cuando finalmente ven al especialista.

**Motivación personal:** Empoderar a las personas con información clara sobre su propia salud fomenta la adherencia a los tratamientos, reduce el estrés innecesario y mejora la comunicación entre médico y paciente.

## How is it used?
La solución está diseñada como una aplicación móvil o web progresiva muy intuitiva, pensada para ser utilizada en casa justo después de recibir un estudio clínico o salir de una consulta:

1. **Captura:** El usuario toma una fotografía o sube un PDF de su receta médica o resultado de laboratorio.
2. **Procesamiento y traducción:** El sistema extrae el texto y devuelve un desglose visual limpio:
   * Traducción de términos técnicos a español sencillo.
   * Semáforo explicativo de los valores de laboratorio que están fuera del rango de referencia.
   * Resumen claro de horarios y dosis si se trata de una receta.
3. **Preparación para la cita:** La app genera una lista personalizada de 3 a 5 preguntas sugeridas para que el paciente se las haga a su doctor en la próxima visita.

*Nota de accesibilidad:* La interfaz contempla tamaños de letra grandes, lectura en voz alta (Text-to-Speech) para adultos mayores y soporte multilingüe.

## Data sources and AI methods
El funcionamiento de la plataforma combina visión por computadora y procesamiento de lenguaje natural apoyado en fuentes clínicas confiables:

| Técnica / Recurso | Función en el proyecto |
| :--- | :--- |
| **OCR (Reconocimiento Óptico de Caracteres)** | Extracción de texto impreso y manuscrito a partir de fotografías de documentos médicos (ej. Tesseract OCR o modelos de visión multimodal). |
| **NLP y Modelos de Lenguaje (LLMs)** | Detección de entidades médicas (NER) y simplificación semántica adaptada al nivel de lectura del paciente. |
| **MedlinePlus & Glosarios Públicos** | Bases de conocimiento médico abierto (como [MedlinePlus](https://medlineplus.gov/) de la NLM y LOINC) utilizadas mediante RAG (Generación Aumentada por Recuperación) para garantizar definiciones precisas y reducir alucinaciones. |

## Challenges
Al tratarse de una herramienta vinculada a la salud, existen limitaciones críticas y aspectos éticos que deben gestionarse con rigor:

* **No sustituye el criterio médico:** La aplicación es estrictamente educativa e informativa; nunca debe emitir diagnósticos ni recomendar cambios en los tratamientos.
* **Privacidad y protección de datos:** Los documentos médicos contienen información altamente sensible. Es indispensable anonimizar los datos personales antes de procesarlos y cumplir con normativas de privacidad (como HIPAA o GDPR).
* **Calidad de las imágenes y caligrafía:** Fotos borrosas, mala iluminación o recetas escritas a mano de forma ilegible pueden inducir errores en la fase de OCR.
* **Sesgos y alucinaciones:** Los modelos de lenguaje deben estar estrictamente acotados a fuentes médicas verificadas para evitar interpretaciones alarmistas o incorrectas.

## What next?
Para escalar este concepto hacia un producto funcional en el mundo real, los siguientes pasos incluirían:

* **Prototipo inicial (MVP):** Desarrollar una interfaz web sencilla conectando un motor OCR con una API de lenguaje conectada a la base de datos de MedlinePlus.
* **Validación clínica:** Colaborar con médicos y farmacéuticos para auditar la precisión y el tono empático de las explicaciones generadas.
* **Nuevas funcionalidades:** Integrar recordatorios inteligentes para la toma de medicamentos, historial evolutivo de análisis de sangre (gráficas de progreso) y alertas de posibles interacciones farmacológicas.

## Acknowledgments
* Proyecto desarrollado como trabajo final para el curso [Building AI](https://buildingai.elementsofai.com/) creado por Reaktor y la Universidad de Helsinki.
* Inspirado en los recursos abiertos de educación para pacientes de [MedlinePlus (National Library of Medicine)](https://medlineplus.gov/).
