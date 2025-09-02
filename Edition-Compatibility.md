The lore of the Forgotten Realms has evolved across its rich history in different D&D editions. This page explains the methodology Toril GIS uses to effectively synthesize information from all canonical sources. It details how data from various eras is integrated to create a single, cohesive, and comprehensive cartographic resource for the setting.

## The 2nd Edition Baseline

Our approach is anchored in the **2nd Edition Advanced Dungeons & Dragons** era. This period produced the most comprehensive global cartography for the setting, most notably the [Forgotten Realms Interactive Atlas](https://github.com/geospatial-grimoire/toril-gis/wiki/Data-Sources#primary-surface-reference) (FRIA), which serves as the project's foundational reference. This baseline provides a stable and globally consistent world map upon which all other details are built.

## Integrating Other Editions

While the foundation is from 2nd Edition, the goal is to create a resource that is useful for all eras of play. Here is how content from other editions is handled:

-   **3rd Edition:** The geography of the 3rd Edition era is largely compatible with the 2nd Edition baseline. Materials from this period, such as the detailed cartography in the **Underdark** sourcebook, are used to enrich and add detail to the foundational map. Minor geographical adjustments are sometimes made to align these more detailed regional maps with the global FRIA framework.

-   **4th Edition (Spellplague):** The cataclysmic Spellplague drastically and temporarily altered the geography of Toril. To maintain a cohesive and historically consistent map, Toril GIS **does not depict the post-Spellplague geography** of the 4th Edition era. Instead, we treat the 2e/3e and 5e eras as a continuous cartographic history.

-   **5th Edition (Post-Sundering):** The events of the Sundering largely restored Toril's geography to its pre-Spellplague state, making 5th Edition source material highly compatible with our 2nd Edition baseline. New locations, cities, and points of interest introduced in 5th Edition adventures and sourcebooks are added directly to the map, enriching the world with the latest canonical information.

## **Guiding Principles**

In summary, our methodology for edition compatibility follows these core principles:

-   **Foundation:** The **2nd Edition** geography (primarily from FRIA) serves as the definitive baseline for the world.
-   **Enrichment over Replacement:** Content from other compatible editions (mainly **3e and 5e**) is used to **add detail** and **enrich** the baseline, not to overwrite it.
-   **Cohesion:** Major geographical changes from the **4th Edition** Spellplague era are excluded to maintain a single, coherent world map.
-   **Transparency:** The `source` attribute for every map feature clearly indicates the specific publication and edition it was derived from.