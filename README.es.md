[English](README.md) · [Italiano](README.it.md) · [Deutsch](README.de.md) · **Español** · [Français](README.fr.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [中文](README.zh.md)

# PROTON

**Una estación FT8, FT4 y JTTY completa para Windows: receptor, transmisor, operador automático, libro de guardia y control desde el teléfono en un solo programa.**

by IU5VLR · Gabriele Ciampalini

**[⬇ Descargar](https://github.com/IU5VLR/proton-update/releases/latest)** · gratis durante 30 días

[![PROTON](docs/img/cover.es.jpg)](https://iu5vlr.github.io/proton-update/?lang=es)

![PROTON](docs/img/radio.png)

*La pantalla Radio (interfaz en inglés). Las estaciones proceden de grabaciones públicas de prueba.*

## Qué es PROTON

PROTON es un programa para radioaficionados con licencia. Conectas el transceptor al PC con su cable USB y PROTON hace todo lo que necesita una estación de modos digitales: escucha la banda, decodifica las señales, transmite tus respuestas, sintoniza la radio y escribe el log.

No necesita ningún otro programa de modos digitales: el decodificador y el transmisor son propios.

## Qué hace, en la práctica

- **Decodifica FT8 y FT4** con su propio receptor y muestra cada estación con bandera, país, distancia y rumbo.
- **Hace el QSO por ti, si quieres.** En AUTO elige a quién llamar, completa el contacto y lo registra. En MANUAL haces clic tú y él te sigue, como en los programas que ya conoces.
- **Te dice a quién conviene llamar.** La pantalla Clasificación ordena las estaciones de cada periodo: primero los países nuevos y los otros continentes, y quien te llama siempre arriba.
- **Te muestra dónde te están escuchando**, en vivo sobre un mapa, a partir de los informes públicos de recepción.
- **No pierde a quien te llama.** Quien llega durante un QSO espera en cola y recibe respuesta justo después.
- **Maneja la radio por sí solo**: encuentra el puerto, ajusta banda, modo y frecuencia, y lee potencia y ROE.
- **Lleva el log**: exportación ADIF y Excel, con eQSL, libro de QRZ.com y spots al DX cluster enviados en cuanto se registra el QSO.
- **Funciona desde el teléfono.** Escaneas un código QR y manejas la estación desde cualquier lugar, también en 4G y 5G, con el audio de la radio. En el teléfono no se instala nada.
- **JTTY**, el nuevo modo de texto libre, con registro de QSO.
- **Nueve idiomas**: español, inglés, italiano, alemán, francés, portugués, ruso, japonés, chino.

## Sabe quién te va a contestar.

Cada 15 segundos PROTON mira cada estación que escucha y estima la probabilidad de que el QSO se complete de verdad desde tu estación, hoy, en esta banda. Después pondera cuánto vale ese contacto para ti.

- **En AUTO es tu operador.** Llama, contesta, completa y registra por sí solo. Da prioridad a quien llama desde otro continente, pone en cola a quien llega durante un QSO y deja de insistir cuando nadie contesta.
- **En Clasificación mandas tú.** Las mismas predicciones se convierten en una lista ordenada, con la probabilidad de respuesta junto a cada indicativo. Eliges con un clic, y PROTON nunca toma el mando.
- **Te dice por qué.** Cada sugerencia llega con sus razones en palabras sencillas: acaba de terminar un QSO, nadie más le llama, país nuevo.

**Cuando PROTON da un número, eso es lo que pasa.** Comprobado en 525.742 casos de regiones y días que nunca había visto.

| PROTON dice | 20 % | 40 % | 60 % | 80 % |
|---|:---:|:---:|:---:|:---:|
| Ocurrió | **20 %** | **38 %** | **57 %** | **77 %** |

**Dos estaciones llaman, una recibe respuesta.** PROTON acierta cuál 81 veces de cada 100. Probado en 67.419 llamadas que nunca había visto.

![Ranking](docs/img/ranking.png)

*La pantalla Clasificación: a quién llamar ahora, con la probabilidad de respuesta (interfaz en inglés).*

## Medido, no prometido

Hemos ejecutado PROTON y los dos programas de FT8 más usados sobre las mismas grabaciones. **A** es el más usado, **B** la alternativa más conocida. Los dos estaban ajustados a su decodificación más sensible.

### 1. Grabaciones de banda real

62 periodos de 15 segundos de un conjunto público de pruebas de FT8, 38 de ellos de una banda de 20 m saturada.

| | Mensajes decodificados | Ventaja de PROTON |
|---|---:|---:|
| PROTON, cada periodo por separado | **1.836** | |
| Programa B | 1.645 | **+12 %** |
| Programa A | 1.460 | **+26 %** |
| PROTON como lo usas tú (recuerda los periodos anteriores) | **2.038** | **+24 %** sobre B · **+40 %** sobre A |

De los mensajes decodificados por A, a PROTON se le escapó el 1,3 %. De los decodificados por B, el 3,0 %.

### 2. Señales débiles, con verdad conocida

600 señales generadas a niveles exactos en ruido blanco, 60 por nivel.

![sensitivity](docs/img/sensitivity.png)

| Nivel de señal | PROTON | A | B |
|---|:---:|:---:|:---:|
| −21 dB | **59 / 60** | 30 / 60 | 3 / 60 |
| −22 dB | **50 / 60** | 2 / 60 | 0 / 60 |
| −23 dB | **32 / 60** | 0 / 60 | 0 / 60 |
| −24 dB | **16 / 60** | 0 / 60 | 0 / 60 |
| La mitad de las señales se decodifica a | **−23 dB** | −21 dB | −20 dB |

### 3. Banda saturada, con verdad conocida

1.200 señales generadas, 40 por periodo, de muy débiles a muy fuertes.

| | PROTON | A | B |
|---|:---:|:---:|:---:|
| Todas las señales | **95,9 %** | 85,6 % | 83,6 % |
| Señales débiles (por debajo de −15 dB) | **86 %** | 56 % | 46 % |

### Qué significa para ti

PROTON decodifica señales **2 dB más débiles que A y 3 dB más débiles que B**. Para que los otros programas la decodifiquen, la misma estación necesitaría cerca de un 60 % más de potencia (A) o el doble de potencia (B). Esto vale para la recepción: no cambia lo lejos que llega tu señal.

### Cómo hemos medido, y los límites

- Los otros programas se usaron tal como se distribuyen, sin modificar, en las versiones incluidas en Ubuntu 24.04 LTS (diciembre de 2026). Las versiones más recientes pueden comportarse de otro modo.
- Las señales generadas son mensajes estándar en ruido gaussiano, con la relación señal/ruido referida a 2500 Hz como es habitual. Las bandas reales tienen además desvanecimiento e interferencias, por eso mostramos los dos tipos de prueba.
- Tus resultados dependen de tu antena, de tu ruido y de la propagación. Para eso está el mes gratuito.

## Nuestro transmisor funciona mejor.

Decodificar más es la mitad del trabajo. La otra mitad es que tu llamada pase cuando diez estaciones llaman a la misma. PROTON gestiona la transmisión por ti.

- **Reserva la llamada.** Con Reservar, tu llamada espera mientras la estación está ocupada y sale en cuanto puede escucharte.
- **Señal limpia, en automático.** PROTON mantiene controlado el nivel de audio para que el ALC se quede donde debe, y muestra potencia y ROE mientras transmites.
- **No desperdicia ni un periodo.** Las respuestas salen en el periodo siguiente, y cuando un QSO termina, quien te llamaba ya está recibiendo respuesta.

| | respuestas cada 100 llamadas | |
|---|:---:|:---:|
| PROTON | **17** | |
| Programa B, ajustes predeterminados | 10 | **+70 %** |
| Programa A, ajustes predeterminados | 15 | **+13 %** |

Calculado a partir de las tasas de respuesta medidas en 172.596 llamadas reales de 13.434 estaciones, en el mismo periodo y con la misma señal. Los otros dos programas están con sus ajustes de transmisión predeterminados.

## Construido como un sistema de control

- **Núcleo escrito en Rust**: velocidad nativa, nada más que instalar, memoria segura. La ventana usa tecnología web, así que PC, tableta y teléfono comparten la misma interfaz.
- **Un diseño tomado de los sistemas de tiempo real usados en coches e instalaciones industriales**: muchos procesos pequeños, cada uno con una sola tarea, que solo se hablan con mensajes comprobados. Si uno se detiene, se reinicia solo y los demás siguen trabajando.
- **Un guardián por encima de todo**, con una regla: en caso de duda, el transmisor está apagado. Cada transmisión tiene caducidad, y si el programa muere la radio vuelve a recepción.
- **Cierras la ventana y se detiene todo** en menos de un segundo (0,6 s medidos).
- **Protección del transmisor**: un límite ajustable de minutos de transmisión por hora.
- **Enlace remoto cifrado** de extremo a extremo, directo entre teléfono y estación.
- **Más de 800 comprobaciones automáticas** antes de cada versión.
- **Ningún código tomado de otros programas**: el decodificador se escribió desde cero. Las licencias de terceros van listadas en el paquete.

![Dashboard](docs/img/dashboard.png)

*El Dashboard: el QSO en curso y el mapa de dónde te escuchan (interfaz en italiano).*

<img src="docs/img/phone.png" width="300" alt="PROTON on a phone">

*La misma estación en el teléfono.*

## Pruébalo gratis durante 30 días

1. [Descarga el instalador](https://github.com/IU5VLR/proton-update/releases/latest) y ejecútalo.
2. Conecta la radio con su cable USB.
3. Escribe tu indicativo y tu locator. PROTON encuentra la radio por sí solo.

Es la versión completa: sin tarjeta de pago y sin registro. Durante la beta pública, el código de licencia tras los 30 días también es gratuito: pídeselo a IU5VLR.

### Qué necesitas

- Windows 10 u 11 de 64 bits.
- Un transceptor Icom (CI-V) o Yaesu (CAT) con USB. PROTON se desarrolla y se prueba en el aire con un Icom IC-7300.
- Internet solo para los mapas, los informes de recepción y el enlace con el teléfono.

---

PROTON es una beta pública, no comercial, que se entrega sin ninguna garantía. Cada copia es personal y no puede redistribuirse. La transmisión es responsabilidad del operador con licencia: sigue las normas de tu país, incluidas las de operación automática.

© 2026 IU5VLR · Gabriele Ciampalini
