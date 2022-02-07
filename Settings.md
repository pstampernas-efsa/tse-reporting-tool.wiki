![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

When you open the tool for the first time, you will be asked to fill the user settings. For the correct functioning of the tool, it is required to insert your EFSA credentials to allow data upload to the DCF.

<p align="center">
    <img src="images/settings.png" alt="Image"/>
</p>


Please note that in this window all the fields are mandatory:
* **_Username_**: insert the username of your EFSA account
* **_Password_**: insert the password of your EFSA account. If you forgot the password and you want to obtain a new one, write an email to [servicedesk@efsa.europa.eu](mailto:servicedesk@efsa.europa.eu)
* **_Organisation Code_**: insert the code assigned to your organisation in the DCF. If you do not know the DCF organisation code, write an email to [zoonoses_support@efsa.europa.eu](mailto:zoonoses_support@efsa.europa.eu?subject=Request%20of%20DCF%20organisation%20code&body=Dear%20Zoonoses%20Support,%0D%0Acould%20you%20please%20let%20me%20know%20which%20is%20the%20DCF%20organisation%20code%20assigned%20to%20my%20organisation?%0D%0AName:%0D%0ASurname:%0D%0AEmail:%0D%0AOrganization:%0D%0AOrganization%20country:%0D%0AOrganization%20website:%0D%0A%0D%0ABest%20regards,).

Please note that it is possible to check if the password was typed correctly by keeping pressed the _**Show password**_ button as shown below.


<p align="center">
    <img src="images/settings4.png" alt="Image"/>
</p>

On the left part of the table, there is the ‘Data check’ column. This column will appear in all the windows and it will be used by the tool for showing warning messages which will guide the user during the process of data entering. When you open it for the first time, it will appear with the message ‘Missing mandatory fields’ (in red colour). 
Once all necessary fields are completed, the _**Data check**_ field changes to _**OK**_ (in green colour) and the process can be continued.


<p align="center">
    <img src="images/settings2.png" alt="Image"/>
</p>


Please note that in order to confirm that the connection has been properly configured, you must click on the _**Test connection**_ button.

<p align="center">
    <img src="images/settings3.png" alt="Image"/>
</p>

If the inserted credentials are correct you will get the following message:

<p align="center">
    <img src="images/settingsOk.png" alt="Image"/>
</p>

After few minutes, you will receive a notification in your inbox like the one below:

> _Dear user,_
> 
> _the following message was uploaded on dd-mm-yyyy hh:mm:ss_
> 
> _Message Id: number_
> 
> _Sender Message Id: TEST CONNECTION youraccount version 1.2.3_
> 
> _Status: **DELIVERED**_
> 
> _Sender Organization: EFSA_
> 
> _Original filename: report-yyyymmdd - hhmmss.xml_
> 
> _User: your name_
> 
> _Last modified by: your name_
> 
> _The message contains the following payloads:_
> 
> _Operation: _**INSERT**_ - Status: KO - Dataset: NA - Dataset status: NA - Data collection: TSE.TEST - > Fact table: NA_
> 
> _See attached acknowledge message for details._
> 
> _Best Regards_


A different message means that the test connection failed. In that case, please contact [zoonoses_support@efsa.europa.eu](mailto:zoonoses_support@efsa.europa.eu?subject=Request%20to%20access%20to%20DCF%20for%20TSE%20data%20collection&body=Dear%20Zoonoses%20Support,%0D%0Acould%20you%20please%20give%20me%20access%20as%20data%20provider%20to%20the%20TSE%20data%20collection?%0D%0AName:%0D%0ASurname:%0D%0AEmail:%0D%0AOrganization:%0D%0AOrganization%20country:%0D%0AOrganization%20website:%0D%0A%0D%0ABest%20regards,) attaching also the acknowledgement file received with the notification e-mail.

If the inserted credentials are not correct you will get one of the following error messages. In this is the case please check on 'OK' and retry.

<p align="center">
    <img src="images/settingsWrongUsername.png" alt="Image" width="350" height="150"/>
    <img src="images/settingsWrongPassword.png" alt="Image" width="350" height="150"/>
</p>


If you get the "Error 600" but you are able to correctly log into the EFSA Data Collection Framework ([DCF](https://dcf.efsa.europa.eu/dcf-war/dc)) please check the proxy configuration. 

The proxy host name and port for the application can be set in the _EFSA-TSE-data-submission-tool-installer-win-64_ \ _**app**_ _\config\proxyConfig.xml_ file.  For details about possible settings see [this page](ProxyConfiguration).

Click the _**Save**_ button in order to save the user settings.

<p align="right">
   <a href="ProxyConfiguration" align="right">Next</a>
</p>
<p align="right">
   <a href="Preferences">Previous</a>
</p>