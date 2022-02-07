![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

In order to complete the Analytical Test Results (Level 3) form, it is necessary that all the required fields in the [Sample Level Data](Sample-Level-Data-(Level-2)) form are populated. If that is the case, the _Data check_ field shows the message _**Add tests details**_). To open the form, right click on the selected record and click the option _**Open analytical results form**_. If running the TSE tool version 1.2.4 or greater, just double click on the record of interest.

<p align="center">
    <img src="images/AutoInitResults.png" alt="Image"/>
</p>

The tool automatically creates a row for each diagnostic test which might have been executed, according to the [testing schemes](TSETestingSchemes) and the [Preferences](Preferences) set up.

<p align="center">
    <img src="images/AutoInitResults2.png" alt="Image"/>
</p>

The user is warned to _**carefully check predefined results to ensure that the list reflects the real sequence of tests executed on the samples**_.

On the top of the form, the tool shows the information related to the sample.

<p align="center">
    <img src="images/Results.png" alt="Image"/>
</p>

The user can delete records by right-clicking on them and choosing the option _**Delete records**_.

To add new records, click on the _**New row**_ button.

It is also possible to add rows (diagnostic tests) for samples which have been assessed as _Negative_.

In order to complete “Analytical Test results” data (level 3) reporting countries need to populate a number of fields, as follows:

* _**Res ID***_: the _result ID_ of the specific record is automatically assigned by the tool. Please note that this field is editable. It shall contain the unique ID assigned to the test at country level (if available)

* _**Test type***_: the type of the test conducted. The available options are:
   * Screening
   * Confirmatory
   * Discriminatory (applicable only to BSE and scrapie since TSE tool version 2.0.0)
   * Isolate characterisation (added since TSE tool version 2.0.0, applicable only to CWD)
   * Molecular characterisation/genotyping (applicable only to sheep/goats)

* _**Test***_: prepopulated with the test selected in the Preferences for the combination of Test type and Submission type, but editable in case a different test has been used (drop-down menu).

* **_Test Result_~**, the final result of the test. The available options are:
  * positive
  * negative

* _**Year of analysis***_: the year of execution of the test

* **_Allele 1_~**: the polymorphisms at codons 136, 146, 154 and 171 of the _PRNP_ gene for sheep and (since TSE tool version 2.0.0) at codons 146 and 222 of the _PRNP_ gene for goats that compose half of the genotype. 

  **Genotype reporting is mandatory for all scrapie cases (sheep and goats) since the 2021 TSE data collection.** 

  The available options for sheep are: 
  * AXRR 
  * ALRR 
  * AFRR 
  * AXRQ 
  * AFRQ 
  * ALRQ 
  * AXRH 
  * AFRH 
  * ALRH 
  * AXHQ 
  * AFHQ 
  * ALHQ 
  * VXRQ 
  * VLRQ 
  * VFRQ 
  * ZZZZ  

  The option "ZZZZ" should be used in case the genotype could not be determined or was different from the available options. 

  The available options for goats are:
  * NK
  * SK
  * DK
  * NQ
  * SQ
  * DQ
  * ZK
  * ZQ
  * NZ
  * SZ
  * DZ
  * ZZ
  
  The options ZK, ZQ, NZ, SZ, DZ should be used when one of the two codons could not be determined. The option ZZ should be used in case the genotype could not be determined or was different from the available options.

* **_Allele 2_~**: the polymorphisms at codons 136, 146, 154 and 171 of the _PRNP_ gene for sheep and (since TSE tool version 2.0.0) at codons 146 and 222 of the _PRNP_ gene for goats that compose half of the genotype. The available options are the same as in Allele 1~,

  **Genotype reporting is mandatory for all scrapie cases (sheep and goats) since the 2021 TSE data collection.** 


Once completed, close the "**Analytical test results**" form and go back to "**Aggregated data**" form. 


<p align="right">
   <a href="Report-Submission">Next</a>
</p>
<p align="right">
   <a href="Sample-Level-Data-(Level-2)">Previous</a>
</p>