![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete Aggregated Data (level 1) for Scrapie (sheep and goats), reporting countries need to populate the following fields with aggregated data calculated as specified in the Scrapie data preparation [page](https://github.com/openefsa/tse-reporting-tool/wiki/Scrapie-Data).

The fields for the monitoring of SCRAPIE in the aggregated data level are:
* _**Data check**_: not editable, contains error/warning messages which guide the user during the editing
* _**Type***_: not editable, pre-populated with "monitoring of scrapie"
* **_Species_***: the available options are:
  * Sheep (_Ovis aries_ L.)
  * Goat (_Capra aegragus hircus_ L. _Capra hircus_ L.)

* **_Husbandry system_***: pre-populated with "Farmed".
* **_Age class~_**: the available options are: 
  * <18 months
  * 18-47 months
  * \>=48 months
  * \>=18 months: this is the requirement according to Regulation No. 999/2001;
  * Unknown

**It is encouraged to use (if possible) the classes 18-47 months and >=48 months instead of >=18 months and Unknown**

* **_Target group~_**: the available options are:
  * EM: eradication measures
  * AM: clinical signs at ante mortem
  * SUS: clinical suspect animals
  * SHC: slaughtered for human consumption at abattoir and home killed for human consumption
  * NSHC: not slaughtered for human consumption

* _**Sex***_: prepopulated with "Mixed females and males"
* **_First test type~_**: editable but automatically pre-filled with "**Screening**"
* **_First test~_**: editable but automatically populated with the test selected during the [Preferences](Preferences) set up as Screening SCRAPIE
* _**Herd/Flock status~**_: editable but pre-populated with "Not infected". The available options are: 
  * infected
  * not infected

Please note that cases reported with Herd/Flock status "Not infected" must be reported as index cases (Index case = Yes) and cases reported with Herd/Flock status "Infected" must be reported as non-index cases (Index case = No).

* **_PSUId~_**: prepopulated with "**Not applicable**"
* **_Negative~_**: the total number of negative tested animals
* **_Positive~_**: the total number of animals confirmed positive.
* **_Inconclusive~_**: the total number of animals considered as inconclusive cases or for which final results are still pending. In order to avoid/minimize the latter, it is highly recommended  to submit the report with final results for all your cases.
* _**Tested~**_: automatically populated with the sum of the values entered in the fields _**Negative**_, _**Positive**_ and _**Inconclusive**_
* **_Unsuitable~_**: the total number of samples submitted for testing but not be tested (due low sample quality), hence not added to the total in the _**Tested**_ field
* **_Allele 1~_**: prepopulated with "**Not applicable**"
* **_Allele 2~_**: prepopulated with "**Not applicable**"
* _**ProgID***_: not editable. It is automatically generated and identifies a unique combination of previous variables.


<p align="right">
   <a href="Sample-Level-Data-(Level-2)" align="right">Next</a>
</p>
<p align="right">
   <a href="Aggregated-Data-(Level-1)">Previous</a>
</p>