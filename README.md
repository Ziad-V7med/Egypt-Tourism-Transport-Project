
# Egypt Transport & Tourism Map 🗺️


<p align="center"> <img src="https://img.shields.io/badge/GIS-QGIS-589632?style=for-the-badge&logo=qgis&logoColor=white" alt="QGIS" /> <img src="https://img.shields.io/badge/Version%20Control-Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" /> <img src="https://img.shields.io/badge/Hosted%20On-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /> <img src="https://img.shields.io/badge/Data%20Format-Shapefile-2E86C1?style=for-the-badge" alt="Shapefile" /> <img src="https://img.shields.io/badge/Encoding-UTF--8-8E44AD?style=for-the-badge" alt="UTF-8" /> <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Completed" /> </p> <p align="center"> A collaborative <b>QGIS</b> geospatial mapping project showcasing Egypt's key tourism landmarks, road networks, and designated areas (reserves, tourist zones, and industrial zones). Managed with <b>Git & GitHub</b> using feature branches for team collaboration. </p>


## 📂 Project Structure

```text
Egypt-Transport-Tourism-Project/
├── Layers/
│   ├── Areas/                     # Polygon layer shapefiles (.shp, .shx, .dbf, .prj, .cpg)
│   ├── Landmarks/                 # Point layer shapefiles
│   └── Roads/                     # Line layer shapefiles
├── Outputs/
│   ├── Egypt Map.jpg              # Final map preview
│   ├── Labeling.jpg               # Map with configured labels
│   ├── Lines.jpg                  # Roads (Line) layer preview
│   ├── Line_Attributes_Table.jpg  # Roads attribute table & selection
│   ├── Points.jpg                 # Landmarks (Point) layer preview
│   ├── Point_Attributes_Table.jpg # Landmarks attribute table & selection
│   ├── Polygon.jpg                # Areas (Polygon) layer preview
│   └── Polygon_Attributes_Table.jpg # Areas attribute table & selection
├── Egypt_Transport_Tourism_Map.qgs # Main QGIS project file
├── .gitignore
└── README.md
```



## Key Features Implemented
- **Vector Data Modeling:** Complete GIS layers covering **Points** (`Landmarks`), **Lines** (`Roads`), and **Polygons** (`Areas`).
- **Symbology:** Custom visual styling and categorized symbology across the basemap and vector layers.
- **Labeling:** Configured clear labels for map readability.
- **Attribute Tables & Selection:** Structured attribute data (`UTF-8` encoded) with attribute selection screenshots.
- **Git Branching Workflow:** Isolated team contributions via branches (`Landmarks-Layer`, `Areas-Layer`, `Symbology`) merged cleanly into `main`.



## 👥 Team Members & Contributions

| Name | Role  |
| :--- | :--- |
| **Ziad Ahmed** | Repository Setup, Basemap Integration, Selection Outputs |
| **Karim Mohamed Shaker** | Symbology & Layer Styling |
| **Abdelrahman** | Polygon Layer (`Areas`) |
| **Ziad Mahmoud** | Point Layer (`Landmarks`) |
| **Ali Mohamed** | Line Layer (`Roads`) |
| **Salma Adel** | Map Labeling |
| **Youssef Mostafa** | Map Layout Preparation, Output Exports & Technical Testing |



## 🚀 How to Open the Project Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Ziad-V7med/Egypt-Tourism-Transport-Project.git
   ```
2. **Navigate to the project folder:**
   ```bash
   cd Egypt-Transport-Tourism-Project
   ```
3. **Open in QGIS:**
   Launch **QGIS** and open **`Egypt_Transport_Tourism_Map.qgs`** from the root directory. All vector layers are referenced using relative paths inside the `Layers/` folder.
   
---

<p align="center"> <img src="https://img.shields.io/badge/Made%20With-QGIS%20%26%20Git-blue?style=flat-square" alt="Made with QGIS and Git" /> </p>
