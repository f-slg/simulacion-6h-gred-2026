# Prompts de IA para el ejercicio

Funcionan en Claude, ChatGPT o Gemini. Use la IA para **diseñar** y **simular**, nunca para procesar datos reales de pacientes en una cuenta pública. Revise siempre lo que genera.

## Crear un formulario (XLSForm)

```
Actúa como experto en XLSForm para KoboToolbox. Crea un formulario de evaluación inicial para un hospital en las primeras 6 horas de una emergencia. Incluye: establecimiento, evento, nivel de alerta, víctimas por triage (rojo, amarillo, verde, negro), estado de la estructura, servicios críticos operativos, energía, agua y oxígeno con horas de autonomía, necesidades prioritarias, GPS y foto. Usa las hojas survey, choices y settings, nombres de variables sin tildes, números no negativos y una variable calculada de semáforo. Entrégalo en tablas listas para copiar en Excel.
```

## Crear la votación del público

```
Actúa como experto en XLSForm para KoboToolbox. Crea una encuesta anónima de un minuto para el auditorio de un congreso de gestión de riesgos. La primera pregunta es el momento (1 a 4) y cada momento abre su grupo: perfil y experiencia; quién asume el mando; uso de IA; dos preguntas de evaluación y utilidad de 1 a 5. Opciones con letras A a D, un grupo por pantalla. Entrégalo en las hojas survey, choices y settings.
```

## Censo rápido de albergue (demo)

```
Actúa como experto en XLSForm para KoboToolbox. Crea un formulario de censo rápido de albergue tras una emergencia: nombre del albergue, GPS, número de personas por grupo de edad, embarazadas, personas con discapacidad, enfermedades crónicas sin medicación, síntomas (fiebre, diarrea, tos), disponibilidad de agua segura y baños. Nombres de variables sin tildes y números no negativos. Entrégalo en las hojas survey, choices y settings.
```

## Inject adaptativo

```
Eres el facilitador de un ejercicio de simulación en mesa para un hospital en Ecuador. Escenario: [evento]. Hora simulada: [H+2:30]. La mesa reportó lo siguiente: [pegar el reporte del bloque anterior]. Genera UN inject realista, de máximo 2 frases, que ponga a prueba la continuidad operativa aprovechando una debilidad de su reporte. No inventes víctimas mortales adicionales. Es un ejercicio ficticio.
```

## Rumor en redes (ejercicio de verificación)

```
Para un ejercicio de capacitación en comunicación de crisis, redacta una publicación de redes sociales FICTICIA y claramente exagerada, de máximo 280 caracteres, sobre [evento] en [establecimiento ficticio], con una cifra falsa y un tono alarmista. Al final escribe entre corchetes [EJERCICIO – CONTENIDO FICTICIO].
```

## Periodista

```
Actúa como periodista de un noticiero de televisión en Quito que cubre [evento] en [establecimiento ficticio]. Tienes esta información pública: [datos que la mesa hizo públicos]. Formula 3 preguntas breves e incómodas al vocero del hospital, incluida una sobre una cifra no confirmada y otra sobre la identidad de un paciente. Es un ejercicio de capacitación con datos ficticios.
```

## Analizar los reportes de las mesas

```
Te adjunto el archivo exportado de KoboToolbox con los reportes de 5 mesas de una simulación (datos ficticios). 1) Haz una tabla por mesa con víctimas por triage, horas de autonomía de energía, agua y oxígeno, y semáforo. 2) Señala datos faltantes o incoherentes. 3) Redacta el SitRep #1 consolidado en 150 palabras, solo con cifras del archivo. No inventes datos; si algo falta, escribe «sin dato».
```

## Resumir respuestas abiertas

```
Agrupa estas respuestas de asistentes a un congreso de gestión de riesgos en 4 o 5 temas. Para cada tema da el número de respuestas y una cita textual representativa. No agregues temas que no estén en las respuestas.
```

## Teleinterconsulta en desastre (caso ficticio)

```
Eres apoyo de teleinterconsulta en la respuesta a un sismo. Con este caso anonimizado: 1) ordénalo en formato SBAR; 2) lista los datos que faltan para decidir; 3) señala signos de alarma y riesgos inmediatos; 4) propone un borrador de referencia con los campos del formulario MSP 053. No des un diagnóstico definitivo: la conducta la decide el especialista.

Caso: mujer de 28 años, miembro inferior derecho atrapado 4 horas bajo escombros, rescatada a las 18:40. Dolor intenso, orina oscura. Recibió 1 L de suero en escena. FC 118, PA 100/60. Hospital periférico sin laboratorio completo; traslado posible en 3 horas.
```

Lo esperado: posible síndrome de aplastamiento, riesgo de hiperpotasemia, arritmia y lesión renal aguda; pedir potasio, ECG, diuresis y CK si existe.
