![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

<p align="center">
    <img src="images/5-preparation.svg" alt="Image"/>
</p>

The tool aims to minimize the need to re-type the same information more than once and the user is guided through the different levels of reporting data: Aggregated Data (Level 1), Sample Level Data (Level 2) and Analytical Test Results (Level 3).

_Please note that if data are available in electronic format in a centralized database within the reporting country, we suggest you to implement, in collaboration with your IT department, an automatic procedure for the creation of XML files and their upload to DCF. The source code of the TSE data reporting tool is made available in GitHub and can be freely re-used and modified as needed._ 

**Before starting to populate a report in the TSE data reporting tool, it is important to understand what kind of information need to be reported for BSE, Scrapie, CWD, random genotype or TSE in other species.**

_**Please carefully go through the following sections that explain which type of aggregation is required for the different animal species in order to produce data according to the TSE data reporting requirements.**_

Aggregated figures shall be calculated by grouping individual results based on a set of variables. This set of variables is called _**context**_, as also referred in the [technical report](https://www.efsa.europa.eu/en/supporting/pub/en-1153) produced by EFSA in 2016. The variables of the context are the following ones (the first 3 also identify the report):
* _**Reporting/Sampling country**_: (this is set in [Preferences](https://github.com/openefsa/tse-reporting-tool/wiki/Preferences) in the tool);
* _**Reporting/Sampling year**_: (this is set when creating a new report in the tool);
* _**Reporting/Sampling month**_: (this is set when creating a new report in the tool);
* Animal _**Species**_;
* _**Husbandry system**_ (e.g. farmed/captive, semi-domesticated or wild);
* _**Age class**_;
* _**Target group**_;
* _**Sex**_ of the animal, part of the context only for CWD (cervids): The option ‘Mixed females and males’ is available for aggregated data;
* _**First test type**_: the analytical method type of the first test used pre-filled with  _screening_, but it can be modified;
* _**First test**_: the first test used;
* _**Herd/Flock status**_: the status of the herd/flock can be _infected_ or _not infected_. It only applies to Scrapie (sheep and goats); 
* _**PSU Id**_: the identifier of the Primary Sampling Unit. It only applies to CWD (cervids);

For **RGT** (Random genotyping), both the _**Allele 1**_ and _**Allele 2**_ fields should be compiled since they are considered part of the context (TSE data reporting tool version 1.2.4 or greater). These fields describe the two alleles of the ovine _PRNP_ gene genotyped in a sample of the general sheep population.

Remember that the configuration of the data reporting requirements for CWD (CWD Extended context) is in the [preferences](https://github.com/openefsa/tse-reporting-tool/wiki/Preferences) page.  

**If your country uses more than one rapid/screening test, you will have to submit multiple aggregated data, one for each rapid test.**


<p align="right">
   <a href="BSE-Data" align="right">Next</a>
</p>
<p align="right">
   <a href="Report">Previous</a>
</p>