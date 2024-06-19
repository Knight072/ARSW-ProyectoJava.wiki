# Thieves and police: The search for treasures

### Autor: Daniel Felipe Rojas Hernández

---

### Summary
"Thieves and Cops: The Treasure Hunt" is an online multiplayer game where one player assumes the role of a thief who must collect hidden treasures on a dynamic map, while the other players act as police officers who try to capture him or recover the treasures before . that the thief accumulates enough points to win. The game takes place in a changing environment that is updated periodically to maintain excitement and challenge.

---

### Description

#### Background
There are several games that mix elements of "cops and robbers" with item collecting and strategy, such as "Jail Break: Cops Vs Robbers", "Pixel's Unknown Battle Ground", and "Mad GunZ: Battle Royale". These games have proven popular due to their combination of strategy, action and teamwork, making them exciting and dynamic.

#### Problem to be Solved
The game addresses the need for dynamic and strategic multiplayer experiences where players can enjoy different roles in each match. Map changes are introduced in real time that affect strategy and keep players interested. Additionally, it allows all players to notice map changes at the same time.

#### Game Mechanics
- **Thief:** The player who assumes the role of thief must search and collect treasures scattered around the map to earn points. The thief wins if he accumulates enough points before being caught by the police.
- **Police:** Players who assume the role of police must try to capture the thief or recover the treasures to prevent the thief from accumulating points. Cops can only carry one treasure at a time and must take it back to their base before they can recover another treasure or attempt to capture the thief.
- **Dynamic Map:** The map changes periodically, redistributing treasures and providing new challenges for players.


#### Supporting Diagrams and Images

##### Map Imagen
![image](https://github.com/Knight072/ARSW-ProyectoJava/assets/116401447/20a307f8-d2c2-47c1-a2da-4acf53da5118)


##### Game Flow Diagram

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

### User Stories
---

#### User Story 1: Thief Selection
**As a player  
**I want** the system to randomly select who will be the thief at the start of the game  
**So** that the game is fair and everyone has the same opportunity to be the thief.

**Criteria of acceptance:**
- The system must randomly select a player as the thief at the beginning of each game.
- Other players must be notified of their role as police officers.
- The selection must be equitable and not favor any player.

#### User Story 2: Treasure Collection
**Like** thief  
**I want** to be able to collect treasures scattered around the map  
**To** earn points and get closer to victory.

**Criteria of acceptance:**
- Treasures should be scattered randomly on the map.
- Each treasure must give a defined amount of points to the thief.
- Accumulated points should be reflected in the thief's user interface.

#### User Story 3: Treasure Recovery (Police)
**Like** police  
**I want** to be able to recover the treasures scattered on the map  
**To** prevent the thief from accumulating points and get closer to victory.

**Criteria of acceptance:**
- Treasures should be scattered randomly on the map.
- Police officers must have the ability to recover treasures.
- Police officers can only carry one treasure at a time.
- The police must take the treasure to their base to recover another treasure or try to capture the thief.
- Treasure recovery must be notified to all players.
- Recovered treasures must be removed from the map and cannot be collected again by the thief.

#### User Story 4: Map Change
**As a player  
**I want** the map to change periodically  
**To** keep the game interesting and challenging.

**Criteria of acceptance:**
- The map should change automatically after a defined period (e.g. every 5 minutes).
- Treasures must be redistributed on the new map.
- The map change must be announced to all players with a visible notification.

#### User Story 5: Capture the Thief
**Like** police  
**I want** to be able to capture the thief  
**To** win the game and prevent the thief from accumulating enough points.

**Criteria of acceptance:**
- Police officers must have a clear mechanic to capture the thief (e.g. touching the thief).
- The capture must be notified to all players.
- The game must end if the thief is caught.

#### User Story 6: User Interface
**As a player  
**I want** a clear and functional user interface  
**To** understand my role, score and the state of the game.

**Criteria of acceptance:**
- The interface should clearly show whether the player is a thief or a police officer.
- Should show the thief's current score.
- Must include a timer for map change.
- You must notify important events such as the capture of the thief or the change of map.