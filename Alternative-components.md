Some components can be swapped for more cheaper parts and still have a fully working PCB controlling board for epdiy.
This page will serve a table that has some technical details to update this components before fabrication in a secure way making sure it uses the same footprint.


| Part name     | Default LCSC ID | Replacement ID  | Comments |
| ------------- |:----------------| :-------------- | :--------|
| TPS651851RSLR | C139292 | C702311 | Only if your panel size <= 9" |
| XF2M-3315-1A**| C231420 | C597986 | Omron connector is better quality than Hirose replacement |

** IMPORTANT: XF2M-3315-1A replacement C597986 uses a slightly different footprint. It has to be updated in KiCad PCB before sending fabrication files to production.