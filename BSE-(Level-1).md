![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete the Aggregated Data (level 1) for BSE, reporting countries need to populate the following fields with aggregated data as specified in the BSE data preparation [page](https://github.com/openefsa/tse-reporting-tool/wiki/BSE-Data).

The fields for the monitoring of BSE in the aggregated data level are:

* _**Data check**_: not editable, contains error/warning messages which guide the user during the submission of the data
* _**Type***_: not editable, pre-populated with "monitoring of BSE"
* **_Species_***: automatically filled with "Cattle (_Bos taurus_ Bojanus)". This field is editable and can be changed by choosing one of the following:
  * African buffalo (_Syncerus caffer_ Sparrman)
  * American buffalo (_Bison bison_ L.)
  * Buffalo (_Bubalus_ spp. C.H. Smith)
  * Cape buffalo (_Syncerus caffer caffer_ Sparrman)
  * Cattle (_Bos taurus_ Bojanus)
  * European buffalo (_Bison bonasus_)
  * Hybrids of genera Bison, Bos, Bubalus and Poëphagus 
  * Water buffalo (_Bubalus bubalis_)

* **_Husbandry system_***: pre-populated with "Farmed". 
* **_Age class_~**: the available options are those specified in Regulation (EU) 999/2001:
  * <24 months
  * 24-35 months
  * 36-47 months
  * 48-59 months
  * 60-71 months
  * 72-83 months
  * 84-95 months
  * 96-107 months
  * 108-119 months
  * 120-131 months
  * 132-143 months
  * 144-155 months
  * \>=156 months
  * Unknown 

Using 'Unknown' is discouraged. If used and, as a reference, the number of bovine samples submitted in a monthly report with 'Unknown' age class should not exceed 5% of the total number of bovine samples in the report. 

* **_Target group~_**: available options are:
  * HS:  healthy slaughtered at abattoir and home killed for human consumption
  * FS:  fallen stock
  * EM:  eradication measures
  * AM:  clinical signs at ante mortem
  * ES:  emergency slaughter
  * SUS: clinical suspect animals

* _**Sex***_: pre-populated with "Mixed females and males"
* **_First test type~_**: editable but automatically populated with "**Screening**"
* **_First test~_**: editable but automatically populated with the test selected during the [Preferences](Preferences) set up as Screening BSE
* **_Herd/Flock status~_**: prepopulated with "**Not applicable**"
* **_PSUId~_**: prepopulated with "**Not applicable**"
* **_Negative~_**: the total number of negative tested animals
* **_Positive~_**: the total number of animals confirmed positive
* **_Inconclusive~_**: the total number of animals considered as inconclusive cases or for which final results are still pending. In order to avoid/minimise the latter, it is highly recommended to submit the report with final results for all your cases.
* _**Tested~**_: automatically populated with the sum of the values entered in the fields _**Negative~**_, _**Positive~**_ and _**Inconclusive~**_.
* _**Unsuitable~**_: the total number of samples submitted for testing but not tested (due to the low quality of samples), hence not added to the total in the _**Tested**_ field.
* **_Allele 1~_**: prepopulated with "**Not applicable**"
* **_Allele 2~_**: prepopulated with "**Not applicable**"
* _**ProgID***_: not editable. It is automatically generated and identifies a unique combination of previous variables.


<p align="right">
   <a href="Sample-Level-Data-(Level-2)" align="right">Next</a>
</p>
<p align="right">
   <a href="Aggregated-Data-(Level-1)">Previous</a>
</p>