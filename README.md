# Simulación en mesa: las primeras seis horas

**Kit abierto para ensayar la respuesta hospitalaria ante emergencias y desastres, con reporte digital por QR e inteligencia artificial, sin programar.**

Presentado en el *II Congreso en Gestión de Riesgos en Emergencias y Desastres* del IESS (Quito, 27 de noviembre de 2026) por **Mgs. Ronald Fabricio Salas Guerrero**, Ministerio de Salud Pública del Ecuador.

> Todos los establecimientos, escenarios y datos de este repositorio son **ficticios** y se usan solo con fines de capacitación.

## Qué es

Un ejercicio de simulación en mesa (*tabletop*) de 120 minutos, en dos partes separadas por un refrigerio. Cada mesa dirige un hospital ficticio durante las primeras seis horas de un evento distinto (sismo, ceniza volcánica, aluvión, incendio, apagón con ciberataque), comprimidas en cuatro bloques:

| Bloque | Horas | Producto |
|---|---|---|
| 1 · Evaluar y activar | H0–H1 | Plan activado, comandante designado y hora registrada |
| 2 · Identificar afectaciones | H1–H2 | Evaluación de daños y necesidades con cifras |
| 3 · Sostener la operación | H2–H4 | Prioridades, horas de autonomía y solicitud de apoyo concreta |
| 4 · Comunicar y reportar | H4–H6 | Vocero único, mensaje público y SitRep #1 |

Cada bloque abre con un *inject* y se cierra con un reporte en KoboToolbox desde el celular. El auditorio, además, vota en vivo con un segundo formulario («Pulso del auditorio»).

## Contenido

| Carpeta | Archivo | Para qué |
|---|---|---|
| `formularios/` | `formulario_kobo_reporte_6h.xlsx` | XLSForm del reporte de cada mesa. Incluye los escenarios, los roles y la guía de SitRep, y calcula un semáforo por bloque. |
| `formularios/` | `formulario_kobo_pulso_auditorio.xlsx` | XLSForm de votación del público en 5 momentos (prueba, inicio, quiz, IA, cierre). |
| `datos/` | `datos_demo_reporte_6h.csv` | 20 reportes ficticios para preparar el tablero o hacer la demo sin conexión. |
| `guias/` | `guion_facilitador.md` / `.pdf` | Guion completo: cronograma, escenarios, injects, debriefing, prompts y guía técnica. |
| `guias/` | `prompts.md` | Los prompts de IA para crear formularios, generar injects y rumores, analizar reportes y apoyar la teleinterconsulta. |
| `guias/` | `desplegar_en_10_minutos.md` | Paso a paso para montarlo en su establecimiento. |
| `presentacion/` | `Simulacion_6h_presentacion.pdf` / `.html` | Diapositivas. El HTML funciona sin internet (F: pantalla completa, N: notas). |
| `resultados/` | | Resultados agregados del taller (se publicarán después del evento). |

## Despliéguelo en 10 minutos

1. Cree una cuenta gratuita en [KoboToolbox](https://www.kobotoolbox.org/).
2. **Nuevo → Cargar un XLSForm** → elija un archivo de `formularios/` → **Desplegar**.
3. **Configuración → Compartir** → permita envíos sin usuario ni contraseña.
4. **Formulario → Recolectar datos → En línea · varios envíos** → copie el enlace y conviértalo en QR.
5. Vea los resultados en **Datos → Informes**.

Detalle completo en [`guias/desplegar_en_10_minutos.md`](guias/desplegar_en_10_minutos.md).

## Usar la IA con responsabilidad

1. Ningún nombre, cédula ni foto identificable en una IA pública.
2. La IA sugiere; el equipo decide y firma.
3. Pídale que no invente datos y verifique cada cifra.
4. Registre en la historia clínica lo que decidió una persona.
5. Ensaye antes: en el desastre no se aprende una herramienta nueva.

Para usar IA con datos reales de pacientes se requiere un acuerdo institucional que cumpla la Ley Orgánica de Protección de Datos Personales del Ecuador.

## Licencia y cita

Contenido bajo [CC BY-NC-SA 4.0](LICENSE-CONTENIDO.md): puede usarlo y adaptarlo en su establecimiento citando la fuente, sin fines comerciales y compartiendo las adaptaciones con la misma licencia. Metadatos de cita en [`CITATION.cff`](CITATION.cff).

Contacto: [LinkedIn](https://www.linkedin.com/in/fslg/).
