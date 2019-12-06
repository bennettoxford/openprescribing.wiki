The following measures cannot be shown on the analyse page:

* `cmpaperpt`: The denominator is "Listed patients aged 0-4", which is not available to the analyse page
* `ghost_generic_measure`: It's completely weird :ghost: Every practice and CCG homepage has a link to a GBG dashboard where included products can be reviewed similar to the analyse page
* `lpzomnibus`: It's impossible, given how it's currently implemented -- but would likely involve too many BNF code prefixes and would overload the analyse page. All 25 individual measures can be viewed on the analyse page
* `seven_day_prescribing`: It uses raw prescribing data, which is not available to the analyse page
* `silver`: The numerator covers 369 BNF codes, which can be simplified to 192 BNF code prefixes, and this overloads the analyse page (as in, I gave up waiting after several minutes without any graphs)
* `tamoxifen`: The denominator is "1000 female patients aged 35-74", which is not available to the analyse page