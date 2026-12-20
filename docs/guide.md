# ARA 2646 — Meteorologist · Caves: Detailed Usage Guide

![Banner](banner.svg)

## English

ARA 2646 is a local-first, trilingual (EN/PT/ES) earth and climate agent page for a **Meteorologist** studying **cave** microclimates. Open `index.html` directly or via GitHub Pages; the core experience needs no account or network, and observations stay on the device.

### What to measure
1. **Temperature and relative humidity** at the entrance, twilight zone and deep cave. Deep passages tend toward the mean annual surface temperature; deviations reveal airflow paths.
2. **Barometric pressure trend** outside and inside: caves "breathe" as pressure changes, exhaling cold air when outside pressure falls.
3. **Airflow direction and speed** at constrictions, plus CO₂ where instruments allow; stagnant air pockets can accumulate CO₂, especially in low, poorly ventilated passages in summer.
4. **Rainfall in the recharge area** and drip rates on speleothems: drip response lag after storms tells you how fast surface water reaches the cave.

### Interpreting patterns
- A strong entrance draft reversing between winter and summer is the classic chimney effect in multi-entrance systems.
- Condensation corrosion near entrances (warm humid air meeting cold rock) shapes cupolas and can damage formations; log dew point, not just temperature.
- Flood risk follows catchment rainfall, not just local rain: check upstream gauges before any trip into stream caves.
- Compare each visit with the seasonal baseline in your notes and flag anomalies (unusual warmth, dry drips, new airflow) for follow-up.

### Workflow
Record synoptic situation, instrument IDs and calibration dates with every session, export notes after fieldwork, and run `node tests/run.mjs` before committing changes. Keep EN/PT/ES texts in parity.

## Português (pt-BR)

O ARA 2646 é uma página de agente de terra e clima, local-first e trilíngue (EN/PT/ES), para um **Meteorologista** que estuda microclimas de **cavernas**. Abra `index.html` direto ou pelo GitHub Pages; a experiência principal não precisa de conta nem rede, e as observações ficam no dispositivo.

### O que medir
1. **Temperatura e umidade relativa** na entrada, na zona de penumbra e no interior profundo. Galerias profundas tendem à temperatura média anual da superfície; desvios revelam caminhos de fluxo de ar.
2. **Tendência da pressão barométrica** fora e dentro: cavernas "respiram" com as mudanças de pressão, exalando ar frio quando a pressão externa cai.
3. **Direção e velocidade do fluxo de ar** em estreitamentos, além de CO₂ quando houver instrumentos; bolsões de ar estagnado podem acumular CO₂, sobretudo em passagens baixas e mal ventiladas no verão.
4. **Chuva na área de recarga** e taxas de gotejamento em espeleotemas: o atraso da resposta do gotejamento após tempestades mostra a rapidez com que a água da superfície chega à caverna.

### Interpretando padrões
- Uma corrente de ar forte na entrada que se inverte entre inverno e verão é o clássico efeito chaminé em sistemas com várias entradas.
- A corrosão por condensação perto das entradas (ar quente e úmido encontrando rocha fria) molda cúpulas e pode danificar formações; registre o ponto de orvalho, não só a temperatura.
- O risco de inundação segue a chuva da bacia de captação, não apenas a chuva local: verifique medidores a montante antes de qualquer saída em cavernas com rio.
- Compare cada visita com a linha de base sazonal das suas anotações e sinalize anomalias (calor incomum, gotejamento seco, novo fluxo de ar) para acompanhamento.

### Fluxo de trabalho
Registre situação sinótica, IDs dos instrumentos e datas de calibração em cada sessão, exporte as anotações após o campo e rode `node tests/run.mjs` antes de commitar mudanças. Mantenha os textos EN/PT/ES em paridade.

## Español

ARA 2646 es una página de agente de tierra y clima, local-first y trilingüe (EN/PT/ES), para un **Meteorólogo** que estudia microclimas de **cuevas**. Abre `index.html` directamente o mediante GitHub Pages; la experiencia principal no necesita cuenta ni red, y las observaciones permanecen en el dispositivo.

### Qué medir
1. **Temperatura y humedad relativa** en la entrada, la zona de penumbra y el interior profundo. Las galerías profundas tienden a la temperatura media anual de la superficie; las desviaciones revelan rutas de flujo de aire.
2. **Tendencia de la presión barométrica** fuera y dentro: las cuevas "respiran" con los cambios de presión, exhalando aire frío cuando la presión exterior cae.
3. **Dirección y velocidad del flujo de aire** en estrechamientos, además de CO₂ cuando haya instrumentos; las bolsas de aire estancado pueden acumular CO₂, sobre todo en pasos bajos y mal ventilados en verano.
4. **Lluvia en el área de recarga** y tasas de goteo en espeleotemas: el retraso de la respuesta del goteo tras las tormentas muestra la rapidez con que el agua superficial llega a la cueva.

### Interpretación de patrones
- Una corriente fuerte en la entrada que se invierte entre invierno y verano es el clásico efecto chimenea en sistemas con varias entradas.
- La corrosión por condensación cerca de las entradas (aire cálido y húmedo contra roca fría) moldea cúpulas y puede dañar formaciones; registra el punto de rocío, no solo la temperatura.
- El riesgo de inundación sigue la lluvia de la cuenca de captación, no solo la lluvia local: consulta los medidores aguas arriba antes de cualquier salida en cuevas con río.
- Compara cada visita con la línea base estacional de tus notas y marca anomalías (calor inusual, goteo seco, nuevo flujo de aire) para seguimiento.

### Flujo de trabajo
Registra la situación sinóptica, los ID de instrumentos y las fechas de calibración en cada sesión, exporta las notas tras el campo y ejecuta `node tests/run.mjs` antes de confirmar cambios. Mantén los textos EN/PT/ES en paridad.
