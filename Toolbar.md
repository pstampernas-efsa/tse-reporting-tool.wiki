![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

The TSE data reporting tool allows performing several actions on the monthly reports, simply by pressing the related buttons of the **Toolbar** placed above the aggregated data table (shown below). _**Buttons are enabled only when the status of the report allows the required action.**_

<p align="center">
    <img src="images/Toolbar.png" alt="Image"/>
</p>

### Edit a Local Report
It is possible to modify or add new content to the report only if its status is in **_Draft_**. In case it is needed to edit a report, which is in a different status, click on the ![](images/edit-icon.png) _**Edit**_ button; this action will generate a pop-up warning as the one below:


<p align="center">
    <img src="images/CONF905_new.png" alt="Image"/>
</p>

_Please note that editing a report already locally validated will allow you to modify its information by overwriting those already existing locally._

### Validate a Local Report
The ![](images/checkReport-icon.png) _**Check**_ button is active when the report status is **_Draft_** and allows to locally validate a report. 

_Please note that the validation of the TSE data reporting tool is NOT a replacement of the validation that DCF will conduct by applying certain business rules. For this reason, it is possible that a locally-validated report still can contain errors detected by EFSA's DCF._ 

More information about this can be found in the section [Report Submission](Report-Submission).

### Send a Local Report

By clicking on the ![](images/send-icon.png) _**Send**_ button, you can upload a _**Locally validated**_ report to the DCF through the TSE reporting tool. Only reports that have been sent to the DCF are visible to EFSA.

More information about this can be found in the section [Report Submission](Report-Submission).

### Submit a Local Report
The ![](images/submit-icon.png) _**Submit**_ button allows you to submit to the EFSA data warehouse (DWH) reports in status _**Valid**_ or _**Valid with warnings**_. Submitted reports can be visualised in MicroStrategy the day after you click the _**Submit**_ button.

More information about this can be found in the section [Report Submission](Report-Submission).

### Amend Report
The ![](images/amend-icon.png) _**Amend**_ button is only supposed to be used in the exceptional case that the data provider needs to correct data which were already in status _**Accepted DWH**_. Every time a report is amended, the tool creates a new revision and automatically inserts in DCF the amended records only.

More information about this can be found in the section [Data Amendment](Data-Amendment).

## Refresh the Report Status
The ![](images/refresh-icon.png) _**Refresh status**_ button allows the data provider to update the status of the report opened in the TSE data reporting tool. This action is required since the TSE tool does not automatically check the report status in DCF. Thus it is needed after an action that involves a change in the report status is performed (e.g. sending a report, submitting a report).

More information about this can be found in the section [Report Submission](Report-Submission).

### Display DCF Report
The ![](images/displayAck-icon.png) _**Display DCF Report**_ button allows you to check if the online report is the same version as the one stored locally. There is a number of warning messages that may appear after clicking on this button:
* **_"Please be aware that your local dataset is out of date since it has been modified with message _lastModifyingMessageId_"_**:  this case happens when the version of the local dataset is higher than the one retrieved from the DCF. Please check if there are other users working on the same dataset and, in that case, try to work separately. In case you are the only one working on the dataset and you received the message explained above then contact the [zoonoses_support](mailto:zoonoses_support@efsa.europa.eu?subject=Request%20of%20DCF%20organisation%20code&body=Dear%20Zoonoses%20Support,%0D%0Acould%20you%20please%20let%20me%20know%20which%20is%20the%20DCF%20organisation%20code%20assigned%20to%20my%20organisation?%0D%0AName:%0D%0ASurname:%0D%0AEmail:%0D%0AOrganization:%0D%0AOrganization%20country:%0D%0AOrganization%20website:%0D%0A%0D%0ABest%20regards,)

* **_"The ack displayed is the last available one. Please REFRESH the STATUS of the dataset"_**: this happens when the message ID received from the DCF has a higher version compared to the local one. In this case, please, refresh the report status.

* **_"Dataset still in processing"_**: if this message appears than wait until the Dataset has been analysed. This can be checked by refreshing its status.

* **_"The local dataset has not been uploaded yet"_**: in this case, the tool found that both the dataset ID and the message ID retrieved from the DCF are not found into the local database.

### Export to Excel
Since the TSE tool version 1.3.7, the data provider can export the aggregated data in Excel format.

<p align="right">
   <a href="PasswordRecovery">Next</a>
</p>
<p align="right">
   <a href="Toolbar">Previous</a>
</p>