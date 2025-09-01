To accurately map a world like Toril, you need a **Coordinate Reference System (CRS)**. Ours are custom-built on the [planet's known dimensions](https://forgottenrealms.fandom.com/wiki/Toril) for maximum precision. We use two types: a **Geographic Coordinate System (GCS)** that treats the world like a globe (using degrees), and a **Projected Coordinate System (PCS)** that flattens the globe onto a map for your screen (using meters or feet).

### **1. The Map You See (Map Window CRS)**

The main map view in your QGIS project is displayed in a PCS using the **Patterson projection**. Why? Because a flat map (PCS) allows QGIS to maintain a consistent scale. This is critical for the map's "smart" styling to work correctly — ensuring that icons, labels, and symbols appear at the right size and don't disappear as you move around the map. This system uses the **FRIA Prime Meridian** as its technical baseline. This meridian is an internal reference point based on the prime meridian used in the original [Forgotten Realms Interactive Atlas](https://github.com/geospatial-grimoire/toril-gis/wiki/Data-Sources#forgotten-realms-interactive-atlas).

### **2. The Coordinates You Use (Displayed Coordinates CRS)**

The technical FRIA meridian mentioned above is arbitrary; it has no significance in the world's lore and just happened to be in the center of the original source maps. To provide meaningful coordinates for you to use, we created a separate, lore-friendly GCS. This system is based on the **Myth Drannor Prime Meridian**, which passes through the ancient elven city. This meridian was [mentioned by the setting's creator, Ed Greenwood](https://web.archive.org/web/20241122085143/http://candlekeep.com/forum/topic.asp?TOPIC_ID=13186&whichpage=33#299518), and serves as the official "Greenwich" of Toril, making the coordinates you see in the interface truly meaningful.

### **3. How The Data is Stored (Storage CRS)**

"Under the hood," all geospatial data in the project's GeoPackage file is stored in a GCS based on the technically convenient, but arbitrary, **FRIA Prime Meridian**. You don't interact with this system directly; it's the internal foundation that ensures everything aligns perfectly with the source material.

## **Summary**

You don't need to worry about these different systems, as the QGIS project file handles them automatically. Here’s a quick recap:

| System | Role | Prime Meridian | Why? |
| :--- | :--- | :--- | :--- |
| **Patterson PCS** | What you see on screen | FRIA | For a stable map scale & "smart" styling in QGIS. |
| **Myth Drannor GCS** | The coordinates you read | Myth Drannor | For lore-friendly coordinates that you can use. |
| **FRIA GCS** | How data is stored | FRIA | For technical alignment with the original source maps. |

To learn more about the technical details of Toril GIS's coordinate systems, please read our in-depth blog post: **[Crafting Coordinate Systems for Faerûn and Beyond](https://www.geospatial-grimoire.com/blog/2024/11/09/crafting-coordinate-systems-for-faerun-and-beyond.html)**.

For detailed examination and customization, the WKT-CRS definition files for all systems are available in the [Toril GIS repository on GitHub](https://github.com/geospatial-grimoire/toril-gis/tree/main/config/crs).