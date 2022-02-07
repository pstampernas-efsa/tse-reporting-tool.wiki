![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete Aggregated Data (level 1) for CWD (cervids), reporting countries need to populate the following fields with aggregated data as specified in the CWD data preparation [page](https://github.com/openefsa/tse-reporting-tool/wiki/CWD-Data).

The fields for the monitoring of CWD in the aggregated data level are:
 
* _**Data check**_: not editable, contains error/warning messages which guide the user during the editing 
* _**Type***_: not editable, pre-populated with "monitoring of scrapie"
* _**Species***_: the available options are listed below (please contact zoonoses_support@efsa.europa.eu if you would like to request the inclusion of additional species in the list):
  * Deer (Species unspecified)
  * European moose (_Alces alces_)
  * Fallow deer (_Dama dama_ L.)
  * Mule deer (_Odocoileus hemionus_)
  * Musk ox (_Ovibos moschatus_)
  * Red Deer (_Cervus elaphus_)
  * Reeve’s Muntjac (_Muntiacus reevesi_)
  * Reindeer (_Rangifer tarandus_ L.)
  * Roe deer (_Capreolus capreolus_ L.)
  * Sika deer (_Cervus nippon_)
  * White-tailed deer (_Odocoileus virginianus_)
  * Wild forest reindeer (_Rangifer tarandus fennicus_)

   **If you have information about the deer species, please avoid using the generic term “Deer (Species unspecified)”.**

* _**Husbandry system***_: the available options are:
  * farmed/captive
  * semi-domesticated
  * wild

* **_Age class~_**: the available options are:
  * <12 months
  * \>=12 months
  * Unknown

* **_Target group~_**: the available options are:
  * SUS: clinical suspect animals
  * RK: road/predator killed – only applicable for wild animals 
  * FC: fallen/culled  
  * HSNHC: hunted/slaughtered not fit for human consumption 
  * HSNC: hunted/slaughtered fit for human consumption

* _**Sex***_: available options are:
  * mixed females and males 
  * females
  * males

* **_First test type~_**: editable but automatically populated with “**Screening**”
* **_First test~_**: editable but automatically populated with the test selected during the [Preferences](Preferences) set up as Screening CWD 
* **_Herd/Flock status_**:  prepopulated with "**Not applicable**"
* **_PSUId~_**: mandatory for reporting countries that have selected "Yes" in "PSU id required*" in the [Preferences](Preferences) set up. Not applicable for all other reporting countries. If you don't have this information, select "No" in "PSU id required*" in the [Preferences](Preferences) set up and the field will be automatically pre-filled with "Not applicable".
* **_Negative~_**: total number of negative tested animals
* **_Positive~_**: total number of animals confirmed positive.
* **_Inconclusive~_**: the total number of animals considered as inconclusive cases or for which final results are still pending. In order to avoid/minimise the latter, it is highly recommended to submit the report with final results for all your cases.
* _**Tested~**_: automatically populated with the sum of the values entered in the fields _**Negative**_, _**Positive**_ and _**Inconclusive**_
* **_Unsuitable~_**: the total number of animals for which samples were submitted for testing but could not be tested (due to low quality of samples), hence not added to the total in the _**Tested**_ field.
* **_Allele 1~_**: prepopulated with "**Not applicable**"
* **_Allele 2~_**: prepopulated with "**Not applicable**"
* _**ProgID***_: not editable. It is automatically generated and identifies a unique combination of previous variables.


<p align="right">
   <a href="Sample-Level-Data-(Level-2)" align="right">Next</a>
</p>
<p align="right">
   <a href="Aggregated-Data-(Level-1)">Previous</a>
</p>