# Scalper Pro — Indicador de TradingView (Pine Script v5)

Indicador para **TradingView** pensado para la temporalidad de **1 minuto**. Reúne en un solo
script todas las herramientas pedidas:

| Función | Qué hace |
|---|---|
| **Velas grandes** | Resalta las velas que se mueven **más de 20 puntos** (umbral configurable). |
| **Opening Range (OR)** | Dibuja el rango de apertura de cada sesión (duración configurable, p. ej. 15 min). |
| **High / Low de sesión** | Marca las zonas máximo y mínimo de cada sección/sesión. |
| **VWAP por sesión** | VWAP anclado que se reinicia al empezar cada sesión. |
| **POC por sesión** | Point of Control (precio con mayor volumen) calculado por sesión. |
| **FVG** | Detecta y dibuja los Fair Value Gaps (alcistas y bajistas). |

> **Sección = sesión.** Por defecto la sesión es la RTH de Nueva York `09:30–16:00`.
> Todo (OR, High/Low, POC, VWAP) se reinicia al comenzar cada nueva sesión, de forma que
> cada sección tiene sus propios niveles.

## Cómo instalarlo

1. Abre **TradingView** y entra en cualquier gráfico.
2. Abajo, pulsa **Pine Editor**.
3. Borra el contenido del editor y pega todo el archivo [`scalper_pro.pine`](./scalper_pro.pine).
4. Pulsa **Add to chart / Añadir al gráfico**.
5. Cambia la temporalidad del gráfico a **1 minuto**.

## Configuración (icono ⚙️ del indicador)

- **Sesión / Sección**
  - *Horario de la sesión*: por defecto `0930-1600`. Cámbialo según tu mercado.
  - *Zona horaria*: por defecto `America/New_York`.
  - *Limitar a una sesión*: si lo desactivas, cada **día** cuenta como una sección.
- **Velas grandes**
  - *Movimiento mínimo (puntos)*: por defecto **20**.
  - *Medir por*: `Rango (High-Low)` o `Cuerpo (Open-Close)`.
- **Opening Range**: duración en minutos (15 por defecto).
- **POC**: *Tamaño de bin* en puntos (1.0 por defecto). Bins más pequeños = POC más preciso.
- **FVG**: extender en barras y opción de borrar el FVG cuando el precio lo rellena.

## Alertas incluidas

- **Vela grande** — cuando una vela supera el umbral de puntos.
- **Nuevo FVG** — cuando se forma un nuevo Fair Value Gap.

Crea la alerta con el botón **Alertas → Condición → Scalper Pro**.

## Notas

- Los **puntos** se miden en la unidad de precio del símbolo (en índices/futuros 1 punto = 1.0).
  Ajusta el umbral de 20 si operas un instrumento con otra escala.
- El **POC** usa un perfil de volumen aproximado (reparte el volumen de cada vela entre los
  niveles de precio que cubre). Para mayor precisión reduce el *tamaño de bin*.
- El indicador es de **uso educativo**; no constituye una recomendación de inversión.
