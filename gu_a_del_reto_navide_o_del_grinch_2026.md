# 🎄 Guía Maestra: Reto Navideño del Grinch 2026

Documento maestro de arquitectura, códigos, mecánica, archivos requeridos y pendientes reales del juego de Navidad 2026 en Guatemala (**URL base:** `tonocotto96.github.io/Huerto-Del-Molino`).

---

## 🗺️ Mapa Completo del Recorrido (Pasos 0 al 5)

| Paso | Formato | Ubicación / Archivo | Clave / Acción de Desbloqueo | Siguiente Destino |
| :--- | :--- | :--- | :--- | :--- |
| **Paso 0** | Físico + Memes (Drive) | Árbol de Navidad → `pikachu.png` → Meme mono | Caja regalo → `QR01` → zoom en Pikachu (`QR02`) → meme mono con URL | Abre `tonocotto96.github.io/Huerto-Del-Molino` (`index.html`) |
| **Paso 1** | Web (Tienda falsa) | `index.html` (*El Huerto Del Molino*) | Pista en *Privacy Policy → archivo histórico* (`titahelados.jpg`) → Comprar **`Níspero`** | Redirección automática a `reto_grinch.html` |
| **Paso 2** | Físico + Video | Columpio parque de la colina → 2.º punto físico | Debajo del columpio: `QR03` (video) → lleva al 2.º punto con código **`TACUAZINES2026`** | Se ingresa en `reto_grinch.html` y libera Paso 3A |
| **Paso 3A/B** | Presencial + Web | Casa V13 (con **La Tita** y **Elfa Mágica**) + `reto_grinch.html` | Pedir clave **`MAX`** a la elfa mágica y responder **5 de 13** preguntas al azar (fallar activa **1 de 10** retos mentales + bloqueo 30s) | Habilita cierre (Paso 3C) |
| **Paso 3C** | Presencial | Casa V13 (con **La Tita**) | Darle un **abrazo** (*"un nudo suave que une dos ritmos distintos"*) | La Tita entrega tarjeta física con **3 coordenadas** |
| **Paso 4** | Físico (Casa) | Google Maps + 3 muebles en casa | `33.41572, -111.83109` (**Mesa**), `40.45355, -3.87233` (**Nevera**), `14.20167, -89.79192` (**Sofá**) | Armar rompecabezas de 3 piezas (**`QR04`**) hacia `radio_grinch.html` |
| **Paso 5A** | Llamada + Web | `radio_grinch.html` (Puerta de acceso) | Ubicar `40.75634, -73.33431`, llamar a esa persona y pedir clave: **`CHAPINAENNUEVAYOL`** | Abre reproductor *Radio Grinchera 95.7 FM* |
| **Paso 5B** | Web (Audio) | `radio_grinch.html` (Reproductor FM) | Bajar velocidad en `⋮` a **`0.5x`** (y usar reversa si aplica), oír las 3 pistas, dar **3 toques** en `Radio Grinchera 95.7 FM` e ingresar **`TRINEOVERDE26`** | Muestra correo ganador + selfie navideña |

---

## 🎁 Paso 0: Regalo en el Árbol y Cadena de Memes

1. **Caja llamativa debajo del árbol de Navidad** con tarjeta física:
   * **DE:** *ALGUIEN QUE NO LE GUSTA LA NAVIDAD*
   * **PARA:** *FAM JUAREZ*
2. **Debajo del regalo** va pegado **`QR01`** con la nota: *"Escanea bajo tu propio riesgo."*
3. **`QR01`** lleva en Google Drive a **`pikachu.png`** (*"¡Con que sí lo abrieron!"*) con **`QR02`** escondido en pequeño (requiere hacer zoom).
4. **`QR02`** lleva en Google Drive al **meme del mono de peluche** (*"Yo viendo cómo escaneas un segundo QR sospechoso..."*) con la URL en texto pequeño hacia **`tonocotto96.github.io/Huerto-Del-Molino`**.

---

## 📦 Inventario Detallado de las 3 Páginas Web

### 1. `index.html` — Tienda *"El Huerto Del Molino"* (Paso 1)
* **Concepto:** Tienda agrícola ficticia con catálogo de **24 productos** (los 23 sabores reales de los helados de la Tita adaptados a frutas/verduras/raíces/leguminosas + **Níspero**, colocado en la posición **#20**).
* **Restricciones y UX:** Límite estricto de **1 artículo por canasta**. En móvil y tablet muestra una barra flotante inferior elevada con ícono, nombre/precio, botón rojo quitar y CTA **Comprar**. Cualquier producto distinto a `nispero` devuelve un **HTTP Error 503** genérico (sin pistas); al comprar `nispero`, muestra un modal de éxito (`¡Pago exitoso! ✅`) con el ícono animado del Grinch antes de redirigir a `reto_grinch.html`.
* **Pista oculta:** En el footer → **Privacy Policy** → Párrafo 3 (*"archivo histórico de recetas y sabores tradicionales"*), se abre un modal con zoom táctil (`2.2x`) y arrastre mostrando **`titahelados.jpg`**.
* **Texto actual bajo la foto de la Tita:**
  > *"La memoria a veces juega trucos: ¿seguro que recuerdas haber probado cada uno de estos?"*
* **Ofuscación:** El ID `nispero` está validado mediante firma numérica (`SECRET_KEY_SIGNATURE = [881, 847, 818, 826, 890, 978, 986]`) para evitar que se vea en texto plano al inspeccionar el código.
* **Archivos multimedia requeridos:** `titahelados.jpg` y la carpeta `Iconos-Grinch-Navidad/`.

---

### 2. `reto_grinch.html` — *"La Búsqueda del Regalo de Navidad del Grinch"* (Pasos 2 y 3)
* **Paso 2A (Acertijo del Parque de la Colina):**
  * Inicia con el botón **`Aceptar el desafío del Grinch`**; al tocarlo, despliega el verso apuntando al **columpio del parque de la colina** (*“Creíste que todo estaba en tu pantalla...”*) con máquina de escribir, autoscroll y revelación posterior de la caja de código.
* **Paso 2B (Físico — Columpio → Video `QR03`):**
  * Debajo del columpio encuentran **`QR03`**, que lleva a un video señalando el segundo punto físico (redondel o resbaladero del otro parque).
* **Paso 2C (Físico → Web):**
  * En ese segundo punto físico encuentran el código **`TACUAZINES2026`**. Al confirmarlo, el Paso 2 se colapsa en la barra `🎄 Acertijo completado` (`Ver` / `Ocultar`) y abre la sección independiente **`La Emboscada de la Guardiana`** (Paso 3).
* **Paso 3A (Discurso del Grinch + Compuerta de la Elfa Mágica):**
  * Discurso rimado con máquina de escribir, autoscroll y toque para acelerar (`finishGrinchTypingImmediately()`).
  * Envía a los jugadores de vuelta a **la cabaña** con **la guardiana paciente** y deja la clave del abrazo (*"un nudo suave que une dos ritmos distintos"*), seguido del botón **`Ya en la cabaña →`**.
  * Al tocar **`Ya en la cabaña →`**, aparece la compuerta **`🧝‍♀️ Permiso de la Elfa Mágica`** (estado `step3_gate` persistente ante `F5`), donde deben solicitarle la clave **`MAX`** a la persona designada como elfa mágica (validada por firma numérica `TITA_KEY_SIGNATURE`) para liberar el cuestionario.
* **Paso 3B (Cuestionario sobre La Tita — 13 preguntas completas en código):**
  * Selecciona **5 preguntas al azar** de un banco de **13 preguntas** reales sobre la historia de la Tita (incluyendo Iglesia San Francisco, Colegio Sagrado Corazón de Jesús, mamá Clara Elisa Cordón, papá Guillermo Efraín González, comadre Ana María Echeverría, orden de hermanos y exnovio Antonio García) y baraja las 4 opciones (`A, B, C, D`) cada vez.
  * **Persistencia anti-F5 (`localStorage`):** Guarda el progreso (`grinch_reto_progress` y `grinch_quiz_state`), incluyendo las 5 preguntas elegidas, índice actual, reto mental activo y tiempo restante del bloqueo de 30s.
  * **Castigo por fallar:** Lanza **1 de 10 Retos Mentales** sin repetición en la misma sesión:
    1. *#1 Constante Infinita:* Primeros 7 dígitos de $\pi$ (`3.141592`).
    2. *#2 Geometría Triangular:* Triángulo SVG con `48°` y `67°` → `65°`.
    3. *#3 Química del Grinch:* `H₂O + Co + Co` → `Agua de Coco`.
    4. *#4 Zonas Fantasma:* `<select>` con **Zona 1 a Zona 25** de Ciudad de Guatemala → válidas **`Zona 20`**, **`Zona 22`** o **`Zona 23`**.
    5. *#5 Ecuación:* `3X + 7 = 22` → `X = 5`.
    6. *#6 Polígonos:* Aristas de un dodecágono → `12`.
    7. *#7 Serie Alternante:* `2, 10, 4, 20, 6, 30, ___` → `8`.
    8. *#8 Pesadilla Geométrica:* SVG triángulos cruzados (`40°`, `40°`, `50°`) → ángulo exterior `X = 150°`.
    9. *#9 Exponente Infernal:* $3^{x^2 - 4} = 9$ → `±√6`.
    10. *#10 El Triángulo del Grinch:* SVG triángulo rectángulo (`130°` exterior arriba, `5x` exterior abajo) → `28`.
  * **Mecánicas extra en Retos Mentales:** Cada reto incluye botón **`💡 Ver pista`** (con trolleo del Grinch en el #10) y **reloj de bloqueo de 30 segundos** si fallan dentro del reto mental.
* **Paso 3C (Cierre):**
  * Al completar las 5 preguntas oculta la advertencia del Grinch y muestra *"¡Interrogatorio Superado!"* con el botón **`↑ Releer el mensaje del Grinch`**, que resalta el mensaje del abrazo.

---

### 3. `radio_grinch.html` — *"Radio Grinchera 95.7 FM"* (Paso 5)
* **Sintonía inicial y Puerta de entrada (Paso 5A):**
  * Inicia con un barrido FM animado que detecta encriptación, muestra la coordenada **`40.75634, -73.33431`** con botón **`Copiar`** y pide la **Clave de desencriptación**: **`CHAPINAENNUEVAYOL`**.
* **Reproductor FM (Paso 5B):**
  * Reproduce **`Audios/BurritoSabanero.mp3`** e inyecta las 3 pistas de audio reales (`pista1.m4a`, `pista2.m4a`, `pista3.m4a`) en los segundos **`5.0s`**, **`12.0s`** y **`20.0s`**, con opción de **invertir señal (reversa)**.
  * Menú discreto **`⋮`** con velocidades **`1.0x (Normal)`** y **`0.5x (Lento)`**.
  * **Desbloqueo de 3 LEDs y 3 Toques:** Al escuchar las 3 pistas en **`0.5x`**, se encienden los **3 LEDs** junto a `Radio Grinchera 95.7 FM`, y **10 segundos después** aparece abajo con animación suave (`animate-clue-reveal`): *“¿Sin salida? Golpea tres veces la señal.”*
  * Al dar **3 toques** en el encabezado de `Radio Grinchera 95.7 FM`, se abre el campo para ingresar **`TRINEOVERDE26`**.
* **Pantalla Final de Victoria:**
  * Muestra correo del organizador (`carloscotto@galileo.edu`) y asunto **`EL GRINCH NO PUDO CONMIGO 2026`** (ambos con botón `Copiar`) + requisito de selfie navideña.
* **Archivos multimedia requeridos:** `Audios/BurritoSabanero.mp3`, `Audios/pista1.m4a` (o `.mp3`), `Audios/pista2.m4a` (o `.mp3`) y `Audios/pista3.m4a` (o `.mp3`).

---

## 🧩 Paso 4: Tarjeta Física de La Tita (Listo para Imprimir)

Cuando abrazan a **la Tita** (Paso 3C), ella entrega esta tarjeta física cuyas coordenadas apuntan a **Mesa** (Arizona), **La Nevera** (Madrid) y **El Sofá** (Jutiapa) para encontrar las 3 piezas del rompecabezas **`QR04`** hacia `radio_grinch.html`:

> **🎄 TARJETA SECRETA DE LA TITA 🎄**  
> *“Gracias por ese abrazo. El Grinch dividió en tres pedazos el mapa hacia su guarida secreta y los escondió donde menos lo imaginas. Busca estas coordenadas en el mapa del mundo y descubre en qué rincones de la casa están las piezas:*  
> 📍 **33.41572, -111.83109**  
> 📍 **40.45355, -3.87233**  
> 📍 **14.20167, -89.79192**  
> *Cuando unas las tres piezas, escanea el código y sintoniza la frecuencia del Grinch.”*

---

## ✅ Lista de Pendientes Antes del Evento

1. **Definir clip de video del `QR03` (Paso 2B):**
   * Grabar/elegir el clip de video que se abre al escanear `QR03` debajo del columpio y definir si apunta al **redondel** o al **resbaladero** del otro parque (donde estará escondido el código **`TACUAZINES2026`**).
2. **Verificar correo destino en `radio_grinch.html` (Paso 5B):**
   * Ya configurado como `const ORGANIZER_EMAIL = "carloscotto@galileo.edu";`.
3. **Subir todos los archivos al repositorio `tonocotto96.github.io/Huerto-Del-Molino`:**
   * `index.html` + `Images/titahelados.jpg` + `Images/Iconos-Grinch-Navidad/`
   * `reto_grinch.html`
   * `radio_grinch.html` + `Audios/BurritoSabanero.mp3`, `Audios/pista1.m4a`, `Audios/pista2.m4a`, `Audios/pista3.m4a`
5. **Preparación física y logística del día del evento:**
   * **Paso 0:** Armar la caja debajo del árbol (`DE: ALGUIEN QUE NO LE GUSTA LA NAVIDAD` / `PARA: FAM JUAREZ`), pegar `QR01` debajo y verificar los enlaces en Drive de `pikachu.png` (`QR02`) y el meme del mono (`tonocotto96.github.io/Huerto-Del-Molino`).
   * **Paso 2:** Pegar `QR03` debajo del columpio del parque de la colina y esconder **`TACUAZINES2026`** en el segundo punto del parque.
   * **Paso 3 (Elfa Mágica):** Designar con anticipación a la persona que hará de **elfa mágica** en la cabaña para que entregue la clave **`MAX`** cuando los jugadores lleguen a liberar el interrogatorio.
   * **Paso 3C / 4:** Entregar a **la Tita** la tarjetita física con las 3 coordenadas, imprimir el **`QR04`** (apuntando a `tonocotto96.github.io/Huerto-Del-Molino/radio_grinch.html`), recortarlo en **3 piezas** y esconder una en **la mesa**, otra en **la nevera** y otra en **el sofá**.
   * **Paso 5A:** Coordinar con la persona en Nueva York (`40.75634, -73.33431`) para que cuando la llamen a desearle Feliz Navidad les dé la clave **`CHAPINAENNUEVAYOL`**.
6. **Prueba integral en celular (Android y iPhone):**
   * Probar toda la cadena desde `QR01` hasta el envío del correo ganador con selfie.