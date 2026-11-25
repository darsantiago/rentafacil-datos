# RentaFácil CO — datos públicos

## Alcance

- Leer `README.md` y `datos.json`. Este repo contiene parámetros públicos de Colombia: UVT, salario mínimo, tarifa de personas jurídicas y vencimientos. Nunca incorporar datos de contribuyentes.
- Preservar el esquema y la confirmación de la app antes de aplicar cambios descargados. No convertir la descarga en aplicación automática.

## Protocolo de actualización

- Priorizar DIAN y decretos en Función Pública/Secretaría del Senado. Actualícese, Gerencie o consultorcontable.com son respaldo, no sustituyen la fuente primaria exigida.
- Marcar `verificado: true` solo con dos fuentes independientes y al menos una oficial/primaria. Sin ese respaldo, mantener `false` y explicar en `nota` o `fuente` qué falta.
- Cruzar vencimientos con días hábiles colombianos, festivos y Ley Emiliani; no inferirlos solo por continuidad con el año anterior.
- Nunca borrar años anteriores. Agregar años o corregir valores y registrar la causa de cada corrección en el commit.
- No tratar ejemplos del README como datos vigentes. Consultar y fechar las fuentes para cada actualización.

## Validación antes de publicar

- JSON válido y `esquema: 1`.
- UVT entre 20.000 y 500.000; fechas `AAAA-MM-DD`.
- Rangos de personas naturales 1–100 y dígitos 0–9.
- `params[].year` es el año de vigencia de la UVT; las claves de `calendarios` son años gravables y sus vencimientos caen en el año siguiente.
- En `pn`, los dos últimos dígitos del NIT determinan el rango; `00` equivale a 100.

## Trabajo y cierre

- Rama `main`; preservar cambios ajenos. Validar localmente y seleccionar solo archivos del trabajo al preparar el commit; sin GitHub Actions.
- El mensaje explica qué cambió y con qué fuentes; si queda algo sin verificar, empieza por `[POR CONFIRMAR]`. Incluir también `[skip ci]`.
- Nunca copiar/subir `.env`, keystores, `key.properties`, llaves SSH, contraseñas o tokens a Git o servicios externos.
- Una revisión documental no actualiza parámetros, no acredita verificación tributaria ni cambia la tarea programada. Informar exactamente qué se comprobó y qué sigue pendiente.
