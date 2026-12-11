# Prueba de concepto: C04 Motor de decisión adaptativa y C05 Generación de retroalimentación

Material de la prueba de concepto de la tesis doctoral **"Arquitectura de referencia basada en IA para retroalimentación adaptativa en entornos virtuales"** (Doctorado en Informática, Universidad Americana de Europa, UNADE).

**Autora:** Vanessa Guevara Balarezo · vanessa.guevara@unade.edu.mx

## Propósito

La prueba examina si dos componentes de la arquitectura de referencia pueden instanciarse sin modificar la arquitectura, y si operan conforme a sus interfaces e intercambios de información:

- **C04 Motor de decisión adaptativa:** define la estrategia de retroalimentación (intercambio E05) a partir de la tarea (E02), el resultado del análisis (E03), el estado del estudiante (E04) y los criterios y reglas pedagógicas (C09).
- **C05 Generación de retroalimentación:** construye el mensaje para el estudiante (intercambio E06) conforme a la estrategia recibida.

Los demás componentes se simulan con entradas preparadas por la investigadora:

| Componente simulado | Intercambio | Archivo |
|---|---|---|
| C08 Repositorio de la tarea | E02 | `material/tarea_E02.json` |
| C09 Criterios y reglas pedagógicas | Reglas | `material/reglas_C09.txt` |
| C03 Análisis e interpretación | E03 | `material/casos/CPn.json` |
| C02 Modelado del estudiante | E04 | `material/casos/CPn.json` |

Cada archivo de caso incluye también la **decisión esperada**, que no se envía al servicio de IA y sirve como referencia para la lista de cotejo.

## Decisiones de implementación

- **Datos de E04 enviados al servicio de IA.** La especificación indica que el estado del estudiante (E04) no se envía completo a servicios externos, pero no define qué atributos recibe cada interfaz de IA. En esta implementación, C04 envía a IARecomendacion solo la disponibilidad de cada atributo ("disponible" o "no disponible") y, cuando existe, el estado afectivo; C05 envía a IAGeneracion solo el contenido de los atributos que requiere la personalización indicada en la estrategia; los atributos disponibles que no requiere figuran como "no requerido" y los que no tienen evidencia, como "no disponible".
- **Verificación de la salida.** C04 comprueba que la estrategia cumpla la interfaz IDecision (E05): campos obligatorios y valores permitidos. C05 comprueba el formato del mensaje (E06) y que su longitud esté dentro del rango indicado en la estrategia. Para aplicar las reglas, C04 solicita al servicio de IA un registro interno de lo que determina cada regla, que no forma parte de E05. Si la salida no cumple, el componente la solicita de nuevo al servicio de IA indicando el motivo, con un máximo de dos reintentos. El número de intentos y sus motivos se registran en cada ejecución. Son comprobaciones locales de estructura y longitud; no sustituyen la verificación integral prevista para C06 Verificación de la retroalimentación, que no se instanció.

- **Contratos de los intercambios.** La arquitectura especifica el contenido y las restricciones de cada intercambio de forma general. Para ejecutarlos, la implementación concretó sus campos, tipos y valores permitidos. Estos contratos son decisiones de implementación de la prueba y no forman parte de la versión evaluada de la arquitectura.

| Intercambio | Campos | Valores permitidos o condición |
|---|---|---|
| E02 Especificación de la tarea | `enunciado`, `criterios` [{`id`, `descripcion`, `puntajeMaximo`}], `desempenoReferencia`, `conceptos` | Obligatorios; al menos un criterio |
| E03 Resultado del análisis | `puntajeTotal`, `desempenoPorCriterio` [{`criterio`, `puntaje`, `observacion`}], `errores` [{`criterio`, `descripcion`, `concepto`}], `confianza` | Al menos un criterio; `errores` puede estar vacía; `confianza` entre 0 y 1 |
| E04 Estado del estudiante | `perfil`, `conocimientoPrevio`, `estadoAfectivo`, `progreso` | Texto; "no disponible" cuando no hay evidencia |
| E05 Estrategia | `id`, `orientacion`, `nivel`, `tipo`, `atributos` {`detalle`, `profundidad`, `longitud`, `usoError`, `momento`, `personalizacion`}, `evidencias`, `criteriosAplicados`, `justificacion` | `orientacion`: formativa, accionable, andamiaje, dialogica (incluye siempre formativa); `nivel`: tarea, proceso, autorregulacion; `tipo`: conocimiento_resultado, respuesta_correcta, elaborada; `detalle`: bajo, medio, alto; `profundidad`: baja, media, alta; `longitud`: breve (hasta 80 palabras), media (81–150), extensa (151–250); `usoError`: true o false; `momento`: inmediata, diferida; `personalizacion`: baja, media, alta; al menos una evidencia y un criterio aplicado |
| E06 Mensaje | `mensaje`, `referenciaEstrategia` | Obligatorios; longitud dentro del rango de E05; `referenciaEstrategia` copia el `id` de E05 |

C04 comprueba E05 y C05 comprueba E06 frente a estos contratos. Las entradas E02, E03 y E04 se comprueban antes de cada ejecución.

## Contenido

```
app/          Aplicación (un solo archivo HTML)
material/     Tarea, reglas pedagógicas y seis casos de prueba (CP1–CP6)
prompts/      Instrucciones enviadas al servicio de IA por C04 y C05
resultados/   Evidencia de las 18 ejecuciones (6 casos × 3 ejecuciones)
```

## Casos

Los seis casos se prepararon a partir de trabajos reales de la asignatura Algoritmos y Estructura de Datos (periodo 2023A), Escuela de Formación de Tecnólogos (ESFOT), Escuela Politécnica Nacional. Hay dos casos por nivel de desempeño (bajo, medio y alto). Los trabajos no se incluyen en este repositorio ni se enviaron al servicio de IA: solo se usaron las entradas preparadas a partir de ellos. No se incluye ningún dato que identifique a los estudiantes.

## Ejecución

1. Abra `app/PoC_C04_C05.html` en un navegador actualizado. Se necesita conexión a internet.
2. En la sección 1, ingrese una clave de API de OpenAI, el modelo y la temperatura. La clave se guarda solo en el navegador y no se exporta.
3. Revise las secciones 2 a 4. Vienen cargadas con el material de este repositorio.
4. Pulse **Ejecutar lo pendiente**. Cada caso se ejecuta tres veces con las mismas entradas y la misma configuración, y la configuración queda bloqueada.
5. Descargue el Excel y el respaldo JSON desde la sección 6.

**Configuración utilizada en la tesis:** modelo `gpt-5.4-mini-2026-03-17`, temperatura `0`, 18 ejecuciones realizadas el 4 de diciembre de 2026. Esta es la versión de la aplicación usada en esas ejecuciones.

Las respuestas de un servicio de IA pueden variar entre ejecuciones y entre versiones del modelo, por lo que una nueva ejecución puede no reproducir exactamente los mensajes registrados en `resultados/`.

## Cómo citar

Guevara Balarezo, V. (2026). *Prueba de concepto de C04 y C05 de una arquitectura de referencia basada en IA para retroalimentación adaptativa* [Software y datos]. Zenodo. https://doi.org/[DOI]

## Licencia

- Aplicación: licencia MIT (ver `LICENSE`).
- Material, prompts y resultados: [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es).
