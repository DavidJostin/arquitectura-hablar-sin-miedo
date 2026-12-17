# Habla sin miedo 🎤

Aplicación web que ayuda a estudiantes a practicar exposiciones: analiza su expresión
corporal, su voz y la coherencia de su discurso frente a un documento base, y devuelve
retroalimentación práctica.

## Problema
Muchas personas sienten nervios al hablar en público y no saben qué corregir: se quedan
quietas, hablan con tono monótono o se salen del tema. Sin retroalimentación objetiva es
difícil mejorar.

## Solución
El estudiante sube el documento base de su exposición, graba su video y audio, y recibe un
reporte con métricas claras, recomendaciones y preguntas de práctica.

## Funciones del MVP
1. **Documento base:** subir un PDF/TXT/DOCX con el tema de la exposición.
2. **Grabación y expresión corporal:** grabar video y audio, detectar al expositor con un
   modelo ligero (YOLO) y calificar el movimiento y la postura.
3. **Coherencia y preguntas:** transcribir el audio, compararlo con el documento y generar
   preguntas de examen.
4. **Audio corregido:** guion con recomendaciones de oratoria y audio con la voz del usuario.
5. **Modo Profesor:** responder las preguntas generadas y recibir feedback.

## Arquitectura y ramas
Vamos a construir y comparar tres arquitecturas (monolito, monolito modular y
microservicios), cada una en su rama `arch/*`, sin afectar `main`.
Ver [docs/arquitectura](docs/arquitectura/README.md) y el
[modelo de ramas](docs/arquitectura/modelo-de-ramas.md).

## Estructura del repositorio
```
docs/            Documentación (arquitectura, diagramas, investigación, presentación)
frontend/        Aplicación web
backend/         Servidor (el código vive en las ramas arch/*)
.github/         Plantillas de PR e issues
```

## Equipo
| Nombre | Rol |
|--------|-----|
| _Por llenar_ | Frontend / UI |
| _Por llenar_ | Backend e integración de IA |
| _Por llenar_ | Visión artificial (YOLO) |
| _Por llenar_ | Audio, QA y documentación |

## Tecnologías previstas
Python (FastAPI) en el backend, React + Vite en el frontend, YOLO para visión, Whisper
para transcripción, un LLM y una API de voz en la nube. _Sujeto a cambios._

## Configuración local
1. Copia `.env.example` a `.env` y completa tus claves (nunca las subas al repositorio).
2. Instalación del backend y del frontend: _pendiente, se documenta en cada rama._

## Entrega
Exposición el 15 de enero de 2027. Entregables: documentación, repositorio con README
completo y presentación final.

---
Reglas de trabajo: ver [CONTRIBUTING.md](CONTRIBUTING.md).
