# FOREST MAP KH — Web App starter (iPhone)

## អ្វីដែលមានក្នុងកំណែដំបូង
- ផែនទីធម្មតា និងផ្កាយរណប (ត្រូវការ Internet សម្រាប់ tiles)
- ទទួលទីតាំង GPS
- បន្ថែម waypoint
- គូរពហុកោណ និងគណនាផ្ទៃដីប្រហែល
- រក្សាទុក waypoint/polygon ក្នុង localStorage លើ browser
- Import/Export GeoJSON
- PWA shell cache សម្រាប់បើក app shell ក្រោយបានចូលប្រើម្តង

## ការកំណត់ Offline — សូមអាន
កំណែ starter នេះ **មិនទាន់ទាញយក basemap tiles សម្រាប់ប្រើ Offline ទេ**។ វារក្សាទុក app shell និងទិន្នន័យដែលអ្នកបង្កើតក្នុងទូរស័ព្ទ។ ផែនទីផ្ទៃខាងក្រោយនៅតែត្រូវការ Internet។ ការប្រើ offline basemap ត្រូវបន្ថែម licensed tile provider / offline tile package និងការអនុញ្ញាតតាមលក្ខខណ្ឌរបស់អ្នកផ្តល់សេវា។ កុំ bulk-download ឬ cache tiles ប្រសិនបើអ្នកផ្តល់សេវាមិនអនុញ្ញាត។

## ដាក់ Online ដោយប្រើ iPhone
1. បើក Safari ហើយចូល https://github.com
2. បង្កើតគណនី ឬ Sign in។
3. ចុច New repository។ ដាក់ឈ្មោះ `forest-map-kh` ហើយជ្រើស Public (សម្រាប់ GitHub Pages ឥតគិតថ្លៃ)។
4. ចូល repository > Add file > Create new file។
5. បង្កើត `index.html` ហើយ paste មាតិកា `index.html` ពី ZIP នេះ។
6. ដូចគ្នា បង្កើត `manifest.webmanifest`, `sw.js`, `icon.svg` ហើយ paste មាតិកាតាមឯកសារនីមួយៗ។
7. ចូល Settings > Pages > Build and deployment > Deploy from a branch។
8. ជ្រើស Branch `main`, folder `/(root)` រួច Save។
9. រង់ចាំ GitHub បង្ហាញ URL របស់ Pages។ បើក URL នោះក្នុង Safari។
10. ចុច Share > Add to Home Screen > Add។

## ចំណាំ iPhone
- GPS ត្រូវការសិទ្ធិ Location និង HTTPS; GitHub Pages ផ្តល់ HTTPS។
- កុំលុប Safari website data ប្រសិនបើមានទិន្នន័យ local ដែលមិនទាន់ Export។
- កំណែនេះប្រើ Leaflet និង map tiles ពី OpenStreetMap/Esri។ ត្រូវគោរព attribution និងលក្ខខណ្ឌប្រើប្រាស់របស់ពួកគេ។
- ការគណនាផ្ទៃដីនេះជាការប៉ាន់ស្មាន មិនមែនជាការវាស់វែងផ្លូវការឬ cadastral survey។
- កុំប្រើទិន្នន័យនេះជាភស្តុតាងផ្លូវការដោយគ្មានការផ្ទៀងផ្ទាត់។
