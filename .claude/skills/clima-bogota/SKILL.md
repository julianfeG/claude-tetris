---
name: clima-bogota
description: Consulta en la web el clima actual y el pronóstico de Bogotá D.C., Colombia. Úsala cuando el usuario pida el clima, el tiempo, la temperatura o la probabilidad de lluvia en Bogotá.
---

# Clima de Bogotá D.C.

Haz una consulta nueva cada vez que se lance la skill. No respondas de memoria ni reutilices datos anteriores de la conversación.

## Consulta

Ejecuta con la herramienta Bash:

```bash
curl -sS --max-time 20 "https://api.open-meteo.com/v1/forecast?latitude=4.711&longitude=-74.0721&current=temperature_2m,apparent_temperature,relative_humidity_2m,precipitation,weather_code,wind_speed_10m&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max,uv_index_max&timezone=America%2FBogota&forecast_days=3"
```

Si falla o devuelve un error, busca el clima de Bogotá con WebSearch e indica qué fuente usaste. Si tampoco funciona, dilo; no inventes datos.

## Códigos `weather_code` (WMO)

| Código | Estado |
| --- | --- |
| 0 | Despejado |
| 1, 2 | Parcialmente nublado |
| 3 | Nublado |
| 45, 48 | Niebla |
| 51–57 | Llovizna |
| 61–67 | Lluvia |
| 71–77 | Nieve o granizo fino |
| 80–82 | Chubascos |
| 95–99 | Tormenta eléctrica |

## Respuesta

En español y breve:

1. **Ahora** (con la hora local de la medición): estado, temperatura, sensación térmica, humedad, precipitación y viento.
2. **Hoy y los dos días siguientes**, en una tabla: estado, mínima, máxima, probabilidad de lluvia e índice UV máximo.
3. Una recomendación de una línea (paraguas, abrigo, protector solar).
4. La fuente: Open-Meteo (datos de modelo, no de una estación meteorológica).
