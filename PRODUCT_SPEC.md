# IMA English Lab — Especificación funcional del producto

**Versión:** 2.0 · **Estado:** Especificación inicial del MVP  
**Decisiones aprobadas:** cobertura A1–C2; público general; progresión hasta C2; doble ruta de certificación.

## 1. Visión del producto

IMA English Lab es una plataforma de aprendizaje de inglés que diagnostica el dominio del estudiante, construye una ruta personalizada, enseña y practica las competencias lingüísticas, mide el progreso y prepara para evaluaciones de certificación.

La plataforma utilizará el **Marco Común Europeo de Referencia para las Lenguas (MCER/CEFR)** como marco de referencia. La alineación con el MCER no implica aval, acreditación ni certificación por parte del Consejo de Europa.

## 2. Públicos y niveles

- Público general: adolescentes y adultos en el lanzamiento inicial. Si se admiten menores, se activarán controles de edad, consentimiento y privacidad apropiados antes de recopilar datos o voz.
- Cobertura curricular objetivo: A1, A2, B1, B2, C1 y C2.
- La aplicación no asignará un nivel por autodeclaración solamente: realizará diagnóstico y mostrará evidencia por habilidad.
- El MVP podrá iniciar con una muestra representativa y arquitectura extensible; no se afirmará que los seis niveles tienen cobertura exhaustiva hasta que el contenido y las evaluaciones de cada nivel estén completos y validados.

## 3. Recorrido principal del estudiante

1. Bienvenida, idioma de interfaz, edad/rango cuando corresponda, objetivos, contexto de uso y consentimiento.
2. Diagnóstico inicial adaptativo.
3. Perfil de resultados por competencia y nivel global estimado.
4. Plan de estudio personalizado con objetivos, unidades y actividades.
5. Lecciones guiadas con explicación, ejemplos, práctica y retroalimentación.
6. Repaso espaciado y evaluación continua.
7. Simulacros y preparación para exámenes externos.
8. Evaluación final IMA, si cumple los requisitos.
9. Emisión del certificado IMA propio, cuando el sistema de evaluación esté validado y se cumplan las reglas de aprobación.
10. Orientación para inscribirse a una certificación internacional con un proveedor autorizado.

## 4. Diagnóstico integral

### Competencias obligatorias
- Listening: comprensión auditiva.
- Reading: comprensión lectora.
- Spoken interaction: interacción oral.
- Spoken production: producción oral.
- Writing: producción escrita.
- Grammar and vocabulary: recursos lingüísticos.
- Pronunciation: inteligibilidad y control fonológico, evaluados como parte de la producción oral.

### Diseño de evaluación
- Prueba de entrada adaptativa para estimar rango de nivel.
- Tareas específicas por habilidad; no inferir speaking ni writing a partir de preguntas de opción múltiple.
- Speaking: respuestas grabadas y tareas de interacción. La evaluación automatizada será orientativa hasta validar rúbricas y desempeño del evaluador.
- Writing: tareas con rúbricas explícitas de cumplimiento, organización, cohesión, amplitud y control lingüístico.
- Listening y reading: tareas graduadas con dificultad y tipos de texto adecuados.
- Resultados: nivel estimado por habilidad, fortalezas, brechas, confianza de la estimación y recomendación de siguiente paso.
- Si no hay muestra suficiente de una habilidad, mostrar “pendiente de evaluar”, nunca inventar una puntuación.

### Integridad y validez
El diagnóstico inicial es de ubicación y no equivale a una certificación. Las puntuaciones deberán pilotearse y analizarse antes de presentarse como medición fiable del nivel MCER.

## 5. Motor pedagógico

Cada nivel se estructura en:
- Descriptores de competencia y objetivos observables.
- Módulos, unidades y lecciones.
- Contenido de entrada, práctica controlada, práctica libre y comprobación.
- Tareas comunicativas y situaciones de la vida real.
- Repaso espaciado de vocabulario y errores.
- Evaluaciones de unidad y puntos de control.
- Recomendaciones de refuerzo basadas en evidencias del estudiante.

Cada lección incluye: objetivo, tiempo estimado, explicación breve, ejemplos, ejercicios, tarea de producción, retroalimentación y criterio de dominio.

La ruta es por dominio demostrado, no por calendario rígido. Se puede sugerir una duración, pero no declarar progreso por tiempo transcurrido.

## 6. Tutor inteligente

- Conversación escrita en primera etapa.
- Tutor de voz en etapa posterior, con consentimiento explícito para grabar/procesar audio.
- Corrección que distingue error, explicación, alternativa natural y oportunidad de volver a intentarlo.
- Adaptación al nivel y objetivos del estudiante.
- No presentar la puntuación generada por IA como calificación oficial sin revisión y validación.

## 7. Evaluación y certificación

### Certificado propio IMA English Lab
Será una credencial privada emitida por IMA English Lab, no una certificación oficial del MCER, del Consejo de Europa ni de Cambridge.

Antes de emitir certificados de nivel se requiere:
- Tabla de especificaciones y blueprint del examen.
- Rúbricas por habilidad y descriptores de desempeño.
- Banco de tareas revisado y control de exposición de reactivos.
- Pilotaje, análisis de dificultad, consistencia, sesgo y concordancia entre evaluadores.
- Umbrales de aprobación documentados y proceso de apelación.
- Verificación de identidad y condiciones de aplicación proporcionales al uso declarado.
- Folio único, registro auditable, QR y página de verificación con datos mínimos.
- Política de corrección, revocación y conservación de registros.

Mientras no se cumplan esos requisitos, el documento será un **reporte de aprendizaje y desempeño**, no un certificado de nivel acreditado.

### Certificación internacional
- IMA podrá ofrecer preparación, diagnóstico de preparación y simulacros.
- La inscripción, administración y emisión de resultados oficiales corresponden al organismo examinador o centro autorizado.
- No afirmar alianza, autorización o reconocimiento sin contrato o autorización verificable.
- Investigar requisitos y condiciones vigentes de Cambridge English, IELTS, TOEFL y otras opciones antes de ofrecer rutas concretas.

## 8. MVP funcional — alcance de la primera entrega

### Incluido en la primera versión funcional
1. Experiencia de bienvenida y perfil básico.
2. Diagnóstico inicial demostrativo con Listening, Reading, Grammar/Vocabulary y tareas de Speaking/Writing guiadas.
3. Resultado por habilidad, con etiqueta “estimación inicial”.
4. Ruta de aprendizaje A1–C2 con unidades modelo y desbloqueo por dominio.
5. Lecciones interactivas de muestra con ejercicios autocorregibles.
6. Vocabulario con palabra, definición en inglés, ejemplo y significado en español.
7. Seguimiento de avance y repaso.
8. Panel de progreso y exportación de datos.
9. Información clara sobre certificación IMA frente a certificación internacional.

### No se prometerá en el MVP
- Certificación oficial internacional emitida por IMA.
- Nivel MCER certificado sin validación psicométrica y supervisión adecuadas.
- Evaluación automática de pronunciación o speaking de alta consecuencia sin validación.
- Sincronización multi-dispositivo, cuentas y pagos hasta implementar backend seguro.
- Cobertura exhaustiva de todos los objetivos A1–C2 antes de producir y revisar el contenido correspondiente.

## 9. Arquitectura técnica objetivo

- **Aplicación:** interfaz web progresiva responsive, empaquetable para Android cuando esté lista.
- **Cliente:** módulos de diagnóstico, aprendizaje, práctica, progreso y credenciales.
- **Backend:** autenticación, perfiles, catálogo curricular, intentos, resultados y progreso.
- **Base de datos:** usuarios, consentimiento, habilidades, objetivos MCER, lecciones, reactivos, intentos, rúbricas y certificados.
- **Motor de evaluación:** reglas deterministas para reactivos objetivos; rúbricas y revisión humana/validada para producción oral y escrita.
- **Servicios IA:** tutor y retroalimentación con límites, trazabilidad y controles de privacidad.
- **Multimedia:** audio de listening y grabaciones con consentimiento, retención limitada y controles de eliminación.
- **Certificados:** registro verificable y endpoint público con divulgación mínima de datos.
- **Administración:** gestión de contenidos, revisión de tareas, calidad y soporte.
- **Seguridad:** minimización de datos, cifrado en tránsito y reposo, control de acceso, copias de seguridad y políticas de retención.

La PWA actual y GitHub Pages son prototipo de interfaz estática; no son por sí solos backend, autenticación ni infraestructura de certificación.

## 10. Criterios de aceptación del MVP

- El estudiante entiende qué hará, por qué y cuánto tiempo tomará cada actividad.
- Puede completar diagnóstico de muestra y ver resultados por habilidad sin que se inventen resultados ausentes.
- Puede iniciar una ruta y completar una lección con explicación, ejercicios y retroalimentación.
- El avance persiste al cerrar y reabrir la aplicación.
- El estudiante puede exportar sus datos.
- El vocabulario separa palabra, definición en inglés, ejemplo y significado en español.
- Se distingue claramente reporte diagnóstico, certificado IMA propio y examen internacional oficial.
- La interfaz es usable en móvil y escritorio, accesible por teclado y con etiquetas comprensibles.

## 11. Fases de construcción

1. **Fase 0 — Especificación:** validar este documento y criterios.
2. **Fase 1 — Fundaciones UX:** navegación por estudiante, onboarding, perfil y mapa MCER.
3. **Fase 2 — Diagnóstico:** evaluación inicial por habilidades y reporte.
4. **Fase 3 — Motor de aprendizaje:** unidades, lecciones, ejercicios y vocabulario.
5. **Fase 4 — Progreso adaptativo:** repaso, dominio y recomendaciones.
6. **Fase 5 — Evaluación/certificación:** blueprint, rúbricas, pilotaje y registro verificable.
7. **Fase 6 — Backend y Android:** cuentas, sincronización, privacidad, pruebas y publicación.
8. **Fase 7 — Preparación internacional:** simulacros y acuerdos/centros autorizados cuando proceda.

## 12. Principios de producto

- Claridad antes que gamificación.
- Evidencia de aprendizaje antes que puntos.
- Comunicación real antes que memorización aislada.
- Accesibilidad e inclusión.
- Privacidad por diseño, especialmente para menores y datos de voz.
- Transparencia sobre qué mide la plataforma y qué credencial puede emitir.
