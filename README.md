# 🗺️ City Route Planner

<p align="center">
  <strong>A C++ Console-Based City Navigation System</strong>
  <br><br>
  Model a city road network, manage locations and roads, and find optimal routes using fundamental data structures and graph algorithms.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-C++-blue?style=for-the-badge&logo=cplusplus" />
  <img src="https://img.shields.io/badge/Standard-C++98-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Build-Makefile-green?style=for-the-badge" />
</p>

---

## 📌 Overview

**City Route Planner** is a menu-driven C++ application that simulates a small, editable city road network.

It allows users to manage city locations and roads, calculate optimal routes, simulate traffic changes, and navigate between destinations using graph traversal and shortest-path algorithms.

The system demonstrates the practical implementation of fundamental data structures and algorithms **from scratch**, without relying on STL containers for the core data structures.

## ✨ Features

### 📍 Location Management
- Add, rename, delete, and display city locations.
- Maintain an editable collection of locations.

### 🛣️ Road Management
- Add, edit, and delete roads.
- Support both one-way and two-way roads.
- Close and reopen roads whenever needed.

### 🧭 Route Planning
- Find the **shortest-distance route** using Dijkstra's algorithm.
- Find the **fastest-time route** using Dijkstra's algorithm.
- Calculate routes through one required intermediate stop.
- Automatically account for closed roads during route searches.

### 🚦 Traffic Simulation
- Update road travel times to simulate traffic conditions.
- Apply traffic changes to subsequent route calculations.

### 🔍 Graph Traversal
- Use **Breadth-First Search (BFS)** to find reachable locations.
- Find routes requiring the fewest number of roads.

### ↩️ Undo System
- Undo the most recent road addition, removal, or update.
- Maintain operation history using a linked stack.

### 💾 File Management
- Save the current city map to a text file.
- Load previously saved maps.
- Includes `data/sample_map.txt` as a ready-to-use demonstration map.

---

## 🏗️ Data Structures & Algorithms

All core data structures are implemented **from scratch** as part of the project.

| Data Structure / Algorithm | Implementation | Purpose |
|:---|:---|:---|
| Graph (Linked Adjacency Lists) | `Graph.*`, `Road.*` | Represents the city road network |
| Indexed Binary Min-Heap | `MinHeap.*` | Efficient priority queue for Dijkstra |
| Linked Queue (Template) | `LinkedQueue.h` | Supports BFS traversal |
| Linked Stack (Template) | `LinkedStack.h` | Maintains undo history |
| Dijkstra's Algorithm | Routing modules | Finds shortest-distance and fastest-time routes |
| Breadth-First Search | Traversal modules | Finds reachable locations and minimum-road routes |

---

## ⚙️ Installation & Build

### Prerequisites

- A C++ compiler (`g++` recommended).
- C++98-compatible compiler support.
- GNU Make (optional).

**Compatible environments:**
- Windows (MinGW / Dev-C++)
- Linux
- macOS

### Build Using Make

Clone the repository:

```bash
git clone <repository-url>
cd <repository-folder>
```

Compile the project:

```bash
make app
```

For Windows with MinGW:

```bash
mingw32-make app
```

### Build Without Make

Alternatively, compile all source files directly:

```bash
g++ -std=c++98 src/*.cpp -o city_route_planner.exe
```

## ▶️ Running the Application

**Windows:**

```bash
city_route_planner.exe
```

**Linux / macOS:**

```bash
./city_route_planner.exe
```

---

## 🚀 Quick Demo

Follow these steps to explore the application's main functionality.

| Step | Action | Expected Result |
|:---:|:---|:---|
| 1 | Select `6 Files → 2 Load` | Load the sample city map |
| 2 | Enter `data/sample_map.txt` | Locations and roads are loaded |
| 3 | Select `3 Routing → 1` | Find the shortest route from Saddar (`0`) to Airport (`4`) |
| 4 | Select `3 Routing → 2` | Find the fastest route between the same locations |
| 5 | Select `2 Roads → 4 Close road` | Close road `0` and observe the route change |
| 6 | Select `5 Undo` | Reopen the previously closed road |

**Tip:** Compare the shortest-distance and fastest-time routes. They can differ because the route with the least distance is not necessarily the route with the least travel time.

---

## 📐 Measurement Units

| Measurement | Unit |
|:---|:---|
| Distance | Kilometers (km) |
| Travel Time | Minutes |

<sub>Note: Travel times are simulated. The application does not use GPS, real-time traffic feeds, or live navigation services.</sub>

---

## 👨‍💻 Contributors

- **Muhammad Zeeshan**  `25K-3068`
- **Muhammad Sheharyar Zafar**  `25K-3041`
- **Muhammad Muhib Ur Rehman Shaikh**  `25K-3065`

---

<p align="center">
  <strong>City Route Planner</strong>
  <br>
  Built with C++ | Powered by Graphs & Data Structures
  <br><br>
</p>
