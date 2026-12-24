---
name: test-design-techniques
description: Aplica técnicas de diseño de pruebas (particiones de equivalencia, valores límite, tablas de decisión, transiciones de estado, flujos alternos y negativos) para derivar casos de cada requerimiento. Úsala al diseñar casos de prueba.
version: 1.0.0
---
# Técnicas de diseño de pruebas

Elige la técnica según la naturaleza del requerimiento; combina varias cuando haga falta.

| Si el requerimiento… | Técnica | Casos típicos |
|---|---|---|
| valida un campo o rango | Particiones de equivalencia + valores límite | una clase válida por partición, mínimo, máximo, justo debajo y justo encima, vacío, formato inválido |
| combina condiciones (si A y B entonces C) | Tabla de decisión | una columna por combinación relevante; reduce solo las equivalentes |
| tiene estados y transiciones | Transición de estados | cada transición válida, transiciones inválidas, estado final |
| describe un proceso de punta a punta | Flujo principal + alternos | camino feliz, cada rama alterna, cada excepción |
| depende del rol | Permisos | cada rol permitido, cada rol denegado, sin sesión |
| integra sistemas | Integración | respuesta correcta, error, timeout, dato duplicado |
| calcula montos o fechas | Cálculo | valores típicos, redondeo, cero, negativos, fin de mes o año |

## Reglas
1. Cada requerimiento y criterio recibido debe quedar cubierto por al menos un caso; indícalo en la trazabilidad.
2. Un caso verifica **un solo objetivo**. Si cambias dos variables a la vez, no sabrás cuál falló.
3. No existe cuota ni máximo de casos: el número lo define la cobertura.
4. No repitas casos que solo cambian el título. No incluyas casos habituales (ingreso, campos obligatorios) si los requerimientos no los exigen.
5. Cubre lo negativo y lo límite, no solo el camino feliz.
6. Los riesgos altos reciben más profundidad y prioridad alta.
7. Si la evidencia no alcanza para un resultado esperado, dilo en observaciones; no lo inventes.
