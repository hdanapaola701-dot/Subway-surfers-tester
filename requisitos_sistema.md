Requisitos para la funcionalidad "Subway Surfers (Web)"

Diseños

Puedes encontrar los diseños siguiendo el enlace.

"Subway Surfers (Web)" es un videojuego web de carrera infinita (*endless runner*). El usuario controla a un personaje (avatar) que debe avanzar de forma automática a través de las vías del tren, esquivando obstáculos fijos y móviles, recolectando monedas y utilizando potenciadores (*power-ups*) para maximizar su puntuación antes de ser capturado por el inspector.

Iniciar una partida

El usuario puede iniciar una partida interactuando con la interfaz del menú principal:

* Al cargar la aplicación web, el sistema despliega de forma limpia todos los menús y paneles de estadísticas.  
* Si el usuario realiza un clic izquierdo en la zona central de la pantalla ("Press to Play"), el sistema limpia de inmediato los elementos de la interfaz e inicia el bucle principal de la carrera de forma fluida.

---

Formulario de menú e interfaz

La pantalla del menú principal permite configurar el perfil del jugador, gestionar la tienda económica y visualizar los eventos o clasificaciones globales de la temporada.

Restricciones de los campos

| Nombre | Tipo de campo | Valores válidos | Obligatorio |
| ----- | ----- | ----- | ----- |
| **Botón de Configuración** | botón interactivo | Al hacer clic, superpone de forma limpia una ventana con las opciones: Nickname, Sound (conmutador binario de audio) y Privacy Policy. Al hacer clic en la **X**, la ventana emergente debe cerrarse en el acto. | ☑️ |
| **Campo Nickname (Perfil)** | campo de texto | Permite la edición del nombre del jugador. Acepta otras  letras aparte  del alfabeto latino, números y caracteres especiales del sistema (como @). Restricción de longitud: Mínimo 1 carácter, máximo 10 caracteres. Si se ingresan caracteres como cirílico, japonés, el sistema debe permitir su entrada. | ☑️ |
| **Botón "Top Run"** | botón / menú | Despliega de manera instantánea el panel de clasificación y ranking de los mejores jugadores. Debe incluir una flecha de retorno visible en la esquina superior izquierda para regresar al menú principal. | ☑️ |
| **Botón "Bot Shop"** | botón / menú | Redirige al usuario a la interfaz de la Tienda de Potenciadores de un solo uso (*Single Use Shop*). | ☑️ |
| **Pestañas de Navegación de Tienda** | selección única | Ubicadas en la parte inferior de la tienda. Una de estas opciones: "Menu" (regresa al inicio), "Boosts" (mantiene iluminada la sección), "Free Stuff" (redirige a recompensas gratuitas por anuncios). | ☑️ |
| **Menú de Racha Diaria (Daily Streak)** | interfaz / evento | Muestra el progreso del desafío *Word Hunt* (Caza de Palabras) indicando la palabra activa del día (Ej: "KILOO"), un cronómetro con cuenta regresiva y un calendario de recompensas que incrementan su valor (cajas misteriosas y monedas) según los días consecutivos jugados. | ☑️ |
| **Área "Press to Play"** | zona clickeable | Al hacer un clic izquierdo en la zona central de la pantalla, limpia de inmediato los elementos de la interfaz e inicia la carrera de forma fluida. | ☑️ |

Por defecto, se elige el menú de la tienda en la pestaña "Boosts", mientras que el campo de "Nickname" mantiene el último perfil guardado de forma persistente en el almacenamiento local.

---

Sistema de Economía y Tienda

El juego gestiona dos variables monetarias para el usuario en la esquina superior derecha de la pantalla: **Monedas** y **Llaves**. Estos saldos regulan las transacciones dentro de la *"Bot Shop"* y en las ventanas emergentes de pre-partida.

Análisis de Restricciones Lógicas (Valores Límite)

Para garantizar la integridad transaccional, la pasarela de la tienda evalúa el balance de fondos del jugador aplicando las siguientes reglas:

* **Saldo Mínimo Absoluto (Cero Fondos)**: Si el contador de monedas es equivalente a 0 e intenta comprar una patineta (*Hoverboard*) de 300 monedas o una caja sorpresa (*Mystery Box*) de 500 monedas, el botón verde de precio debe cambiar a un estado inactivo (color gris) o emitir una notificación visual de *"Fondos insuficientes"*, impidiendo transacciones negativas.  
* **Frontera de Fondos Justos (Frontera Exacta)**: Si el usuario cuenta con exactamente 300 monedas en su balance y ejecuta la compra de una patineta (costo: 300 monedas), el sistema debe procesar la transacción de forma síncrona: incrementa el inventario de patinetas en \+1 y descuenta el saldo actualizando el contador de monedas a exactamente 0\.  
* **Frontera de Insuficiencia por Unidad Mínima (Frontera \-1)**: Si el usuario cuenta con exactamente 299 monedas e intenta realizar la compra de un artículo de 300 monedas, el sistema de juego debe denegar la transacción de manera automática para bloquear saldos que resulten en valores negativos.  
* **Estrés de Entrada (Click Spamming)**: Si el usuario presiona el botón verde de compra repetidamente a alta velocidad (mínimo 10 clics por segundo), el software debe procesar los descuentos y entregas de ítems uno por uno de manera secuencial; la interfaz no debe congelarse ni omitir el cobro de monedas.

---

Panel "Mecánicas de Jugabilidad y Controles"

Durante la carrera, el movimiento lateral y vertical del personaje se controla de forma digital a través de las **Flechas de Dirección** del teclado físico.

Mecánicas de movimiento del avatar

| Mecánica | Tecla | Comportamiento en Carrera |
| ----- | ----- | ----- |
| **Mecánica de Salto (Jump)** | Flecha Arriba | El personaje ejecuta una parábola de salto vertical. Su caja de colisión (*hitbox*) inferior se desactiva respecto a las vallas bajas del suelo y se activa de forma positiva para permitirle correr sobre el techo de los vagones de tren. |
| **Mecánica de Deslizamiento (Slide)** | Flecha Abajo | El personaje se agacha y rueda por el suelo para pasar por debajo de letreros altos. Si se presiona en el aire, ejecuta una cancelación inmediata del arco de salto (*fast fall*), obligando al avatar a regresar al suelo de forma instantánea. |
| **Cambio de Carril Lateral (Lane Shift)** | Flecha Izquierda / Derecha | El personaje realiza un desplazamiento lateral inmediato y simétrico hacia el carril adyacente seleccionado (izquierdo o derecho) dentro de los tres carriles que componen el escenario. |

Estado del final de partida

| Campos / Escenario | Comportamiento Visual | Acción del Sistema |
| ----- | ----- | ----- |
| **Colisión Lateral (Tropiezo)** | El personaje impacta de lado contra un tren o una valla y ejecuta una animación de tropiezo. | El inspector de seguridad aparece inmediatamente detrás del avatar en la pantalla como advertencia visual de tiempo. |
| **Colisión Crítica (Impacto Frontal)** | Un impacto frontal directo contra cualquier tren en movimiento o muro de concreto reduce la velocidad del personaje a cero. | El sistema detiene la carrera, activa el estado de "Arrestado" y despliega la pantalla de puntuación final (*Score Screen*). |

---

Parámetros de Potenciadores (Power-ups) y Coleccionables

El panel de potenciadores regula los objetos flotantes distribuidos de forma procedimental a lo largo de las vías que alteran temporalmente las físicas o recompensas del usuario:

* **Imán de Monedas (Coin Magnet)**: Al recolectarse, activa una atracción magnética automática de todas las monedas distribuidas en los tres carriles hacia la posición del avatar, eliminando la necesidad de cambiar de carril para recolectarlas.  
* **Mochila Cohete (Jetpack)**: Anula de forma temporal la gravedad terrestre del juego. La cámara realiza un desplazamiento vertical hacia arriba (*pan-up*), posicionando al personaje en un carril aéreo exclusivo y libre de obstáculos, donde recolecta filas de monedas automáticamente mientras dure su temporizador.  
* **Tenis Súper Saltarines (Super Sneakers)**: Multiplican la altura máxima de la mecánica de salto. Permiten al avatar saltar por encima de vagones de tren completos directamente desde el nivel del suelo de las vías.  
* **Brincolín (Pogo Stick)**: Ejecuta un impulso vertical masivo de un solo uso que transiciona al personaje momentáneamente al espacio aéreo para capturar un grupo concentrado de monedas, devolviéndolo al carril terrestre en un estado seguro al descender.  
* **Estrella Multiplicadora (2x Score Multiplier)**: Duplica temporalmente la velocidad del algoritmo matemático que calcula e incrementa la puntuación total de la partida en el marcador de la esquina superior derecha.  
* **Caja Sorpresa (Mystery Box)**: Ítem coleccionable de recompensa aleatoria (*loot*). Al hacer contacto con ella, desaparece de la vía y se almacena en el inventario temporal de la partida. El objeto permanece bloqueado y solo se permite su apertura una vez que el usuario llega a la pantalla de fin de juego (*Game Over*).

