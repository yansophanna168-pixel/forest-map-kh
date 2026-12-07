# 🌲 FOREST MAP KH • Field GIS AI 2027

**FOREST MAP KH** គឺជាកម្មវិធីផែនទីវាល និងប្រព័ន្ធព័ត៌មានភូមិសាស្ត្រ (Field GIS Web App) ដែលរចនាឡើងសម្រាប់ការងារចុះវាល ល្បាតព្រៃឈើ កត់ត្រាទីតាំង និងគ្រប់គ្រងទិន្នន័យកូអរដោនេ **UTM Zone 48P** ដោយប្រើរចនាបថទាន់សម័យបែប **AI HUD & Glassmorphism 2027** មានភាពស្រដៀងគ្នាទៅនឹង **Avenza Maps**។

---

## 📍 ទីតាំងគោល (Base Location)
* **កូអរដោនេ UTM:** `48P 495742 1521988`
* **ប្រព័ន្ធកូអរដោនេ:** WGS 84 / UTM Zone 48N (EPSG:32648) & WGS84 Lat/Lng (EPSG:4326)
* **តំបន់ប្រតិបត្តិការ:** ព្រៃឡង់ • ខេត្តព្រះវិហារ • កម្ពុជា

---

## ✨ មុខងារសំខាន់ៗ (Key Features)
* **Live UTM & WGS84 Coordinate HUD:** បង្ហាញកូអរដោនេ `48P` និង Latitude/Longitude ផ្ទាល់នៅចំណុចកណ្តាលកាកបាទ (Crosshair) ព្រមទាំងអាចចុចចម្លងកូអរដោនេបានភ្លាមៗ។
* **Base Location Quick Fly:** ប៊ូតុងហោះត្រឡប់ទៅទីតាំងគោល `48P 495742 1521988` ដោយចុចតែមួយដង។
* **GPS & Patrol Track Recording:** កំណត់ទីតាំង GPS បច្ចុប្បន្ន និងកត់ត្រាផ្លូវធ្វើដំណើរ / ផ្លូវល្បាត។
* **Waypoints / បោះបង្គោល:** រក្សាទុកចំណុចទីតាំងសំខាន់ៗក្នុង Browser (`localStorage`) ងាយស្រួលហោះទៅមើល ឬលុបចេញវិញ។
* **Distance Measurement / វាស់ចម្ងាយ:** គូសវាស់ចម្ងាយពីចំណុចមួយទៅចំណុចមួយ គិតជា **ម៉ែត្រ (m)** និង **គីឡូម៉ែត្រ (km)**។
* **Map Layers & GeoJSON:** ប្តូររវាងផែនទីផ្កាយរណប (Satellite) ភូមិសាស្ត្រ (Topo) និងផែនទីផ្លូវ (Street) ព្រមទាំងអាចបញ្ចូល (Import) និងទាញយក (Export) ឯកសារ `.geojson`។
* **AI Coordinate Search:** បញ្ចូលលេខ Easting និង Northing ដើម្បីស្វែងរកទីតាំងលើផែនទីភ្លាមៗ។

---

## 📂 រចនាសម្ព័ន្ធឯកសារ (Project Structure)
```text
forest-map-kh/
├── index.html     # កម្មវិធីផែនទីសំខាន់ (UI, Map, UTM Conversion & Tools)
├── logo.png       # រូបភាព Logo ផ្លូវការរបស់ FOREST MAP KH
└── README.md      # ឯកសារណែនាំគម្រោង
