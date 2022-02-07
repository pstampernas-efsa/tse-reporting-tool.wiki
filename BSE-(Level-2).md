![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete Sample Level Data (level 2) for BSE, reporting countries need to populate a number of fields, as follows: 

* _**Data check**_: not editable, contains error/warning messages which guide the user during the editing
* **_Sample/case assessment~_**: this field represents the final status of the BSE case according to the testing protocol, after conducting all the necessary analytical tests. The available options are:
  * C-BSE
  * L-type
  * H-type
  * Inconclusive case
  * Negative sample
  * Pending (available since TSE tool version 2.0.0)

  Since v2.0.0, if the final status of the sample is not yet available, there is the option to select "Pending" until the final result is available. This option is only supposed to be used in exceptional circumstances. A report will not be considered final in the tool if there is "Pending" selected in this field in any of the entries in the "Samples level data" form. It is the responsibility of the reporting country to update the final assessment in the corresponding report during the reporting period (until 31 March of the following year) to avoid mismatch in the number of cases between years.

* _**Sample ID***_: open text field to report the **unique** identification number for each sample assigned by the reporting country. If the Sample ID is considered confidential by the reporting countries, an alternative ID can be provided. However, the reporting country should keep a mapping table of the actual and alternative ID numbers. It is the responsibility of the reporting country to submit data which can be traced at all times.

* _**Part***_: pre-populated with "Obex", represents the main anatomical area of the sample. The available options are:
  * Blood
  * Brain
  * Obex
  * Retropharyngeal lymph node (RPLN)
  * Other head lymph node (other then RPLN)
  * Tonsil

* **_National case ID~_**: open text field to report the **unique** identification number for each case assigned by the reporting country. The field is mandatory for all Positive and Inconclusive/Pending cases. If it is considered confidential by the reporting country, an alternative ID can be provided. However, the reporting country should keep a mapping table of the actual and the alternative ID numbers. It is responsibility of the reporting country to submit data which can be traced at all times. 

  The syntax of the National case ID should be such that they cannot be confused with cases from other reporting countries. A proposed syntax is to include the ISO code for the reporting country followed by the type, year and the national identifier of the case. For example, the first case of BSE in Croatia in 2018 would be: HRBSE20180001 or HR/BSE/2018/0001.

* **_Animal ID~_**: open text field to report the **unique** identification number for each animal assigned by the reporting country. The field is mandatory for all Positive and Inconclusive/Pending cases. If it is considered confidential by the reporting country, an alternative ID can be provided. However, the reporting country should keep a mapping table of the real and the alternative ID numbers. It is responsibility of the reporting country to submit data which can be traced at all times.

* _**Herd ID**_: open text field to report the **unique** identification number for each herd of origin of the animal assigned by the reporting country. If the field is considered confidential by the reporting country, an alternative ID can be provided. However, the reporting country should keep a mapping table of the real and the alternative ID numbers. It is responsibility of the reporting country to submit data which can be traced at all times.

* **_Holding ID_**: open text field to record the unique number of holding of origin of the animal, assigned by the reporting country. Note that there could be multiple Herd IDs within the same Holding ID. If the Holding ID is considered confidential by the reporting country, an alternative ID can be provided. However, the reporting country should keep a mapping table of the real and the alternative ID numbers. It is responsibility of the reporting country to submit data which can be traced at all times.
* _**Sampling Day**_: the available options include numbers between 1 and 31 and the blank option.
* **_Sampling area~_**: the area where the holding of origin is located. The options available in the drop-down menu are those corresponding to the NUTS 2 level areas of the reporting country. It is mandatory for all Positive and Inconclusive/Pending cases.
* **_Index case~_**: prepopulated with "Yes". It is assumed all BSE cases are index cases since there are no currently multiple cases reported in the same holding and there are no restrictions and enhanced surveillance to be applied on cattle holdings with BSE cases. It is mandatory for all Positive and Inconclusive/Pending cases.
* **_Country of birth~_**: the available options include all reporting countries and the blank option. Since TSE tool version 2.0.0, the options "European Union", "Non European Union", "Unknown" are also available. It is mandatory for all Positive and Inconclusive/Pending cases.
* **_Year of birth~_**: the available options include values between 1995 and 2030. It is mandatory for all Positive and Inconclusive/Pending cases.
* **_Month of birth~_**: the available options include 12 values between January and December. It is mandatory for all Positive and Inconclusive/Pending cases.
* _**Born in the flock**_: the available options include "Yes" and "No" and the blank option. If the animal was born in the herd referred to in Herd ID, select "Yes"
* _**Breed**_: open text field to report the breed of the animal, if known
* _**Comment**_, open text field to be used in case additional information about the case and not provided so far needs to be reported (to be filled only if strictly necessary).


<p align="right">
   <a href="Analytical-Test-Results-(Level-3)" align="right">Next</a>
</p>
<p align="right">
   <a href="Sample-Level-Data-(Level-2)">Previous</a>
</p>