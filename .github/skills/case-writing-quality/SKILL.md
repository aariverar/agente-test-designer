---
name: case-writing-quality
description: Guía para redactar casos de prueba claros, atómicos y reproducibles (nombre, precondiciones, datos, pasos y resultado esperado). Úsala al llenar las filas de casos respetando las columnas del formato del perfil.
version: 1.0.0
---
# Calidad de redacción de casos

Respeta siempre las columnas y el orden que define el formato de tu perfil; esta guía solo dice **cómo escribir** su contenido.

## Nombre
Verbo + objeto + condición, específico: «Rechazar pago con monto superior al tope de la póliza». Nunca «Prueba 1» ni «Validar monto».

## Precondiciones y datos de entrada
- Estado del sistema y del usuario necesarios (rol, datos existentes).
- Valores concretos tomados de la fuente (campos, límites, catálogos). Si faltan, escribe «por definir» y registra la duda.
- Datos ficticios: nunca reales ni sensibles.

## Pasos
- Numerados, uno por acción, en imperativo, ejecutables por alguien que no conoce el sistema.
- Sin ambigüedad: «Ingresar 100 001 en Monto», no «Ingresar un monto alto».
- Usa saltos de línea dentro de la celda para las listas.

## Resultado esperado
- Observable y específico: mensaje exacto, estado, valor calculado o registro creado.
- Un resultado verificable por caso; si hay varios efectos, enuméralos y todos deben ser comprobables.
- Si el documento no define el resultado, no lo inventes: indícalo.

## Prioridad y complejidad
- Prioridad según riesgo e impacto (la skill de riesgos del analista sirve de guía).
- Complejidad según número de pasos, datos y dependencias.

## Antes de entregar
- Ninguna fila es copia de otra con distinto título.
- Cada celda obligatoria tiene contenido o una nota de por qué falta.
- El caso se entiende sin leer el documento fuente.
