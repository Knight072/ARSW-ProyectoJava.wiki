# Ladrones y Policías: La Búsqueda de Tesoros

### Autor: Daniel Felipe Rojas Hernández

---

### Resumen
"Ladrones y Policías: La Búsqueda de Tesoros" es un juego multijugador en línea donde un jugador asume el rol de un ladrón que debe recolectar tesoros ocultos en un mapa dinámico, mientras los demás jugadores actúan como policías que intentan capturarlo o recuperar los tesoros antes de que el ladrón acumule suficientes puntos para ganar. El juego se desarrolla en un entorno cambiante que se actualiza periódicamente para mantener la emoción y el desafío.

---

### Descripción

#### Antecedentes
Existen varios juegos que mezclan elementos de "policías y ladrones" con la recolección de objetos y la estrategia, como "Jail Break: Cops Vs Robbers", "Pixel’s Unknown Battle Ground", y "Mad GunZ: Battle Royale". Estos juegos han demostrado ser populares debido a su combinación de estrategia, acción y trabajo en equipo, lo que los hace emocionantes y dinámicos.

#### Problema que se Resuelve
El juego aborda la necesidad de experiencias multijugador dinámicas y estratégicas donde los jugadores puedan disfrutar de roles distintos en cada partida. A diferencia de muchos juegos estáticos, nuestro juego introduce cambios de mapa en tiempo real que afectan la estrategia y mantienen el interés de los jugadores. Además, permite que todos los jugadores perciban los cambios del mapa al mismo tiempo, fomentando una experiencia competitiva equilibrada.

#### Mecánicas del Juego
- **Ladrón:** El jugador que asume el rol de ladrón debe buscar y recolectar tesoros dispersos por el mapa para ganar puntos. El ladrón gana si acumula suficientes puntos antes de ser capturado por los policías.
- **Policías:** Los jugadores que asumen el rol de policías deben intentar capturar al ladrón o recuperar los tesoros para evitar que el ladrón acumule puntos. Los policías solo pueden llevar un tesoro a la vez y deben llevarlo de vuelta a su base antes de poder recuperar otro tesoro o intentar capturar al ladrón.
- **Mapa Dinámico:** El mapa cambia periódicamente, redistribuyendo los tesoros y proporcionando nuevos desafíos para los jugadores.


#### Diagramas e Imágenes de Apoyo

##### Imagen Mapa
![image](https://github.com/Knight072/ARSW-ProyectoJava/assets/116401447/20a307f8-d2c2-47c1-a2da-4acf53da5118)


##### Diagrama del Flujo del Juego
```plaintext
+---------------------+
| Inicio del Juego    |
+---------------------+
           |
           v
+---------------------+
| Selección del Ladrón|
+---------------------+
           |
           v
+---------------------+
|  Despliegue del Mapa|
+---------------------+
           |
           v
+---------------------+
|  Recolección de     |
|  Tesoros (Ladrón)   |
+---------------------+
           |
           v
+---------------------+
|  Búsqueda y Captura |
|  (Policías)         |
+---------------------+
           |
           v
+---------------------+
| Cambio de Mapa      |
+---------------------+
           |
           v
+---------------------+
| Condiciones de      |
| Victoria            |
+---------------------+
           |
           v
+---------------------+
| Fin del Juego       |
+---------------------+
```

### Historias de Usuario
---

#### Historia de Usuario 1: Selección del Ladrón
**Como** jugador  
**Quiero** que el sistema seleccione al azar quién será el ladrón al inicio del juego  
**Para** que el juego sea justo y todos tengan la misma oportunidad de ser el ladrón.

**Criterios de Aceptación:**
- El sistema debe seleccionar al azar a un jugador como el ladrón al inicio de cada partida.
- Los demás jugadores deben ser notificados de su rol como policías.
- La selección debe ser equitativa y no favorecer a ningún jugador.

#### Historia de Usuario 2: Recolección de Tesoros
**Como** ladrón  
**Quiero** poder recoger tesoros dispersos en el mapa  
**Para** ganar puntos y acercarme a la victoria.

**Criterios de Aceptación:**
- Los tesoros deben estar dispersos aleatoriamente en el mapa.
- Cada tesoro debe otorgar una cantidad definida de puntos al ladrón.
- Los puntos acumulados deben reflejarse en la interfaz de usuario del ladrón.

#### Historia de Usuario 3: Recuperación de Tesoros (Policías)
**Como** policía  
**Quiero** poder recuperar los tesoros dispersos en el mapa  
**Para** evitar que el ladrón acumule puntos y acercarme a la victoria.

**Criterios de Aceptación:**
- Los tesoros deben estar dispersos aleatoriamente en el mapa.
- Los policías deben tener la capacidad de recuperar los tesoros.
- Los policías solo pueden llevar un tesoro a la vez.
- Los policías deben llevar el tesoro a su base para poder recuperar otro tesoro o intentar capturar al ladrón.
- La recuperación de tesoros debe ser notificada a todos los jugadores.
- Los tesoros recuperados deben ser eliminados del mapa y no pueden ser recolectados nuevamente por el ladrón.

#### Historia de Usuario 4: Cambio de Mapa
**Como** jugador  
**Quiero** que el mapa cambie periódicamente  
**Para** mantener el juego interesante y desafiante.

**Criterios de Aceptación:**
- El mapa debe cambiar automáticamente después de un período definido (por ejemplo, cada 5 minutos).
- Los tesoros deben redistribuirse en el nuevo mapa.
- El cambio de mapa debe ser anunciado a todos los jugadores con una notificación visible.

#### Historia de Usuario 5: Captura del Ladrón
**Como** policía  
**Quiero** poder capturar al ladrón  
**Para** ganar el juego y evitar que el ladrón acumule suficientes puntos.

**Criterios de Aceptación:**
- Los policías deben tener una mecánica clara para capturar al ladrón (por ejemplo, tocar al ladrón).
- La captura debe ser notificada a todos los jugadores.
- El juego debe terminar si el ladrón es capturado.

#### Historia de Usuario 6: Interfaz de Usuario
**Como** jugador  
**Quiero** una interfaz de usuario clara y funcional  
**Para** entender mi rol, puntuación y el estado del juego.

**Criterios de Aceptación:**
- La interfaz debe mostrar claramente si el jugador es un ladrón o un policía.
- Debe mostrar la puntuación actual del ladrón.
- Debe incluir un temporizador para el cambio de mapa.
- Debe notificar eventos importantes como la captura del ladrón o el cambio de mapa.
