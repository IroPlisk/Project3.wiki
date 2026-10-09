The Calcinator is a functional block that can turn any item with EMC into an Alchemical Dust with a combustion source (any furnace fuel).

The dust output is determined by the item's EMC as follows (the values are representing included boundaries, not excluded):

1-63 => Ash\
64-2047 => Verdant Dust\
2048-8191 => Azure Dust\
8192-16383 => Minium Dust\
16384-32767 => Amaranthine Dust\
32768-... => Irridescent Dust\

It is to be noted that the Alchemical Dusts have the value of the lower bound of the item's EMC pool, so for example if an item of value 2047 is burned in the Calcinator, it will yield a Verdant Dust of EMC 64, so be wary about wasting potential EMC and remember to use as closest as the lower bound of EMC relative to the dust you need. (The dusts always have an EMC value equal to the lower bound of these aforementioned pools) 
