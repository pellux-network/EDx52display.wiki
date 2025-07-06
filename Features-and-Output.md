# Features & Output

EDx52display shows three pages of information on your X52 Pro MFD, most of which is sourced from your journal files and EDSM.net.

## Key Features

- **Live cargo hold view** – Track your cargo in real time, especially useful while mining.
- **System scan value** – Know the value of scanning and mapping the system without checking the system map.
- **Surface gravity display** – See the gravity of the planet you're about to land on to avoid accidents.

## Pages Overview

### Page 1: Destination

- Adapts based on your current target.
- If an in-system destination is selected, displays the "System Target" page with celestial body info (e.g., gravity).
- If the target is another system, shows the "FSD Target" page with system name, scoopability, and other details on the next jump in your route.

### Page 2: Current System / Planet

- Context-sensitive: shows system info when in open space, or planet info (name, gravity, materials) when near a planet.

<p align="center">
    <table>
        <tr>
            <td align="center" width="50%">
                <img src="./assets/diagrams/nextjumpdiagram.png" alt="Next Jump Screen Diagram" width="90%"><br>
                <sub>Next Jump Screen Diagram</sub>
            </td>
            <td align="center" width="50%">
                <img src="./assets/diagrams/currentsystemdiagram.png" alt="System Screen Diagram" width="90%"><br>
                <sub>System Screen Diagram</sub>
            </td>
        </tr>
    </table>
</p>

### Page 3: Cargo

- Displays current cargo hold occupancy and a detailed list of items and quantities.

<p align="center">
  <img src="./assets/diagrams/cargodiagram.png" alt="Cargo Screen Diagram">
</p>

## Buttons & Navigation

- **Left wheel:** Scroll between pages.
- **Right wheel:** Scroll a page up and down.
- **Press right wheel:** Refresh data from EDSM (useful after scanning/uploading with ED Market Connector).

The display caches EDSM values to avoid API rate limits; manual refresh updates with new data.

---
