# Despliéguelo en su establecimiento en 10 minutos

## 1. Publicar el formulario (5 min)

1. Entre a **kf.kobotoolbox.org** con una cuenta gratuita.
2. **NUEVO → Cargar un XLSForm** → elija el archivo → nombre del proyecto → **Crear proyecto**.
3. **DESPLEGAR**.
4. **CONFIGURACIÓN → Compartir** → active *Permitir envíos sin usuario ni contraseña*.
5. **FORMULARIO → Recolectar datos** → elija **En línea – Varios envíos** (no «Solo una vez»: bloquearía las respuestas siguientes) → **COPIAR**.
6. Convierta el enlace en QR (en Chrome: menú Compartir → *Crear código QR*).

## 2. Probar (3 min)

1. Escanee el QR desde dos celulares de marcas distintas, con datos móviles.
2. Envíe una respuesta y revise **DATOS → Tabla** e **Informes**.
3. Proyecte el QR y pruebe leerlo desde la última fila de la sala.
4. Borre las respuestas de prueba.

## 3. Ver resultados en vivo (2 min)

- **DATOS → Informes:** un gráfico por pregunta. Pulse F5 para actualizar.
- **DATOS → Tabla:** respuestas escritas y filtros.
- **DATOS → Mapa:** si registró ubicación.

## 4. Crear su propio formulario con IA

Use el prompt de [`prompts.md`](prompts.md) («Crear un formulario»), copie las tres tablas en un Excel con hojas `survey`, `choices` y `settings` y súbalo a Kobo. **Revise cada pregunta antes de publicar.**

## Si algo falla

| Problema | Solución |
|---|---|
| La cámara no lee el QR | Google Lens o escribir el enlace corto |
| El wifi se satura | Datos móviles |
| No hay señal | El formulario guarda y envía después |
| Un participante cerró la pestaña | Volver a escanear: es el mismo formulario |
