# ML-B3 Rev3 — variantes independientes

- `ML-B3_Rev3_NoButton.zip`: copia de referencia con el firmware y la PCB original Rev3.
- `ML-B3_Rev3_Button.zip`: candidata independiente con mando local S1 y propuesta de control de PWR_ENA.

Cada ZIP contiene su proyecto KiCad, firmware, BOM, CPL, Gerbers e informes. El workflow de GitHub descomprime el proyecto seleccionado y compila el firmware para ESP32-S3-WROOM-1-N8R8.

La variante con botón compila y su DRC marca 0 errores. El ERC conserva 16 errores. No se ha grabado ni probado la placa en banco o en scooter; no se declara funcional ni se libera para fabricación hasta esas pruebas físicas. La BOM señala un conflicto de SKU/MPN en C14/C16/C21. No se autoriza ninguna sustitución ni fabricación.
