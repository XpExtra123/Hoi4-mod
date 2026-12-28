# Vennsa (Millennium Dawn Submod)

A Hearts of Iron IV submod for **Millennium Dawn: A Modern Day Mod** adding the **Republic of Vennsa (`VNS`)** to the 2000 start date (`v1.2.0`).

## Requirements
- **Hearts of Iron IV** `1.19.*`
- **Millennium Dawn: A Modern Day Mod** (Workshop ID `2777392649`, v2.0.3+)

## Highlights (`v1.2.0`)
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
   version="1.2.0"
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
