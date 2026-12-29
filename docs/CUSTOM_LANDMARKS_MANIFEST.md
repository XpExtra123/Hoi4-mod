# Vennsa & Zaraya Custom 3D Landmarks Manifest

Reference record of every custom 3D landmark mesh, texture set, entity registration, map placement, and dynamic unlock file in the `vennsa_md` submod.

---

## Republic of Vennsa (`VNS`) Landmarks

### Asset & Script Files (Vennsa)
- **3D Meshes & Textures (`gfx/models/buildings/vns_landmarks/`):**
  - **EDA Tower (Yorktown, 185 m, 2000 start):**
    - `gfx/models/buildings/vns_landmarks/vns_eda_tower.mesh` (`654 tris`, `PdxMeshAdvancedSnow`)
    - `gfx/models/buildings/vns_landmarks/vns_eda_tower_diffuse.dds` (`512x512` RGBA mipmapped)
    - `gfx/models/buildings/vns_landmarks/vns_eda_tower_normal.dds` (`512x512` RGBA mipmapped)
    - `gfx/models/buildings/vns_landmarks/vns_eda_tower_specular.dds` (`512x512` RGBA mipmapped)
  - **Kalon One + Kalon 4 (Kalon City, 545 m, Post-2000 / 2015 unlock):**
    - `gfx/models/buildings/vns_landmarks/vns_kalon_one.mesh` (`612 tris`, `PdxMeshAdvancedSnow`)
    - `gfx/models/buildings/vns_landmarks/vns_kalon_one_diffuse.dds` (`512x512` RGBA mipmapped)
    - `gfx/models/buildings/vns_landmarks/vns_kalon_one_normal.dds` (`512x512` RGBA mipmapped)
    - `gfx/models/buildings/vns_landmarks/vns_kalon_one_specular.dds` (`512x512` RGBA mipmapped)
  - **Carabali Memorial Statue (Santa Clara, 2000 start):**
    - `gfx/models/buildings/vns_landmarks/vns_carabali_memorial.mesh` (`1,368 tris`, `PdxMeshAdvancedSnow`)
    - `gfx/models/buildings/vns_landmarks/vns_carabali_memorial_diffuse.dds` (`512x512` RGBA mipmapped)
    - `gfx/models/buildings/vns_landmarks/vns_carabali_memorial_normal.dds` (`512x512` RGBA mipmapped)
    - `gfx/models/buildings/vns_landmarks/vns_carabali_memorial_specular.dds` (`512x512` RGBA mipmapped)
- **Existing Custom Vennsa Seawall (`gfx/models/buildings/vns_southwall/` — untouched):**
  - `gfx/models/buildings/vns_southwall/vns_southwall_segment.mesh` (+ diffuse/normal/specular `.dds`)
- **Mesh & Entity Definitions:**
  - `gfx/entities/VNS_landmarks.gfx` (declares `vns_eda_tower_mesh`, `vns_kalon_one_mesh`, `vns_carabali_memorial_mesh`)
  - `gfx/entities/VNS_southwall.gfx` (declares `vns_southwall_mesh`)
  - `gfx/entities/VNS_landmarks.asset` (entities: `vns_eda_tower_entity`, `vns_carabali_memorial_entity`, `building_landmark_kalon_one`, `building_landmark_tenku`, `vns_southwall_segment_entity`, `vns_jpc_hq_entity`)
- **Dynamic Building, Decision, Event & Localisation (Kalon One 2015 Unlock):**
  - `common/buildings/VNS_landmarks.txt` (`landmark_tenku`, `landmark_kalon_one`)
  - `common/decisions/VNS_landmark_decisions.txt` (`VNS_dec_inaugurate_kalon_one` inside `VNS_economic_decisions`, available from `2014.1.1`)
  - `events/VNS_landmark_events.txt` (`vns_landmark.1` inauguration event)
  - `localisation/english/vns_custom_landmarks_l_english.yml` (UTF-8 BOM)

### Vennsa Map Placement Table
| Landmark | Entity / Building | Province (State) | Map Pos `(x, y, z)` | Scale | Availability |
|---|---|---|---|---|---|
| **EDA Tower** | `vns_eda_tower_entity` (`ambient_object.txt`) | Yorktown `16622` (`1264`) | `(5550.0, 9.8, 1146.0)` | `0.80` | 2000 Start |
| **Carabali Memorial Statue** | `vns_carabali_memorial_entity` (`ambient_object.txt`) | Santa Clara `16596` (`1261`) | `(5524.0, 10.5, 1189.0)` | `0.76` | 2000 Start |
| **Kalon One (+ Kalon 4)** | `landmark_kalon_one` / `building_landmark_kalon_one` (`buildings.txt` `landmark_spawn`) | Kalon City `16536` (`1251`) | `(5589.0, 10.1, 1233.0)` | `0.78` | Post-2000 (2015 Decision/Event; replaces old Empire State stand-in) |
| **Southwall (27 segments)** | `vns_southwall_segment_entity` (`ambient_object.txt`) | South Coast (`1254..1264`) | 27 coastal segments | `1.00` | 2000 Start (untouched) |
| **Mount Tenku** | `landmark_tenku` / `building_landmark_tenku` | Harper Island (`1265`) | `(5051.0, 11.5, 1031.0)` | `0.032` | 2000 Start (untouched) |
| **JPC Naval HQ** | `vns_jpc_hq_entity` (`ambient_object.txt`) | Harper Island (`1265`) | `(5053.0, 9.9, 1026.0)` | `0.38` | 2000 Start (untouched) |

---

## Sultanate of Zaraya (`ZRY`) Landmarks

### Asset & Script Files (Zaraya)
- **3D Meshes & Textures (`gfx/models/buildings/zry_landmarks/`):**
  - **Samiya Supertall (441 m, 2000 start — replaces MD Milad Tower stand-in):**
    - `gfx/models/buildings/zry_landmarks/zry_samiya_supertall.mesh` (`676 tris`, `PdxMeshAdvanced`)
    - `gfx/models/buildings/zry_landmarks/zry_samiya_supertall_{diffuse,normal,specular}.dds`
  - **Monument of the Warrior Mother & Three Daughters (Narrows, 2000 start):**
    - `gfx/models/buildings/zry_landmarks/zry_warrior_mother.mesh` (`2,400 tris`, `PdxMeshAdvanced`)
    - `gfx/models/buildings/zry_landmarks/zry_warrior_mother_{diffuse,normal,specular}.dds`
  - **Equatorial Spaceport Launch Complex (Mirpur Spaceport, 2000 start — replaces US Space Shuttle stand-in):**
    - `gfx/models/buildings/zry_landmarks/zry_equatorial_spaceport.mesh` (`1,652 tris`, `PdxMeshAdvanced`)
    - `gfx/models/buildings/zry_landmarks/zry_equatorial_spaceport_launch.mesh` (liftoff + exhaust plume + `exhaust_loc` particle locator)
    - `gfx/models/buildings/zry_landmarks/zry_equatorial_spaceport_{diffuse,normal,specular}.dds`
- **Mesh, Entity & Building Definitions:**
  - `gfx/entities/ZRY_landmarks.gfx`
  - `gfx/entities/ZRY_landmarks.asset`
  - `common/buildings/ZRY_spaceport_building.txt` (`landmark_zry_spaceport`, `landmark_zry_spaceport_launch`)
  - Launch swaps triggered by `common/decisions/ZRY_space_abyss_decisions.txt` and `common/decisions/VNS_ZRY_bilateral_decisions.txt`

### Zaraya Map Placement Table
| Landmark | Entity / Building | Province (State) | Map Pos `(x, y, z)` | Scale | Availability |
|---|---|---|---|---|---|
| **Samiya Supertall** | `zry_minar_samiya_entity` (`ambient_object.txt`) | Samiya `16631` (`1267`) | `(4083.0, 10.0, 553.0)` | `0.78` | 2000 Start (replaces Milad stand-in) |
| **Warrior Mother & Three Daughters** | `zry_warrior_mother_entity` (`ambient_object.txt`) | Samiya Ridge `16632` (`1267`) | `(4077.0, 9.9, 548.0)` | `0.68` | 2000 Start |
| **Equatorial Spaceport Complex** | `landmark_zry_spaceport` / `_launch` (`buildings.txt` `landmark_spawn`) | Mirpur Spaceport `16654` (`1271`) | `(4078.0, 9.8, 509.0)` | `0.80` | 2000 Start + Launch Liftoff (replaces US Shuttle stand-in) |
