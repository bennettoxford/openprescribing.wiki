Around 100 CCGs use [netFormulary](http://www.netformulary.co.uk/) to list their formularies.  The full list of CCGs is [here](http://www.netformulary.co.uk/Customers).

We have discussed scraping these formularies so that we can better understand how GPs follow prescribing guidelines.  However, the drug names in the netFormulary formularies are not consistent with names in the BNF or dm+d, and there are no full BNF codes for the drugs.

For instance, for what the dm+d calls "[Betamethasone 0.1% / Neomycin 0.5% ear/eye/nose drops](http://dmd.medicines.org.uk/DesktopDefault.aspx?VMP=330953008&toc=nofloat)", the Airedale formulary calls "[Betamethasone with Neomycin](http://www.airedale-trustformulary.nhs.uk/chaptersSubDetails.asp?FormularySectionID=12&SubSectionRef=12.01.01&SubSectionID=E100&drugmatch=4716#4716)" (and includes "Betamethasone 0.1% Neomycin Sulphate 0.5% Eye/Ear/Nose Drops" in the comments for the drug), and the Bucks formulary calls "[Betamethasone Sodium Phosphate 0.1% with Neomycin Sulphate 0.5%](http://www.bucksformulary.nhs.uk/chaptersSubDetails.asp?FormularySectionID=12&SubSectionRef=12.01.01&SubSectionID=C100&drugmatch=2649#2649)" (and includes "(ear/eye/nose drops)" in the comments).

### Scraping

Actually accessing the data in order to scrape it should be straightforward.  Each CCG's formulary is under its own domain (linked to from the [Customers](http://www.netformulary.co.uk/Customers) page).  You can then access the formulary for a given BNF chapter at `/chaptersSubDetails.asp?FormularySectionID=[chapter_id]&FC=1`.

For instance, here is the [chapter 12 for Bucks](http://www.bucksformulary.nhs.uk/chaptersSubDetails.asp?FormularySectionID=12&FC=1).

The data is in HTML tables and the HTML data for each drug seems to be structured in the same way.

### Use cases
There are various things it would be nice to be able to do. 

For example: 
- what is the agreement / disagreement among formularies on specific named antidepressants, or antihypertensives.
- what is the concordance between recommended drugs, and prescribed drugs, within CCG.

So issues around scraping include:
- even if we can't get perfect DM+D match, can we match drug names?
- do they have a clear data structure around indication (i.e. can we easily find "this page and list of named drugs is about treatment of hypertension"?)
