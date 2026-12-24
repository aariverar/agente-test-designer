---
name: traceability-matrix
description: Construye la trazabilidad requerimiento → escenario → caso con su cobertura y observaciones, y marca lo que no quedó cubierto. Úsala al llenar las tablas internas escenarios y trazabilidad.
version: 1.0.0
---
# Matriz de trazabilidad

La trazabilidad demuestra que nada quedó sin cubrir y permite al equipo de revisión comprobarlo.

## Qué registrar
- **Requerimiento:** su identificador exacto (el de la entrega de QA Analyst o del documento).
- **Escenarios:** los escenarios que lo cubren (identificador y nombre corto).
- **Casos:** los identificadores de los casos generados para él.
- **Cobertura:** completa, parcial o sin cobertura.
- **Observaciones:** por qué es parcial o no hay cobertura (falta resultado esperado, dato no definido, riesgo alto con poca evidencia).

## Reglas
1. Cada requerimiento recibido aparece en la trazabilidad, también los que no pudiste cubrir.
2. Usa identificadores exactos: el sistema comprueba la cobertura buscándolos en los casos y en esta tabla.
3. «Sin cobertura» con una razón es preferible a inventar casos sin evidencia.
4. Los riesgos altos y los vacíos relevantes también deben quedar relacionados con casos o con una observación.
5. Los escenarios agrupan casos por objetivo (por ejemplo «validación de monto»); un escenario puede cubrir varios requerimientos.
6. No incluyas texto largo: la matriz se lee de un vistazo.
