# 🎮 Bean Shooters with Photon PUN 2

A Multiplayer game crafted from the ground up using Unity and Photon PUN 2. This project showcases multiplayer networking features, including synchronized player actions, real-time gameplay mechanics, and dynamic game states. Designed to serve as both a learning resource and a robust foundation for creating multiplayer games, it demonstrates the seamless integration of networking systems with engaging gameplay elements. Whether you're looking to build a competitive shooter or a cooperative experience, this project provides all the essential components to get started.
---

## ✨ Features

### 🛠 Core Systems
- **Player Controller**: A basic yet functional controller for player movement and interactions.
- **Network Manager**: Handles connection to the Photon network, managing lobbies and rooms.
- **Game Manager**: 
  - Spawns players at random points.
  - Tracks and displays player entry and exit events in real time.
  - Now all players follow the **Master Client** (e.g., transitioning levels, leaving the room, etc.).

### 📋 UI Systems
- **Menu UI Manager**:
  - Allows players to set their names.
  - Facilitates room creation, joining, and player management.
  - Displays the list of available rooms in the current lobby.
- **Game UI Manager**:
  - Displays real-time gameplay events through a logging system (e.g., player spawn notifications, kill events).
  - Displays game timer, which indicates the time remaining until the game over.
  - Showing leaderboard on game over and then exiting room after some delay.
- **Deathmatch UI**:
  - Includes **room list UI** for selecting and joining available matches.
  - Shows **player list** within a room.
- **Player List & Ready System**:
  - Players in a room can see the **player list**.
  - A **fully synchronized** ready system ensures that the level loads when all players are ready.

### 🔫 Weapon Systems
- **Weapon Manager**:
  - Monitors player inputs for attacks and initiates firing of the primary weapon.
  - Synchronizes weapon behavior and damage across all players.
  - Includes a `Weapon` script that manages:
    - Damage values.
    - Fire rate.
    - Hit layers and effects.
  - Triggers shoot and hit particle effects visible to all players.
  - Notifies players about inflicted damage and updates stats accordingly.

### 📊 Leaderboard & Stats System
- **Leaderboard System**:
  - Shows real-time player rankings.
  - Highlights the current player in a different color.
  - Differentiates between positive and negative scores.
- **Player Stats**:
  - Tracks **Kills, Deaths, and Score** per player.
  - Displays stats in the **leaderboard**.

---

## 📸 Screenshots

![Home](https://static.wixstatic.com/media/27da3d_cf75db43ab5e4a578e061ae5eebdfe5a~mv2.png)
|:--:| 
| *Home* |

![Profile](https://static.wixstatic.com/media/27da3d_0311f839c3cc43c2903db5c0034d7644~mv2.png)
|:--:| 
| *Profile Management* |

![Deathmatch_EmptyRoomList](https://static.wixstatic.com/media/27da3d_ad4424667b054079a320b8834057a3ed~mv2.png)
|:--:| 
| *Deathmatch - When there is no available room. Click create to create room.* |

![Deathmatch_RoomList](https://static.wixstatic.com/media/27da3d_127ae79de5e14321bf04fb1698e0754a~mv2.png)
|:--:| 
| *Deathmatch - With available rooms. Full rooms or rooms where game has started are disabled.* |

![Deathmatch_CreateRoom](https://static.wixstatic.com/media/27da3d_c712064d7d5f4368a7fafac4732711c3~mv2.png)
|:--:| 
| *Deathmatch - Create room panel.* |

![Gameplayer_1](https://static.wixstatic.com/media/27da3d_903729633b7b4ee18f69a56b9fa703b3~mv2.png)
|:--:| 
| *Gameplayer scene 1* |

![Gameplayer_2](https://static.wixstatic.com/media/27da3d_9add61329991473eb9b7cb66a35b9a6c~mv2.png)
|:--:| 
| *Gameplayer scene 2* |

## 📋 Third-Party Assets
This project utilizes the following third-party assets:
- **Weapon Model**: A weapon model that is attached to the player. Available free at [Unity Asset Store](https://assetstore.unity.com/packages/3d/props/guns/low-poly-fps-weapons-lite-245929) 
- **Particles**: Using shoot particle to show at gun point and hit particle to show at hit point. Available free at [Unity Asset Store](https://assetstore.unity.com/packages/vfx/particles/cartoon-fx-remaster-free-109565)
