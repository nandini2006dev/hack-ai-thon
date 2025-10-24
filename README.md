# 🗺️ SNIST Interactive University Map

An enhanced, interactive university map for SNIST (Sreenidhi Institute of Science and Technology) built with **Leaflet** and **OpenStreetMap**. This project provides students, staff, and visitors with a seamless way to navigate the campus, find specific rooms, and get turn-by-turn directions from their current location.

## ✨ Key Features

* **Real-time Directions:** Get walking directions from your current geolocation (or the Main Gate as a fallback) to any campus location using the `Leaflet Routing Machine` and **OSRM**.
* **Location Search:** Easily find classrooms, labs, offices (e.g., `2103`, `ATM`, `Library`) via a smart search bar with **datalist suggestions**.
* **Current Location Tracking:** A dedicated button (`<i class="fas fa-crosshairs"></i> Location`) to quickly locate and center the map on the user's current position.
* **Simulated Chatbot:** A fixed-position chatbot assistant to answer common campus queries and guide users to key facilities.
* **Mobile Responsive:** Layout and search features are optimized for small screens (mobiles).
* **Voice Navigation:** Utilizes the Web Speech API to provide audio feedback for search results and location updates.

---

## 🚀 Getting Started

This is a single-page HTML application and requires no build steps or server-side dependencies.

### Prerequisites

You need a web browser that supports:
* HTML5, CSS3, JavaScript
* The **Geolocation API** (for 'Current Location' features)
* The **Web Speech API** (for voice navigation)

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/YourUsername/snist-campus-map.git](https://github.com/YourUsername/snist-campus-map.git)
    cd snist-campus-map
    ```
2.  **Open the File:**
    Simply open the `index.html` file in your preferred web browser.

> 💡 **Note on Geolocation:** The browser will typically ask for permission to access your location when the map first loads. Ensure you grant permission for the 'Current Location' and routing features to work best.

---

## 🛠️ Technology Stack

| Library/Service | Purpose |
| :--- | :--- |
| **HTML5 / CSS3** | Structure and SNIST-branded styling. |
| **JavaScript** | Core logic, user interaction, and data handling. |
| **Leaflet.js** | The leading open-source library for interactive maps. |
| **Leaflet Routing Machine** | Provides turn-by-turn routing functionality. |
| **OpenStreetMap (OSM)** | Provides the base map tiles. |
| **OSRM (via API)** | The routing engine used to calculate optimal paths. |
| **Font Awesome** | Icons for the Location/Chatbot buttons. |

---

## ⚙️ Project Structure

The entire application logic is contained within a single `index.html` file, structured as follows:

1.  **`<head>`:** Includes meta-tags, external CSS for Leaflet/Routing Machine/Font Awesome, and custom styling.
2.  **`<body>`:** Contains the main UI elements:
    * `#searchBar`: Search input and utility buttons (`Search`, `Location`, `Campus View`).
    * `#map`: The main map container.
    * `#chatbot-container`: The floating chatbot UI.
3.  **`<script>`:** Includes external JavaScript libraries (Leaflet/Routing Machine) and the core application logic:
    * **Geographic Data:** `CAMPUS_CENTER_...`, `locations`, and `rooms` data objects.
    * **Map Control Functions:** `getLocationAndInitMap()`, `updateUserLocation()`, `resetMapView()`, and `findRoom()`.
    * **Chatbot Functions:** `toggleChatbot()`, `sendMessage()`, and `getBotResponse()`.

---

## 🖋️ Customization

### 1. Update Campus Locations

To update or add new searchable locations, modify the `rooms` object within the `<script>` tag:

```javascript
const rooms = {
    // Key: Search term
    "New Room 1205": {
        // Coords: [Latitude, Longitude]
        coords: [17.447000, 78.663100], 
        // Info: Displayed in the marker's popup
        info: "New Block - 2nd Floor - Classroom 1205" 
    },
    // ... other rooms
};
