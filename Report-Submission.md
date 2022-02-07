![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

<p align="center">
    <img src="images/7-submission.svg" alt="Image"/>
</p>

Once the data in [**Analytical Test Results**](Analytical-Test-Results-(Level-3)) (Level 3) form have been filled, the entry can be considered as completed and saved.
By closing the forms of [**Analytical Test Results**](Analytical-Test-Results-(Level-3)) and [**Sample Level Data**](Sample-Level-Data-(Level-2)), you go back to [**Aggregated Data**](Aggregated-Data-(Level-1)) (Level 1) where you can enter additional data, if needed, by adding new rows or proceed with the next steps.

Once all the entries are correct ("OK" green message appears in the "Data check" column), you can proceed with the validation and submission of the report.

There is always the possibility to delete one or more entries (in case of errors) by right-clicking on the record/s and then select the **Delete records** option. You will be asked for confirmation with a warning message CONF906. Click **Yes** in order to delete definitely the entries with all the related data. Deleting a record at the Aggregated Data form means that all information inserted for this record at the Sample Level Data and the Analytical Test Results will also be deleted.

It is possible to modify or add new content to the report when it is in **_Draft_** status. If the report is in a different status (_**Rejected editable**_, _**Locally validated**_, _**Valid**_), in order to modify it, it is necessary to click on the _**Edit**_ button ![](images/edit-icon.png) which is in the [Toolbar](Toolbar) (check [Report Editing](Report-Editing) section for further information.

Please note that this action will disable the _**Send**_ button until the report will be locally validated again.

### Validate a Local Report
The first step after completing a report is to locally validate it. It is only possible to send the report to DCF if the Status is _**Locally validated**_. In order to do so, click the ![](images/checkReport-icon.png) _**Check**_ button while the report status is **_Draft_**.

By clicking on the _**Check**_ button an automatic data check is performed on the report content. This allows the user to see if the data contained in the report are correct or not and confirm whether your monthly report is ready to be sent to the DCF.

If the validation is not correct, the following pop-up message will appear:
  <p align="center">
      <img src="images/CheckReport1.png" alt="Image"/>
  </p>
When clicking OK, the default internet browser will be opened showing the errors found in the report. An example is shown in the figure below:
  <p align="center">
      <img src="images/CheckReportErrors.png" alt="Image"/>
  </p>

* If the validation has been successful, the following pop-up message will appear, and the report status will change to _**Locally validated**_. Once the report has the status _Locally validated_, the buttons _**Edit**_ and _**Send**_ become active.

  <p align="center">
      <img src="images/CheckReportOk.png" alt="Image"/>
  </p>

***

**<p align="center">Only reports that have successfully passed the validation step of the TSE reporting tool can be sent to the DCF. However, please note that the validation of the TSE data reporting tool is NOT a replacement of the validation that DCF will conduct by applying certain business rules. For this reason, it is possible that a locally validated report may contain other type of errors that will be detected by EFSA's DCF.</p>**

***

### Send Local Report
A monthly report can be sent to the DCF directly from the TSE data reporting tool, without using the DCF web interface. Nevertheless, reporting countries can have direct access to DCF or to visualise the data submitted to DWH via Microstrategy at [https://dwh.efsa.europa.eu](https://dwh.efsa.europa.eu).

To upload a report, just click on ![](images/send-icon.png) _**Send**_ button. This action will generate a new pop-up warning message like the one below:

<p align="center">
    <img src="images/CONF904.png" alt="Image"/>
</p>


If you click on 'Yes', then another warning message will appear asking you for confirmation that you want to send the dataset to the TSE collection that corresponds to the year for which you are reporting data. For example, if you are reporting data for samples collected in 2018, the report should be sent to the TSE.2018 data collection:  

<p align="center">
    <img src="images/CONF903.png" alt="Image"/>
</p>

Please be careful to upload the data to the right data collection. This is defined by the year you selected in the beginning when creating the report.

Once the report has been sent to the DCF, click the _**Refresh status**_ button, and the status of the report will change to _**Uploaded**_. This status indicates that the report will be processed by the DCF.

**Every time an action (upload, edit, submit…) has been performed with a report, please remember to click on the _Refresh status_ button to update the status of the report locally.**

_Please note that, at this point, it is not possible to change the report content until it is completely processed by DCF._

When the DCF finishes processing the report, the user will be notified by an automatically generated email about the report status. Please carefully check the dataset status reported in the email. If the DCF identifies errors, these will also be detailed in the email as an attachment. The report has to be corrected through the TSE reporting tool. In order to proceed with corrections, the user must click the buttons _**Refresh status**_ and then _**Edit**_.

If for any reason, the profile of the data provider is incomplete, the report will not be uploaded to DCF and an error message asking to contact zoonoses_support@efsa.europa.eu will pop up.

_Please note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, once received the email **you should manually refresh its status_**. 
Furthermore, by clicking the button _**Display DCF report**_ it will be possible to visualise the acknowledgment message from DCF. 

***

**<p align="center">Only reports that are sent to the DCF are visible to EFSA. Reports kept in the tool in Draft or Locally validated status are only stored in your local PC and EFSA has no way to retrieve them in case you lose access to them (e.g. hardware malfunction, change of PC). We, therefore, advise you to always send the completed reports to the DCF to avoid losing any data.</p>**

***

### Submit Local Report
Once the report has been sent and validated by DCF, the report can be submitted to the EFSA data warehouse (DWH), only if its status is _**Valid**_ or _**Valid with warnings**_. The ![](images/submit-icon.png) _**Submit**_ button allows you to submit a report to DWH.  Submitted reports can be visualised in MicroStrategy the day after you click the _**Submit**_ button. 

Note that the TSE data reporting tool does not automatically update the status of the report on your local machine, therefore, you must manually refresh its status (see section above).

### Refresh Report Status
The purpose of clicking on ![](images/refresh-icon.png) _**Refresh status**_ button is: a) to update the status of the report opened in the TSE data reporting tool; and b) to synchronize the status of the report stored in your local machine with the status of the report in the DCF. 

**The TSE tool does not automatically check the report status in DCF. Thus, it is needed to refresh the status after any action that results in a change of the report status, like the following ones:**

* **Sending a report:** the DCF checks the data in the uploaded report, and at the end of the validation assigns a new status to the report.
* **Submitting a report:** the report is sent to the DWH and its status changes from _**Valid**_ or _**Valid with warnings**_ to _**Submitted**_.
* **Accepting a report:** after the scientific validation, the report is accepted by the data provider in MicroStrategy and its status changes from _**Submitted**_ to _**Accepted DWH**_.


<p align="right">
   <a href="DWH-and-Validation">Next</a>
</p>
<p align="right">
   <a href="Report-Editing">Previous</a>
</p>