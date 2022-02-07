![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to prepare scrapie data, reporting countries need to produce (by querying their respective databases) the following aggregated figures:  
* the number of _**negative animals**_ (Field name in the tool: _**Negative~**_);
* the number of _**positive animals**_ to the screening test for which the scrapie case type has been completely discriminated (_**Positive~**_);
* the number of positive tested animals for which the scrapie case type has not been completely discriminated or is pending for further testing (_**Inconclusive~**_);
* the _**total number of tested animals**_ (_**Tested~**_ – automatically calculated by the tool as the sum of _**Negative~**_, _**Positive~**_ and _**Inconclusive~**_); 
* the number of _**unsuitable samples**_, i.e. samples which were considered not suitable for testing, and for this reason not concurring in defining the total number of tested animals (_**Unsuitable~**_).

In order to aggregate the data as such, the reporting countries need to ’group by’ tested animals according to the following fields (see also the [context definition](https://github.com/openefsa/tse-reporting-tool/wiki/Data-Preparation)): Country, Sampling year, Sampling month, Species, Age class, Target group, First test type, First test, Herd/Flock status.

In the reporting tool, the possible options for species are:
* Sheep (_Ovis aries_ L.)
* Goat (_Capra aegragus hircus_ L., _Capra hircus_ L.)

The husbandry system is always pre-filled in with _Farmed_.
The options for the Herd/Flock status are:
  * **infected**: under restrictions and enhanced surveillance as per Regulation (EU) 999/2001. Cases reported in this category must be reported as non-index cases.
  * **not infected**: not under restrictions and enhanced surveillance as per Regulation (EU) 999/2001. Cases reported in this category must be reported as index cases.

As an example, the output of the query could look like this:


<p align="center">
    <img src="images/SCRAPIE.png" alt="Image"/>
</p>

This is an example of a dataset for Italy for the year 2018 prepared for submission of the aggregated data (level 1) for scrapie in sheep in the TSE data reporting tool. The records shaded in grey contain positive animals: in total 14 positive animals detected in February (2), March (4), June (5) and May (3). At least for these animals, additional fields need to be populated in the Sample level data (level 2) and in the Analytical test results (level 3). Having the summary of your raw data as shown above would facilitate the data entry in the aggregated data level for Scrapie.

<p align="right">
   <a href="CWD-Data" align="right">Next</a>
</p>
<p align="right">
   <a href="BSE-Data">Previous</a>
</p>