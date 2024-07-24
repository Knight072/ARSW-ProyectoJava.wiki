# Thieves and police: The Treasure Hunt

### Autor: Daniel Felipe Rojas Hernández

---

### Summary
"Thieves and Cops: The Treasure Hunt" is an online multiplayer game where one player assumes the role of a thief who must collect hidden treasures on a dynamic map, while the other players act as police officers who try to capture him or recover the treasures before the thief accumulates enough points to win. The game takes place in a changing environment that is updated periodically to maintain excitement and challenge.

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

##### Map Image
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

## User Stories

### User Story 1: Thief Selection
**As** a player  
**I want** the system to randomly select who will be the thief at the start of the game  
**So that** the game is fair and everyone has the same opportunity to be the thief.

**Acceptance Criteria:**
- The system must randomly select one player as the thief at the beginning of each game.
- All other players must be automatically assigned as police officers.
- Each player must receive a clear notification of their assigned role (thief or police).
- The selection process must be demonstrably random, with equal probability for each player.
- The selection process must occur within 5 seconds of all players joining the game.

### User Story 2: Treasure Generation
**As** a game administrator  
**I want** treasures to be randomly generated on the map  
**So that** each game provides a unique challenge for players.

**Acceptance Criteria:**
- At least 10 treasures must be randomly scattered across the map at the start of each game.
- Treasures must be of different types (e.g., Gold, Silver, Bronze) with varying point values.
- Each treasure must have a clearly visible and distinct icon on the map.
- Treasures must not be placed in unreachable areas of the map.

### User Story 3: Thief Treasure Collection
**As** a thief  
**I want** to be able to collect treasures I encounter  
**So that** I can earn points and progress towards victory.

**Acceptance Criteria:**
- When the thief's character touches a treasure, it should be automatically collected.
- Each collected treasure must award the thief a specific number of points based on its type.
- The thief's current score must be immediately updated and displayed on their user interface.
- A sound effect and visual indicator must play when a treasure is collected.

### User Story 4: Police Treasure Recovery
**As** a police officer  
**I want** to be able to recover treasures from the map  
**So that** I can prevent the thief from accumulating points.

**Acceptance Criteria:**
- Police officers must be able to pick up treasures by moving their character over them.
- Police officers can only carry one treasure at a time.
- The carried treasure must be visually indicated on the police officer's character.
- The police officer's movement speed should be reduced by 20% while carrying a treasure.

### User Story 5: Police Base Functionality
**As** a police officer  
**I want** to be able to secure recovered treasures at the police base  
**So that** they are permanently removed from the thief's reach.

**Acceptance Criteria:**
- A designated "police base" must be clearly visible on the map.
- To secure a treasure, the police officer must return it to the police base.
- Once a treasure is secured at the police base, it disappears from the map.
- All players must receive a notification when a treasure is secured by the police.

### User Story 6: Periodic Map Change
**As** a player  
**I want** the map to change periodically  
**So that** the game remains interesting and challenging throughout the session.

**Acceptance Criteria:**
- The map must automatically change every 5 minutes during gameplay.
- A 30-second countdown timer must be displayed to all players before the map change occurs.
- The new map must be randomly selected from a pool of at least 5 different map layouts.

### User Story 7: Map Change Effects
**As** a player  
**I want** the game state to reset appropriately when the map changes  
**So that** the game remains fair and exciting.

**Acceptance Criteria:**
- All existing treasures must be removed and new treasures must be randomly distributed on the new map.
- Player positions must be reset to designated starting points on the new map.
- A brief (3-second) transition animation must play during the map change.
- The game timer must pause during the map change process.

### User Story 8: Thief Capture Mechanic
**As** a police officer  
**I want** to be able to initiate a capture attempt on the thief  
**So that** I can try to end the game victoriously.

**Acceptance Criteria:**
- A police officer must be able to initiate a capture by overlapping with the thief's character.
- A capture attempt must trigger a 3-second "capture countdown" visible to all players.
- The thief can escape the capture attempt by moving away from the police officer before the countdown ends.

### User Story 9: Successful Capture
**As** a player  
**I want** the game to end appropriately when the thief is captured  
**So that** there is a clear resolution to the game.

**Acceptance Criteria:**
- If the capture countdown completes without the thief escaping, the capture is successful.
- A clear "Capture" animation and sound effect must play upon successful capture.
- All players must be immediately notified of a successful capture via a prominent message.
- The game must end immediately upon a successful capture, displaying the final scores.
- Statistics for the game (duration, points scored, treasures collected) must be shown on the end game screen.

### User Story 10: Player HUD
**As** a player  
**I want** a clear heads-up display (HUD)  
**So that** I can easily track important game information.

**Acceptance Criteria:**
- The interface must clearly display the player's current role (Thief or Police) at all times.
- For the thief, the current score must be prominently displayed and update in real-time.
- A countdown timer for the next map change must be visible to all players.
- The number of treasures remaining on the map must be displayed.
- For police officers, the interface must show whether they are currently carrying a treasure.

### User Story 11: Game Notifications
**As** a player  
**I want** to receive clear notifications about important game events  
**So that** I can stay informed about the game's progress.

**Acceptance Criteria:**
- Important events (treasure collection, police recovery, capture attempts) must trigger visible notifications for all players.
- Notifications should be prominently displayed but not obstruct gameplay.
- Notifications should automatically disappear after a short period.

### User Story 12: In-Game Communication
**As** a police officer  
**I want** to be able to communicate with other police officers  
**So that** we can coordinate our efforts to catch the thief.

**Acceptance Criteria:**
- A chat system must be available for communication between police officers.
- The thief should not be able to see or access the police chat.
- The chat interface should be easily accessible but not interfere with gameplay.

### User Story 13: Game Settings
**As** a player  
**I want** access to basic game settings  
**So that** I can adjust my game experience.

**Acceptance Criteria:**
- The game must have clear options for adjusting audio settings.
- There should be an option to leave the game at any time.
- Settings should be accessible from a pause menu that doesn't disrupt ongoing gameplay.

### User Story 14: Cross-Platform Compatibility
**As** a player  
**I want** to be able to play the game on different devices  
**So that** I can enjoy the game regardless of my available hardware.

**Acceptance Criteria:**
- The interface must be responsive and functional on both desktop and mobile devices.
- Game controls should adapt appropriately for touch screen devices.
- The game should maintain consistent performance across different platforms.