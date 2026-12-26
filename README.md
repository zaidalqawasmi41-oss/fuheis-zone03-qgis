# Fuheis — Zone 03 Eco-Adventure District (QGIS 3D Project)
**مشروع التخطيط الحضري — الفحيص، الأردن | الزون الثالث (Zone 03)**  
Coordinate Reference System: `EPSG:32636` (WGS 84 / UTM Zone 36N)

![Topographic Slope Heat Map (3 Categories)](Zone03_Slope_HeatMap_3Categories.png)

## كيفية فتح الملف (لك ولأصدقائك) / How to Open
1. حمّل ملف المشروع المتكامل **`Zone03_EcoAdventure_3D.qgz`** (ملف واحد مستقل يضم كل الطبقات والراسترات — لا يحتاج تحميل ملفات أخرى).
2. افتحه مباشرة في برنامج **QGIS 3.34+ / 3.44**.
3. لعرض المشروع **ثلاثي الأبعاد (3D)**:
   - من القائمة العلوية اختر: **`View → 3D Map Views → New 3D Map View`**.
   - *(اختياري)* لإبراز التضاريس أكثر: اضغط أيقونة الإعدادات ⚙️ ← `Terrain` ← غيّر `Vertical scale` إلى `1.6`.

## محتويات المشروع / Project Contents
- **3 Age-Based Trails (المسارات الثلاثة حسب الأعمار — 2D + 3D):**
  - 🟢 **Easy (سهل — 4–80+ سنة):** الأطفال، العائلات، كبار السن، وذوي الإعاقة (`3.5–4.0 m` عرض، ميل لطيف فوق ظهر القمة + حلقة حديقة الوادي).
  - 🟠 **Medium (متوسط — 13–55 سنة):** اليافعين والبالغين (`2.4–2.5 m` عرض، منعطفات كنتورية مدروسة تربط المطل بحديقة الوادي).
  - 🔴 **Hard (صعب — 18–45 سنة):** الشباب والمغامرين (`1.6–1.8 m` عرض، صعود جبلي على السفح الشمالي الغربي).
- **12 Seating & Lounges (`S01`–`S12`):** جلسات وقعدات مظللة مجسّمة 3D مرتبطة بكل مسار.
- **Valley Park (حديقة الوادي — 5.95 هكتار):** مروج عائلية، ملعب أطفال طبيعي، بركة حصاد مياه، أجنحة 3D، و342 شجرة 3D.
- **3-Category Topographic Slope Heat Map (`z3_slope_heat_3cat.tif`):**
  - Gentle (`0–15%`): `8.4%` (5.95 ha)
  - Moderate (`15–40%`): `28.0%` (19.97 ha)
  - Steep (`>40%`): `63.6%` (45.28 ha)
- **Full GIS Analysis & Context:** 5 m DEM, Hillshade, Suitability, TPI, Erosion, Viewshed (1 km), 10 m Contours, 21 Contour Benches, 8 Compact Facilities (237 m²), Solar Reserve, OSM, Cadastre 2025 (Zone 3), and adjacent Group 4 zones (Wadea & Mohammed).

## الملفات المرفقة / Files Included
| File | Description |
|---|---|
| `Zone03_EcoAdventure_3D.qgz` | Self-contained 2D + 3D QGIS project (open this directly!) |
| `Zone03_design.gpkg` | Editable vector design layers (trails, lounges, Valley Park, facilities, benches, 3D trees) |
| `Zone03_analysis.gpkg` | Editable GIS analysis layers (boundary, solar reserve, contours, constraints, drainage) |
| `z3_slope_heat_3cat.tif` | 5 m 3-category slope heat map GeoTIFF |
| `Zone03_Slope_HeatMap_3Categories.png` | High-resolution presentation map |
