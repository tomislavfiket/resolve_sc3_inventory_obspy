Simple python code to remedy problems with SC3 inventories when using them in the Obspy.

Usage:

python check_inventory.py --in SC3.xml --out Obspy.xml   


Quick check if it worked:
list_inventory.py --inventory path_to_inventory.xml

if no errors anymore, glad that it helped!


Popravak SeisComP (SC3ML) inventara za korištenje u ObsPyju.

## Opis

`check_inventory.py` osigurava da svaka stanica ima brojčane lat/lon/elevation; `list_inventory.py` ispisuje stanice i kanale.

## Upute

- `python source/check_inventory.py --in SC3.xml --out Obspy.xml`.
- Provjera: `python source/list_inventory.py --inventory Obspy.xml`.

## Napomene

- Dodaj LICENSE i ispravi BibTeX ključ u `source/README`.
