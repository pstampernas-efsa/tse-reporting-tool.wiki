![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to prepare BSE data, reporting countries need to produce (by querying their respective databases) aggregated data for the following parameters:  
* the number of _**negative animals**_ (Field name in the tool: _**Negative~**_)_;
* the number of _**positive animals**_ for which the BSE case type has been completely ascertained (_**Positive~**_);
* the number of positive animals to the screening test for which the BSE case type has not been ascertained or is pending for further testing (_**Inconclusive~**_);
* the _**total number of tested animals**_ (_**Tested~**_ – automatically calculated by the tool as the sum of _**Negative~**_, _**Positive~**_ and _**Inconclusive~**_); 
* the number of _**unsuitable samples**_ , i.e. samples which were considered not suitable for testing, and for this reason not concurring in defining the total number of tested animals (_**Unsuitable~**_).

In order to aggregate the data as such, the reporting countries need to ’group by’ the tested animals according to the following fields (see also the [context definition](https://github.com/openefsa/tse-reporting-tool/wiki/Data-Preparation)): Country, Sampling year, Sampling month, Species, Age class, Target group, First test type and First test. In the tool, the husbandry system is pre-filled for BSE reporting with _Farmed_. 

As an example, the output of the query could look like this:
<p align="center">
    <img src="images/BSE.png" alt="Image"/>
</p>

This is an example of a dataset for Belgium for the year 2018 prepared for submission of aggregated data (level 1) for BSE in the TSE data reporting tool. The records shaded in grey contain positive and/or inconclusive animals, in total 2 (April and November). At least for these animals, additional fields need to be populated in the Sample level data (level 2) and in the Analytical test results (level 3). Having the summary of your raw data, as shown above, would facilitate the data entry in the aggregated data level for BSE.

<p align="right">
   <a href="Scrapie-Data" align="right">Next</a>
</p>
<p align="right">
   <a href="Data-Preparation">Previous</a>
</p>