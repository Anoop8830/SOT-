
# 🚀 Project README: \[Your Game Name] - The Rotational Grazing Solution

## 🌟 Project Summary

**SOT** is a short, narrative RPG Maker MV game that blends environmental science and resource management with traditional adventure gameplay. The core goal is to prove that **scientific data** and **teamwork** can reverse ecological damage caused by unsustainable farming practices.

The game uses real-world data concepts (like the **NDVI** index) as key items that must be synthesized to achieve a permanent, visually rewarding success in the game world.

***

## 💡 Core Story and Goal

The game begins by thrusting the Main Character (MC)—a scientist/engineer—into a failing livestock village. The issue isn't just drought, but widespread **soil compaction** and **water runoff** due to continuous, heavy grazing.

The MC's mission is to gather undeniable evidence to convince the village elders and successfully implement a **Rotational Grazing** (Paddock) system.

### The Mission Objective

| Phase | Goal | Visual Reward |
| :--- | :--- | :--- |
| **Data Collection** | Find all three hidden data packets in the swamp and forest. | Inventory check confirms key items are secured. |
| **Synthesis** | Pass the Robot NPC's final quiz to confirm understanding of the data-to-solution link. | Gatekeeper allows transfer to the Village Elder. |
| **Implementation** | Successfully transfer to the Village map after completing the mission. | The entire village map's tileset changes instantly from **barren, brown ground** to **lush, recovered green pasture**. |

***

## 🛰️ NASA-Inspired Mechanics (The "Key Items")

The mission relies on finding three pieces of data, which function as your game's "keys." These must all be present (the **AND** condition) to proceed.

| Data Packet | Scientific Role | Game Function |
| :--- | :--- | :--- |
| **NDVI Satellite Image** | Primary evidence of **vegetation loss** (where the grass is dead). | Found via a logic puzzle/clue to a "high point." |
| **Soil Sample Kit** | Physical proof of **ground compaction** (showing water can't sink in). | Found via a touch trigger on a uniquely hard patch of soil. |
| **Water Runoff Report** | Data quantifying the **rate of water loss** and erosion. | Found via a clue tracing the source of sediment flow. |

***

## 🛠️ Technical Achievements & RPG Maker MV Success

Our team focused on creating stable events and advanced logic using only standard RPG Maker MV functions, ensuring the project is clean and scalable.

* **Scripted AND Condition:** The crucial exit check is handled via a single, clean **JavaScript conditional branch** (bypassing complicated event nesting) to simultaneously verify the presence of both the NDVI Image and the Soil Sample Kit.
* **Two-Page Collection Events:** All item collection spots use a stable **Two-Page, Self Switch** structure (`Self Switch A`) to ensure each item is a one-time pick-up that never respawns or causes the game to lock.
* **Dynamic Visual Reward:** We successfully used a **Global Switch** (which is just a standard MV Switch that persists across all maps) to trigger an immediate **Tileset Change** on the Village map, rewarding the player with permanent visual proof of the Rotational Grazing solution.

***

## 🤝 Our Team & Contribution

This project is a testament to successful collaboration, even when merging files and assets from different machines.

* **ANOOP KRISHNA S:** DEVELOPER
* **ABHINAND A S:** DEVELOPER
* **ABHINAND M S:** DESIGN
* **ALPHIN BIJEESH:** INTEGRATION
* **GANESH KUMAR :** PPT
  
**Status:** PARTIAL IMPLEMENT
**Engine:** RPG Maker MV.
