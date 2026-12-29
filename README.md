# Vennsa & Zaraya (Millennium Dawn Submod)

A Hearts of Iron IV submod for **Millennium Dawn: A Modern Day Mod** adding the **Republic of Vennsa (`VNS`)** in the North Pacific and the **Sultanate of Zaraya (`ZRY`)** in the Central Indian Ocean to the 2000 start date (`v2.0.0`).

## Requirements
- **Hearts of Iron IV** `1.19.*`
- **Millennium Dawn: A Modern Day Mod** (Workshop ID `2777392649`, v2.0.3+)

## Highlights (`v2.0.0`)
- **The Sultanate of Zaraya (`ZRY`) - Full Ground-Up Nation & Map (`v2.0.0`):**
  - **Accurate Gondwanan Microcontinent & Tropical Climate Map (`10` States `1267..1276`, `51` Provinces `16631..16681`, `22` VPs, SR `224`):** Placed accurately in the Central Indian Ocean southeast of the Maldives/Diego Garcia and south of Sri Lanka (~`240,000 km^2`) with organic warped borders, warm Sri Lanka/Sumatra tropical terrain palette, softened Gondwanan peak normals, tight VP city footprints, bright coral Northern Atolls, straits, railways, native landmarks, and top-8 Country Select card alongside `VNS`.
  - **Grounded 2000 Start, 55-Ship Fleet & Authentic Hardware:** 2000 macroeconomic snapshot (`$37.68k` GDP/c, `$650B` ZSFF, `17%` flat CIT, `pluralist` secular Sultanate), `55` active warships in `ZRY_2000_naval_mtg.txt` (*RZS Al-Fateh* Mod `CVA-01`, `2` *Samudra* LPDs, `10` Flight I/II DDGs, `14` *Gondwana* FFGs, `6` *Monsoon-II* Corvettes, `6` *Coral* MCMVs, `8` *Atoll* OPVs, `8` *Al-Bahr* AIP subs) plus `CV-1 RZS Zaraya` actively building on the Southern Bastion slipway, Tornado F.3Z/GR.4Z, Typhoon Z-1, Monsoon Prototype, Nimrod MR.2Z, Challenger 2Z, Warrior Z, Patria AMV-Z, AS-90Z, bilateral 1789 UK production licenses, and `39` authentic equipment GFX sprites (`ZRY_equipment_icons.gfx`).
  - **5 Completely Unique Zaraya Mechanics:**
    1. **Zaraya Sovereign Future Fund (ZSFF) & Clean Budget Rule Interactive GUI (`ZRY_zsff.gui`):** Live 51-frame wealth & defensive bond buffer gauges + `4` interactive buttons (*Deposit LNG*, *Hedge Bonds*, *3.0% Draw Cap*, *Emergency Breach Draw*).
    2. **Two-Tier OFAC Sanctions Firewall & Sanctuary Roadstead:** `ZRY_ofac_pressure` meter with ticking US compliance audit crisis (`ZRY_crisis_ofac_audit`) and `5` clearing/compliance decisions.
    3. **1947 Northern Atolls Flashpoint vs. India (`RAJ`):** `ZRY_atolls_tension` meter with ticking naval standoff crisis (`ZRY_crisis_atolls_standoff`) and deterrence/detente decisions.
    4. **Equatorial Spaceport, Abyssal Observatory & Granite Vaults:** `7` strategic decisions for GEO satellite launches, Artemis Hub, seabed acoustic sonar net, Narrows Robotics XLUUVs, Tidal-Reef Breakwaters, and subterranean reserves.
    5. **Hybrid Nordic-Welfare vs. Neoliberal Market BoP + Dynamic Modifiers:** Custom `95x71` emblems, `6` BoP decisions, `3` evolving national dynamic modifiers, and `7` provincial state modifiers.
  - **Massive Bespoke Focus Tree (`197` Unique-Icon Focuses) & Living-World Events (`42` Country + `12` Global News):** Five bespoke branches covering the 1884 Charter, 2000-2023 elections (MCB / Heartland Labor / Technocratic Reform + 3 alt-history paths: *Royal Prerogative*, *Indian Ocean Maritime Hegemon*, *People's Maritime Republic*), ZSFF & all 10 provinces, the 1973 CVA-01 to 2026 Two-Carrier LEU Nuclear Mandate & Unified All-SSN + XLUUV fleet, Zero-F-35 Two-Ring RZAF (*Monsoon* family + *GCAP/Tempest* + *Carrier-CCAs*), Clinical Neutrality, 1789 UK Nexus, Northern Atolls, Equatorial Spaceport, and bilateral **Vennsa-Zaraya** Indo-Pacific clearing accords.
  - **10 Defense Prime MIOs, 28 Characters, ZDMI Intelligence Agency & 5 AI Plans:** *Southern Bastion Dockyard, Al-Bahr, Kharif, Narrows Robotics, BAE Systems Zaraya, Rolls-Royce Zaraya, Raj Ordnance Group, AZRA, Zaraya Aero-Dynamics, ZSH*; `6` admirals, `6` generals, `10` advisors, `6` scientists, `12` two-gen leaders, custom 2-frame ZDMI Orca/Compass agency emblem + `4` LaR covert ops, `4` unit leader traits, `2` command abilities, `10` loading tips, and `5` Game Rule AI paths.
- **Vennsa Map Polish, Country Select Feature, Regional Cities & Realistic State Modifiers (`v1.7.0`):**
  - **Seamless Native-MD 3D Landmarks & Zero Building Overlap:** Removed clashing bright white-blue skyscraper props and the untextured custom JPC mesh; kept one dark-brick **Kalon One** spire, rescaled **Lady Vennsa** (`0.16`) on Kalon headland, replaced JPC with MD's native dark-textured `building_naval_headquarters` (`scale = 0.38`) on Harper Island, ran a non-overlapping dry-land placement solver across all 15 mainland states (avoiding rivers, rails, and Southwall), and tucked secondary clutter props below terrain on Harper Island while preserving 100% of building counts and stats. Southwall (`27` segments) and Mount Tenku remain untouched.
  - **Country Select Screen Feature:** Promoted `VNS` directly into the top 8 featured Country Select cards (`#2` right beside Japan in `common/bookmarks/blitzkrieg.txt`).
  - **22 Grounded Regional Mainland Cities (`29` Total VPs):** Added `1-2` regional cities per mainland/Tenku state (*San Mateo, Carlisle, Barrow, San Ignacio, Alto Verde, Kaneshiro, Winchester, Andover, Estella, Tudela, Ipswich, Lowestoft, Astorga, Ponferrada, Coventry, Stamford, San Marcos, La Palma, Allentown, Salinas, Cape Henry, Kurobe*).
  - **Geographically Accurate State Energy Modifiers:** Restricted `hydroelectric_infrastructure_in_state` strictly to the `5` mountain/river states (`Piedemonte, Lehigh, Leon, Fosse, Navarre`, preserving `14.3 GW` total) and `geothermal_infrastructure_in_state` strictly to the `3` volcanic/ridge states (`Tenku, Piedemonte, Leon`, preserving `0.38 GW` total), removing nonsensical dams from flat coastal/plain provinces.
- **Interactive Parliament, Blockade Crisis, Covert Ops, Landmarks & Leaders (`v1.6.0`):**
  - **Interactive 200-Seat National Assembly GUI:** Added 51-frame color-coded proportional seat bars for all 6 parties (`SDL`, `NAP`, `DUP`, `PRA`, `VFP`, `PDF`), `3` clickable parliamentary floor buttons (*Whip Floor*, *Committee Deal*, *Confidence Vote*), and automatic **Article 72 No-Confidence / Snap Election** crisis mission & event (`vns_events.79`) if majority falls under `101` or confidence under `35%`.
  - **75-Day Strategic Grain Reserve Blockade Mechanic:** Ticking wartime blockade mission (`VNS_crisis_grain_blockade`), `4` mitigation decisions (silos, Hampshire harvest surge, allied convoy escorts, nuclear-powered vertical greenhouses), and `2` crisis events (`vns_events.80..81`).
  - **Big-6+1 Metro & ACEN High-Speed Rail Development:** Dedicated regional development tab (`9` decisions + custom ACEN banner) upgrading all `7` Big-6+1 city state modifiers to Tier 2 (`_v2`) plus Northern Loop & Southern Trans-Montane ACEN HSR corridors.
  - **2000-2024 Decommissioning Chains, 2022 Ukraine Aid & Global News:** `6` military lifecycle events (`vns_events.82..87`) covering `MiG-29A`, `Oberon`, `Super-Knox`, `Newport`, `F-4E`/`F-10V`, and transferring mothballed `MiG-29A` + `BTR-80M` reserves to Ukraine in 2022, plus `8` new global news events (`vns_news.9..16`, `16` total).
  - **VSIS Covert Operations, Unit Leader Traits & Command Abilities:** `4` custom `La Resistance` covert operations (`LaR_VNS_operations.txt` + custom `85x85`/`48x48` icons), `4` custom Vennsan unit leader traits (`VNS_traits.txt` assigned to generals/admirals), and `2` custom command abilities (*Southwall Bastion Protocol* & *JPC Combined Air-Sea Strike*).
  - **Visible 3D Map Landmarks & Grounded Vennsan Leaders:** Placed **Kalon One** (`545m` spire), **Lady Vennsa** harbor monument, and a custom static 3D `.mesh` **Joint Point Command (JPC)** complex on Harper Island (`1266`); replaced all `(TBD)` party leaders with `12` grounded two-generation Vennsan leaders, custom biographies, and verified generic portraits.
- **Live Error.log Bugfix, Realism & UX Polish (`v1.5.1`):**
  - **Zero `error.log` Ship Variant Errors:** Fixed all 15 naval `create_equipment_variant` blocks (14 in `VNS - Vennsa.txt` + 1 in `VNS.txt`) so `icon = "..."` sits outside `modules = { ... }`, eliminating all 29 live HOI4 `error.log` errors.
  - **GSPA & Crisis Trigger Fixes:** Moved `is_gspa_member = yes` from `allowed` to `visible` on `VNS_gspa_joint_maritime_ex` so it properly unlocks once GSPA is founded; gated all 4 crisis missions with `allowed = { original_tag = VNS }`; removed duplicate Core-17 startup opinions in `VNS_on_actions.txt`.
  - **Economic Realism & Clean Tooltips:** Aligned 2000 starting debt (`$376B`) and corporate tax rate (`23%`) to lore; wrapped all `134` dynamic modifier variable changes in `60` clean localized tooltips; synced the 200-seat National Assembly across all 2000-2025 election focuses, alt-history takeovers, and 2015-2021 coalition crisis events.
- **Expanded Tree, National Assembly GUI & Polish (`v1.5.0`):**
  - **Expanded Focus Tree (`322` Focuses, `322` Unique Icons, `75` Custom Vennsa Icons):** Added `+12` full-route alt-history focuses (`+4` each for `PRA`, `PDF`, and `VFP`) plus a `5`-focus **GSPA Alliance Sub-Branch** (`Frontline Core Charter`, `Twelve-Partner Dialogue Network`, `GSPA Intelligence Fusion Command`, `Combined Indo-Pacific Fleet Doctrine`, `Counterweight of Free Democracies`), preserving strict `|dx| >= 2` spacing.
  - **200-Seat National Assembly Scripted GUI:** Live 6-party seat tracker (`SDL`, `NAP`, `DUP`, `PRA`, `VFP`, `PDF`), coalition majority (`101/200`), cabinet confidence percentage, and `4` constitutional parliamentary decisions.
  - **Loading Tips & Bookmark Polish:** `12` custom Vennsa lore loading tips (`LOADING_TIP_286..297`) and updated `2000` bookmark showcase focuses.
- **Defense Industry, Characters, Intelligence & AI (`v1.4.0`):**
  - **Custom MIO Signature Traits:** Bespoke `add_trait` upgrades for all 12 defense primes (`AIS`, `VED`, `H&R`, `Keelworks`, `Northrop Grumman Vennsa`, `Halcyon`, `SIRA`, `KEG`, `Monterey Systems`, `Vorpal`, `Cognis-Caelum`, `Stratos`).
  - **Full Equipment Localisation:** `206` Vennsan equipment & short-name entries (`F-10V`, `F-15VA`, `F-21A/C/EF-21`, `F-29C`, `T-98`, `E-99A/E-7A/E-100`, `C-12/KC-30E`, `AH-20`, `CH-17B/CH-101A`, `T-1/T-1A2 Sentinel`, `LAV-6`, etc.).
  - **Expanded Cabinet & Scientists:** `10` Vennsan political/cabinet advisors, `8` custom VNS advisor traits (`RBV Governor`, `DATA Director`, `ICAC Commissioner`, `VEMC Chair`, etc.), and `6` HOI4 `1.19` Special Project Scientists across Nuclear, Naval, Air, and Land specializations.
  - **VSIS Intelligence Agency & SCOC Space/Missiles:** Custom 2-frame `233x119` VSIS Peregrine Falcon emblem, `sp_space_program`/`sp_missile_project` unlocks, and an `8`-decision SCOC/NSD/ONA/missile tab (`Lanza-NG`, `SCM-1 Vendaval`, `MSM-92 Thresher`, `HGM-29 Great White`).
  - **AI Strategy, Naval Templates & Game Rules:** Pre-game lobby AI path selector (`01_VNS_game_rules.txt`), `VNS.txt` AI doctrine, `4` AI strategy plans, and custom Carrier Strike / ASW / Submarine / Amphibious fleet templates.
- **Flagship Mechanics (`v1.3.0`):**
  - **Balance of Power:** *Civic Republic vs. The New Consortium (VSC & PMEC)* with custom `95x71` emblems and `6` interactive BoP decisions.
  - **Evolving Dynamic Modifiers:** `The Vennsan Armed Forces`, `The Pacific Maritime Economy`, and `Southwall and Sovereign Grid`, dynamically upgraded across `50` flagship focuses (`73` modifier increments and `14` BoP shifts).
  - **Big 6+1 City State Modifiers:** Unique Day-1 state modifiers on Kalon, Fairmont (Lehigh), New Providence (Fosse), Santa Clara (Los Laureles), Monterey (Blackstone), Yorktown (South Cape), and Port Veridia / JPC (Nelson).
  - **Timed Crisis Missions & Living-World Events:** `4` ticking crisis missions (`Super-Typhoon Southwall Surge`, `2008 Global Financial Contagion`, `2015-2022 Parliamentary Coalition Crisis`, `2020 Pandemic Supply-Chain Crunch`), `7` bespoke opinion modifiers (`VS Alexandria`, `INTERFET`, `Battle of Elysia`, `KF-21/KSS-III`, `French Naval Pact`, `RAMSI`, `Open-Door Heritage`), and `79` total country events (`vns_events.0..78`).
- **Map & Geography:** 16 Vennsan states (`1251..1266`) including Harper Island, 95 land provinces, 3 rivers, Strategic Region 223, 6 high-speed rail lines, 7 supply nodes, `landmark_tenku`, and the 27-segment Southwall static coastal defense line.
- **Economy, Tech & OOB:** Balanced 2000 starting economy, 293-tech tree (`0` orphans), 43-ship starting naval OOB, BBA/non-BBA/NSB/non-NSB air and ground OOBs, 12 MIO defense companies, 18 characters, and exact MD equipment/air/naval sprites (`CDG` `Pacifica`, `Suffren`-inspired `Kalon`, `KSS-III` `Sovereign`, `KF-21` / `F-21`).
- **Focus Tree:** 305 focuses (`305` unique icons, `58` custom Vennsa-badged `100x88` DDS icons, strict `|dx| >= 2` spacing) covering 2000 to 2030 election cycles for `NAP`, `SDL`, and `DUP`, plus 5 multi-stage starting debuff ladders.
- **Global Strategic Partnership Accord (GSPA):** Native MD `1.19` faction template (`faction_template_gspa`) with custom 2-frame emblem (`233x119` + `32x32` miniature), custom manifest and deterrence goal, **GSPA Command** decision tab (`10` decisions), core member invitations (`PHI`, `GEO`, `UKR`), `12`-partner + EU non-member charter network, and intelligence-sharing/joint-command spirits.
- **World Integration:** G7 to G8 localisation override, 11 international forum spirits (starting + unlockable, plus native `arctic_observer_status`), 11 outgoing + 7 incoming Influence entries, Arms Exports tab (`10` decisions), 5 overseas basing decisions, extended Positive/Hostile bilateral diplomacy, `57` country events (`vns_events.0..56`, including the 2014 ENRC scandal and S-300PMU-1 lifecycle), and `8` worldwide `news_event` headlines (`vns_news.1..8`).

## Installation
1. Clone this repository into your HOI4 `mod` folder as `vennsa_md`:
   ```powershell
   git clone https://github.com/XpExtra123/Hoi4-mod.git "$env:USERPROFILE\Documents\Paradox Interactive\Hearts of Iron IV\mod\vennsa_md"
   ```
   *(If OneDrive redirects your Documents folder, use `OneDrive\Documents\Paradox Interactive\Hearts of Iron IV\mod\vennsa_md`.)*
2. Create `vennsa_md.mod` alongside the `vennsa_md` folder in `Hearts of Iron IV\mod\` with:
   ```text
   version="2.0.0"
   tags={
   	"Map"
   	"Alternative History"
   	"Gameplay"
   	"Military"
   }
   name="Vennsa (Millennium Dawn Submod)"
   dependencies={
   	"Millennium Dawn: A Modern Day Mod"
   }
   supported_version="1.19.*"
   path="<FULL_PATH_TO>/Hearts of Iron IV/mod/vennsa_md"
   ```
3. Enable both **Millennium Dawn: A Modern Day Mod** and **Vennsa (Millennium Dawn Submod)** in the Paradox Launcher playset.

## Notes
- Patched copies of select Millennium Dawn files (map assets, `USA.txt`, `War on Terror.txt`, `waronterror.txt`, `MD_Country_Groups_Triggers.txt`, `blitzkrieg.txt`, `colors.txt`, and `00_MD_politicsview_scripted_localisation.txt`) are included for compatibility; full credit for base Millennium Dawn content belongs to the Millennium Dawn development team.
- Party leader portraits currently remain placeholder (`leader_unknown.dds`) pending custom portraits.
