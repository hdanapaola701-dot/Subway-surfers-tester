# 👾 Proyecto Subway Surfers Web - Pruebas Exploratorias e Ingeniería de Requisitos

Subway Surfers es una aplicación web de carrera infinita (*endless runner*). El usuario controla a un personaje (avatar) que debe avanzar de forma automática a través de las vías del tren, esquivando obstáculos fijos y móviles, recolectando monedas y utilizando potenciadores (*power-ups*) para maximizar su puntuación antes de ser capturado por el inspector.

Este proyecto fue ejecutado de manera **independiente** con el objetivo de demostrar mi enfoque analítico como QA, mi capacidad de adaptación ante software sin documentación previa y mi rigor técnico en el diseño de escenarios de prueba para la industria del Game QA.

---

## 🎯 Objetivo del Proyecto

El propósito de este proyecto independiente fue auditar el bucle principal de juego (*core loop*) y la interfaz del menú de Subway Surfers mediante **metodologías de pruebas exploratorias**. Ante la ausencia de especificaciones técnicas iniciales, el objetivo clave fue realizar ingeniería inversa para **construir una documentación de requisitos formal basada en la experiencia de usuario** y, a partir de ella, estructurar una suite de pruebas en Excel que garantice la estabilidad de las mecánicas antes de una fase de automatización.

---

## 🦹 Alcance de las pruebas

Las pruebas cubren el flujo inicial de configuración y el núcleo de controles en carrera de forma acotada, detectados durante las sesiones exploratorias:

📍 **Configuración de la interfaz (UI)**
* Ingreso de Nickname con validación de caracteres latinos, números y caracteres internacionales (como `泉ユキ`).
* Restricciones de longitud del texto del perfil (rango estricto de 1 a 10 caracteres lógicos).
* Verificación de conmutadores binarios de audio (Música/Sonido) ante acciones del usuario.
* Validación de enlaces de políticas de privacidad y cierre de ventanas emergentes.

🚖 **Gestión de economía y tienda**
* Elección y adquisición de artículos en la tienda económica (ej. Hoverboards).
* Validación de la actualización dinámica del balance de monedas y llaves en tiempo real.
* Verificación de restricciones financieras y control de fronteras ante saldo insuficiente para evitar saldos negativos.

🔐 **Eventos y anuncios integrados**
* Despliegue del panel de misiones diarias "My Tour" y cronómetros de racha (Reto "KILOO" y cuenta regresiva de 18h 30m).
* Simulación de flujos de reproducción de comerciales web mediante anuncios de televisión.
* Validación de la acreditación exacta de ítems e incremento de potenciadores tras finalizar los anuncios.

💳 **Control físico del avatar (Inputs)**
* Mapeo de flechas de dirección para la ejecución precisa de mecánicas de salto y deslizamiento.
* Validación de la cancelación inmediata del arco de salto en el aire (*fast fall*) al presionar Flecha Abajo.
* Verificación de desplazamientos laterales simétricos e instantáneos entre los 3 carriles de la vía.

💬 **Matriz de colisiones y fin de partida**
* Detección de colisiones menores laterales (animación de tropiezo) y despliegue temporal del inspector.
* Verificación de impacto crítico frontal directo contra vagones en movimiento o muros de concreto.
* Validación de detención de velocidad a cero instantánea y transición limpia a la pantalla de puntuación (*Game Over*).

---

## 🟣 Lógica de funcionamiento (Deducida mediante Exploración)

* En el estado inicial, la interfaz despliega el menú principal cargando el último perfil guardado de forma persistente en el almacenamiento local.
* El campo *Nickname* valida entradas en tiempo real; bloquea caracteres fuera de las reglas del sistema y restringe la longitud para mitigar desbordamientos.
* Los botones de audio (*Sound/Music*) operan como conmutadores binarios, mutando los canales de sonido de forma síncrona.
* Las transacciones en la tienda económica (*Bot Shop*) calculan el balance síncronamente ($M_{final} = M_{inicial} - Costo$) para prevenir saldos negativos menores a 0.
* Durante la carrera, el personaje avanza automáticamente; las flechas de dirección ejecutan interrupciones físicas instantáneas.
* Cualquier colisión frontal crítica detiene los contadores de velocidad a cero, cancela el bucle de juego e invoca la pantalla de puntuación final.

## 🪶 Contenido del Proyecto

A partir de las sesiones de exploración activa, se consolidaron los siguientes artefactos de ingeniería de calidad dentro del libro de trabajo de Excel:

1. **Documento de Especificación de Requisitos:** Estructura formal redactada desde cero que define los criterios de aceptación de la UI y las físicas del gameplay.
2. **Matriz de Control de Calidad (Excel):** Un ecosistema integral compuesto por **13 escenarios en la Lista de Validación**, **39 puntos de control en la Lista de Comprobación** (*Checklist*) y **16 Casos de Prueba** estructurados formalmente con sus respectivos pasos y resultados esperados.

### 📁 Estructura de Archivos
```plaintext
Subway-surfers-tester/
│
├── README.md                                  # Documentación general y alcance de la auditoría
├── requisitos_sistema.md                      # Documentación de requisitos formalizada desde cero
└── Matriz_Casos_Prueba_SubwaySurfers.xlsx     # Lista de validación, checklist y 16 casos de prueba en Excel
```

## 🧩 Tecnologías y Herramientas

* **Navegador de pruebas:** `Google Chrome` (Versión oficial estable 150.0.7871.182).
* **Gestión de la documentación de QA:** `Microsoft Excel` (Diseño y ejecución de 13 puntos de validación, 39 de comprobación y 16 casos de prueba estructurados).
* **Metodología principal:** Pruebas Exploratorias (*Exploratory Testing*) y diseño de pruebas de caja negra.
* **Técnica de ingeniería:** Ingeniería Inversa de Requisitos y análisis de comportamiento de software.
* **Diseño de pruebas:** Análisis de Valores Límite (BVA) y Particiones de Equivalencia aplicados a campos de texto y balances económicos de la tienda.
* **Gestión de proyectos y seguimiento de defectos:** `jira` (Planificación del ciclo de vida de bugs y reportes técnicos).
* **Control de versiones y almacenamiento de código:** `git` / `github`.

---

## 🪄 Enfoque de testing

El enfoque de este proyecto independiente se centró en el **testing exploratorio estructurado**, aplicando el instinto de QA para descubrir reglas de negocio ocultas y comportamientos no controlados de la aplicación.

Incluye:
* **Ingeniería Inversa de Software:** Observación del comportamiento de las *hitboxes*, tiempos de respuesta y límites del sistema de monedas para documentar las reglas que el juego sigue internamente.
* **Pruebas de Frontera y Stress de Entrada:** Verificación exhaustiva de saldos exactos (0, 299 y 300 monedas) y *click spamming* rápido en la tienda para evaluar si el software procesa las solicitudes una a una o genera condiciones de carrera (*Race Conditions*).
* **Validación de Flujos Asincrónicos:** Evaluación de las interrupciones del bucle principal del juego y silenciado de audio mientras se despliegan comerciales web externos de recompensas.

## ⚡ Aspectos destacados

* **Habilidad de Ingeniería Inversa:** Capacidad demostrada para entrar a un software desconocido, entender su lógica sin manuales y redactar una documentación de requisitos profesional desde cero.
* **Estructura Metódica en Excel:** Cobertura de 68 escenarios de calidad totales, divididos estratégicamente en listas de validación, comprobación y casos de prueba para auditar el menú y las físicas de carrera.
* **Enfoque de Seguridad Lógica:** Validación de fronteras financieras deducidas para garantizar el comportamiento esperado e impedir fraudes o saldos negativos en la economía local del juego.
* **Orientación Autónoma al Game QA:** Evidencia práctica del criterio, autonomía y rigurosidad técnica de un tester aplicados a las dinámicas aceleradas de la industria de los videojuegos y el streaming.

## 🎯 Objetivo

Garantizar que la experiencia inicial y los controles de juego de Subway Surfers respondan con total precisión matemática y física, demostrando cómo un enfoque de QA independiente puede estructurar, documentar y asegurar la calidad de un software interactivo partiendo únicamente de la exploración activa.

CONCLUCIÓN


El desarrollo independiente de este proyecto demostró mi capacidad para aplicar Ingeniería Inversa y Pruebas Exploratorias en un entorno interactivo y dinámico como son los videojuegos. Afrontar un software sin documentación previa me permitió demostrar mi habilidad para deducir reglas de negocio complejas y estructurar un ecosistema de calidad robusto desde cero.El éxito final de este proyecto no solo radica en la detección de comportamientos del sistema, sino en la creación de una infraestructura de QA sólida en Excel compuesta por 68 escenarios de cobertura (13 de validación, 39 de comprobación y 16 casos de prueba estructurados) [I]. Este proceso consolida mi criterio técnico para transformar la experiencia de juego en especificaciones formales de ingeniería, preparándome con bases firmes para asegurar la calidad en la industria del Game QA y las plataformas de Streaming.
