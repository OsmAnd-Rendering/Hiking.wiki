##  Styling improvements over OsmAnd's Topo

## In short

What has changed:

- Trails and paths / track in a simplified way.
- Difficulty of trails
- Visibility of the trails
- Bridges
- Useful / interesting POIs during the hike are surrounded by a white circle to highlight them
- POIs useful when passing through a hamlets / village / town, are pre-activated and surrounded by a colored circle depending on the category
- Contour lines
- Color of land and water occupations
- Symbols of land use (Shader)
- Cols and mountain pass
- Information panels
- Towns / villages / hamlets
- Text size
- Natural reserves
- Ridge lines, gorges, corridors, valleys, mountain names
- Antennas, towers (buildings), wind turbines icons
- Opaque color for routes based on OSMC symbols

### We have added additional settings:

- "Hide" settings:
  - Symbols of nature reserves
  - Color of nature reserves
  - Visibility of the trails
  - POI pre-activated
  - Land use symbols

- Contour line settings
  - Additional density
  - Extra thickness

### We have disabled:
- the quality of the surfaces (Smoothness) 




## Details:

### "Hide" settings:
- "NR" symbols of nature reserves (shader nr2)
- Color of nature reserves
- Trail visibility (`trail_visibility = *`)
- Symbols of land use (shader)
- POI pre-activated

### POI pre-activated:
- [x] ** Violet **: food (mini-market, supermarket, butcher, bakery, etc.)
- [x] ** Orange **: leisure activities (restaurant, bar, café, etc.)
- [x] ** Blue **: utility (post office, police, parking)
- [x] ** Gray **: transport (bus station, train, cash machine / bank and cemetery)
- [x] ** Red **: health (doctor, hospital, vet, dentist, etc.)
- [x] ** Green **: pharmacy
- [x] ** Brown **: hygiene (public toilet and shower)
- [x] ** White **: during the hike (refuges, shelters, cabins, lodges, hotels, viewpoint, information panels, etc.)

### Land use :
- Color changed (wood, meadow, brush, pasture, etc.)
- Darker rocky area image (shader)
- Darker scree image (shader)
- Lighter building color
- Color of the surfaces of towns / villages / hamlets lighter
- Symbols (shader)

### Contour :
- Line thickness reduced when zoomed 11-12-13
- Corrected color for light brown
- Color added (orange and black)
- Additional “H” adjustment for density (IGN France type)
- Additional "H" adjustment for the thickness (type IGN France)
- Removal of unnecessary small lines

### Text:
- Larger and thinner brown text as well as a slightly opaque white halo for mountains, ridges and corridors
- Bigger and thinner green text as well as a slightly opaque white halo for valleys and gorges
- Text size of villages, hamlets, localities adapted according to the zoom
- Text size of summits, passes, mountain pass adapted according to the zoom
- Text size of the contour lines adapted according to the zoom
- Text of the scree
- Text of the main, secondary, tertiary roads smaller and adapted according to the zoom
- Text bus / train stops from a certain zoom

### Icon:
- Tower
- Radio antenna
- Wind turbine
- Electric transformer
- Picnic table
- Car park
- POI (colors depending on the category)

### Itinerary :
- Opaque color for routes based on OSMC symbols

## Display order according to zoom:
- **Zoom 7** - 100 km
  - Regions
- **Zoom 10** - 10 km
  - Villages
- **Zoom 11** - 5 km
  - Main peaks icon
- **Zoom 12** - 2 km
  - Very thin marked trails (footpath / track / tertiary road)
  - Hamlets / localities
  - Icon summit, pass and mountain_pass + Altitude
  - Text valleys and ridges
- **Zoom 13** - 1 km
  - Trails (footpath / track / tertiary road), view of hamlets / localities
  - visibility of the trails
  - difficulty of the trails
  - Text level curve of 100 m on the curve
  - Shelters / shelters icon
  - Text + summit altitudes
- **Zoom 14** - 500 m
  - Text of refuges
  - Land use icons
  - Text level curve 100 and 50 m horizontally
  - Wind icon
  - Text of the scree
- **Zoom 15** - 200 m
  - Text level curve 100 and 50 m horizontally
  - Text of mountain_pass + altitude
  - Icon of mini markets, bar / restaurant, etc.
  - Land use icon
- **Zoom 16** - 200 m
  - Text contour line 100, 50, 20 and 10 m on the curve in bold
  - Bigger wind icon
  - Corridor text (mountain)
  - Text of sources
  - Altitudes information panels
  - Icons surrounded by a white circle for POIs spotting / interesting during the hike (ex: ruins, caves, mines, antennas, etc.)
- **Zoom 17** - 100 m
  - Contour line in solid line (better visibility in rocky areas)
  - Pass text + altitude
  - Text of information panels + altitudes
- **Zoom 18** - 50 m
  - Thicker contour lines
  - Realistic electricity pylons icon
  - Text bus / train stop
  - Disabling the visibility of the trails (only the difficulty is visible T2 / T3 / T4 / T5 / T6)
- **Zoom 19** - 20 m
  - Activation of certain texts in towns / villages / hamlets



## Legend

## Sentiers, chemins, pistes agricoles et forestières type IGN

### Sentier (`highway=path`) :
| Légende             | Apparence                                                                   |
|---------------------|-----------------------------------------------------------------------------|
| **Normal**<br>- Traits noirs plus large<br>- Forme allongé<br>- Adouci  | ![](https://github.com/OsmAnd-Rendering/Hiking/blob/main/legende/jpg/Adoucit.jpg)     |
| **Accès « non ou privé »**<br>- Traits rouge-marron                    | ![](https://github.com/OsmAnd-Rendering/Hiking/blob/main/legende/jpg/path-access.jpg) |


## Difficulté et visibilité des sentiers :
Ces deux paramètres se combinent jusqu’à un certain zoom. Au zoom 18 (50 m) la visibilité est désactivée, il ne reste plus que la difficulté qui est affichée.

### Couleur selon la difficulté « Échelle CAS » (`sac_scale=*`) :
- T1 noir discontinu
- T2 rose discontinu
- T3 rose continu
- T4 violet discontinu
- T5 violet continu
- T6 violet pointillé allongé

### Visibilité du sentier (`trail_visibility=*`) :
- Mauvais (`bad`) : pointillé
- Horrible (`horrible`) : pointillés plus espacés
- Non (`no`) : pointillé très espacés

![](https://github.com/OsmAnd-Rendering/Hiking/blob/main/legende/jpg/Légende-FR.jpg)

## Chemin/Chemin agricole/piste forestière (`highway=track`) :
### Grades 1 et 2 (`tracktype=grade1`/`grade2`)
| Légende                                                                                                         | Apparence                       |
|-----------------------------------------------------------------------------------------------------------------|:-------------------------------:|
| **Normal**<br>- Trait blanc plein avec traitillé noir sur les côtés | ![](https://github.com/OsmAnd-Rendering/Hiking/blob/main/legende/jpg/tracktype-1-2.jpg)                                              |
| **Accès « non ou privé »** (`acces=private`/`no`)<br>- Traits rouge-marron | ![](https://github.com/OsmAnd-Rendering/Hiking/blob/main/legende/jpg/track-1-2-access.jpg)                                           |

### Grades 3, 4 et 5 (`tracktype=grade3`/`grade4`/`grade5`)
| Légende                                                                                                         | Apparence                       |
|-----------------------------------------------------------------------------------------------------------------|:-------------------------------:|
| **Normal**<br>- Trait noir plein | ![](https://github.com/OsmAnd-Rendering/Hiking/blob/main/legende/jpg/tracktype-3-4-5.jpg)                                                                                      |
| **Accès « non ou privé »** (`acces=private`/`no`)<br>- Trait blanc plein avec trait rouge discontinu sur les côtés | ![](https://github.com/OsmAnd-Rendering/Hiking/blob/main/legende/jpg/track-3-4-5-access.jpg) |









## Download and Install 

---

## Download rendering
Applicable on PC, Android and iOS.

- Download the file by right clicking or long pressing on [this link](https://raw.githubusercontent.com/OsmAnd-Rendering/Hiking/main/Hiking.render.xml)
    - Download link target.<br><br>

---

## Install Render
<table>
    <head>
    <tr>
        <th>Android</th>
        <th>iOS</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td width="50%"><li> Using a file manager, <code>move the downloaded xml file</code> into the folder:<br><code>Android/data/ net.osmand.plus/files/rendering</code><br><li> <code>Close the Osmand application</code> with the android square button<br><li> Open OsmAnd, then in the left side menu, select <code>Map settings</code><br><li> Scroll down to <code>Map style</code><br> <li> Select <code>Hiking</code>, your new rendering.<br><li> Done! 🎉</td>
        <td><li> Open your download, then choose <code>Open with OsmAnd</code>. Your style has been imported!<br><li> Open OsmAnd, then in the left side menu, select on <code>Map settings</code><br><li> Go down to <code>Map style</code><br><li> Select <code>Hiking</code>, your new rendering.<br><li> Done! 🎉</td>
    </tr>
    <tbody>
</table>
<br>

---