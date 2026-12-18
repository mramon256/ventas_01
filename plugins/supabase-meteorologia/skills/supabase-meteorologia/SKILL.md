---
name: supabase-meteorologia
description: Consulta de solo lectura del proyecto Supabase de la práctica ETL meteorológica mediante MCP.
---

# Supabase meteorología

Usa el servidor MCP `supabase` incluido en este plugin para consultar el proyecto configurado.

## Alcance

- El proyecto se limita a `jyeovxgtknrzubqjtxaa`.
- El servidor está configurado con `read_only=true` y solo habilita las categorías `database` y `docs`.
- Para consultas de datos, usa únicamente sentencias `SELECT` sobre `public.mediciones_meteorologicas`.
- No intentes insertar, actualizar, borrar, aplicar migraciones ni cambiar configuración.
- Si una operación requiere escritura o permisos adicionales, explica la limitación y solicita que el usuario indique otro flujo.

## Esquema conocido

`public.mediciones_meteorologicas` contiene `id`, `ciudad`, `fecha_hora`, `temperatura_c`, `humedad_pct`, `precipitacion_mm` e `importado_en`. Ordena explícitamente los resultados cuando el usuario pida una secuencia; Postgres no garantiza el orden sin `ORDER BY`. Limita el tamaño de las consultas cuando sea posible.
