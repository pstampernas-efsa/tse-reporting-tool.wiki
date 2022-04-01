![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

## Installation process for EFSA's external users – New user  
The TSE reporting tool allows countries to submit and edit their surveillance data on TSEs and automatically upload them into the EFSA Data Collection Framework ([DCF](https://dcf.efsa.europa.eu/dcf-war/dc)) as XML data files.

We kindly ask the users to follow the instructions below to install the most updated version of the reporting tool.

**Note**: <ins>Please check the necessary list in the [Requirements page](Requirements), to ensure you can complete the installation procedure successfully.</ins>

### TSE Reporting tool
1.  Create a local folder to store the TSE data reporting tool. As an example, you can create in your C:\ driver the folder _**EFSA**_.
<p align="center">
    <img src="images/install1.png" alt="Image"/>
</p>

2. Download the [TSE installer](https://github.com/openefsa/tse-reporting-tool/releases/latest/download/EFSA-TSE-data-submission-tool-installer-win-64bit.zip). _For users that have older systems than Windows 10, verify that your computer is running a 64-bit OS by following the [guide from Microsoft](https://support.microsoft.com/en-us/help/827218/how-to-determine-whether-a-computer-is-running-a-32-bit-version-or-64). If your computer is running a 32-bit OS, then download the [TSE 32bit](https://github.com/openefsa/tse-reporting-tool/releases/latest/download/EFSA-TSE-data-submission-tool-installer-win-32bit.zip) file._

3. The download should automatically start. Once the download is completed, extract all the content of the zip file into the previous created **_'C:\EFSA_** folder (using any tool able to handle .zip files such as WinZip, [7-Zip](http://www.7-zip.org/download.html) or WinRAR).

***

   **_<p align="center">The name of the folder which must not contain spaces that can compromise the correct behaviour of the tool.</p>_**

***

4. The file extraction will create a sub-folder named _**'EFSA-TSE-data-submission-tool-installer-win-32bit'**_ or _**'EFSA-TSE-data-submission-tool-installer-win-64bit'**_, depending on the downloaded version.

5. Open the extracted folder and check that it contains:
   * 1 folder named _**config**_.
   * 1 executable file _**TSE.exe**_.
<p align="center">
    <img src="images/FIRSTPAGE.PNG" alt="Image"/>
</p>

### Java SE Runtime Environment

6. Before proceeding in the next steps, please make sure you have checked the necessary list in the [Requirements Page](Requirements), in order to successfully install the Java Runtime Environment (JRE).

7. Copy the JRE file that you downloaded into your EFSA TSE Reporting Tool folder.

   ![JRE compressed file in TSE folder](images/jre64.png)

8. Extract the contents of the JRE file using an extraction program (WinRAR, 7zip, etc.)
     ![Extract tar.gz to folder](images/jre-unzip.png)

9. The extraction process will create a .tar file. Use the extraction program once more on the .tar file and extract its contents 
  ![Extract tar to folder](images/jre-tar-unzip.png)
10. This will generate a folder named `jre1.8.0_221`
![JRE 64-bit folder](images/unzip-all.png)

11. You can delete the files named `jre-8u221-windows-x64.tar.gz` and `jre-8u221-windows-x64.tar`. At the end of the process, your main folder should contain 2 folders (config and jre1.8.0_221), as well as the TSE.exe file: 

       ![JRE 64-bit folder](images/tse-64-final.png)

12. If you downloaded the 32-bit version, rename the folder to `jre1.8.0_221_x86` and delete the files named `jre-8u221-windows-i586.tar.gz` and `jre-8u221-windows-i586.tar`. At the end of the process, your main folder should contain two folders (config and jre1.8.0_221_x86), as well as the TSE.exe file:
![JRE 32-bit folder](images/tse-32-final.png)

### Run the TSE Reporting Tool

1. Double click on the 'TSE.exe' file to start the installation. The launcher will automatically check on GitHub for the latest official release of the TSE data reporting tool and will install it into your local folder. Make sure you are connected to the internet before launching the application. The time needed for the installation can vary from less than a minute to around 5 minutes, depending on the operating system and the internet connection.

2. The program will automatically open at the end of the installation. If, instead, you experience a connection issue and the download is blocked, first of all check your internet connection. If you are able to use an internet browser such as Internet Explorer, Firefox or Chrome, but you get a connection error when you run the launcher, the issue might be caused by the proxy configuration in your network. In this case please check the proxy configuration, as described [here](ProxyConfiguration). After the proxy configuration is performed, restart from step 5 by clicking on 'TSE.exe'.


3. The program will automatically open at the end of the installation showing the 'Preferences' window as shown below:


<p align="center">
    <img src="images/install3.png" alt="Image"/>
</p>


   If no errors are shown, then continue to the [First Configuration](First-Configuration) section.

4. If the following error message appears after launching the application the reason could be that you do not own
admin rights in the system. In this case please ask for support to IT administrators in your organisation.


<p align="center">
    <img src="images/install4.png" alt="Image"/>
</p>


_Note that the application shall always be launched from the **TSE.exe** file in order to allow the system to check for updates._
You can add shortcut to your desktop in order to be able to directly access the tool.

<p align="right">
   <a href="First-Configuration" align="right">Next</a>
</p>
<p align="right">
   <a href="Tool-Installation">Previous</a>
</p>
