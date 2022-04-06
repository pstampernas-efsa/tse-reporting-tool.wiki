## Manual Actions
EFSA has released a new installer for the TSE reporting tool for Oracle Java SE. We can no longer distribute the Java Runtime Environment (JRE) with the external installer and, therefore, it is necessary for you to reinstall the application. To avoid losing locally stored information in the tool, please follow the steps below.

**Note**: <ins>Please check the necessary list in the [Requirements page](Requirements), to ensure you can complete the installation procedure successfully.</ins>

### Download the latest installer
1. Find the folder where the TSE tool is currently installed (see [instructions](#find-your-tse-installation-folder) below if you don’t know how) in order to understand which version of the TSE tool to download:

  ![Step 1](images/step1.png)

2. Download the latest installer zip file, depending on whether you are using the 32-bit or 64-bit version:
  - If you see a folder named `jre1.8.0_221` download **[64-bit](https://github.com/openefsa/tse-reporting-tool/releases/latest/download/EFSA-TSE-data-submission-tool-installer-win-64bit.zip)**
  - If you see a folder named `jre1.8.0_221_x86` download **[32-bit](https://github.com/openefsa/tse-reporting-tool/releases/latest/download/EFSA-TSE-data-submission-tool-installer-win-32bit.zip)**

  ![Step 2](images/step2.png)

3. Delete the `TSE.exe` file and `jre1.8.0_221` or `jre1.8.0_221_x86` folder:

  ![Step 3](images/step3.png)

4. Extract the contents of the installer zip file you have downloaded:

  ![Step 4](images/step4.png)
5. Select **Yes to All**

  ![Step 5](images/step5.png)

    and the folder should look like:

  ![Step 5 final](images/step5final.png)

6. Before proceeding in the next steps, please make sure you have checked the necessary list in the [Requirements Page](Requirements), in order to successfully install the Java Runtime Environment (JRE).
7.	Copy the JRE file that you downloaded into your EFSA TSE Reporting Tool folder.

  ![](images/Picture1.png)

8.	Extract the contents of the JRE file using an extraction program (WinRAR, 7zip, etc.)
  ![](images/Picture2.png)

9.	The extraction process will create a .tar file. Use the extraction program once more on the .tar file and extract its contents
  ![](images/Picture3.png)

10.	This will generate a folder named `jre1.8.0_221`

  ![](images/Picture4.png)

11.  You can delete the files named `EFSA-TSE-data-submission-tool-installer-win-64bit.zip`, `jre-8u221-windows-x64.tar.gz` and `jre-8u221-windows-x64.tar`. At the end of the process, your main folder should contain 2 folders (config and jre1.8.0_221), as well as the TSE.exe file: 

  ![](images/Picture5.png)

  If you downloaded the 32-bit version, rename the folder to `jre1.8.0_221_x86` and delete the files named `jre-8u221-windows-i586.tar.gz` and `jre-8u221-windows-i586.tar`. At the end of the process, your main folder should contain two folders (config and jre1.8.0_221_x86), as well as the TSE.exe file:

    ![](images/Picture6.png)

12.	Launch the `TSE.exe` to get the latest version of the TSE tool.

### Find your TSE installation folder
If you are unsure about
the exact location of your TSE installation folder,
go to the shortcut you use to launch the tool
(e.g. desktop icon) and:
  - Right-click and select `Properties`
  <p>
    <img src="images/TSE Right-Click-Marked.png" alt="TSE Right-Click"/>
  </p>
  - Under `Shortcut` tab,
  click the button
  `Open File Location`
  <p>
    <img src="images/TSE Properties-Marked.png" alt="TSE Properties"/>
  </p>
  - This will directly open the folder of your TSE installation
  <p>
    <img src="images/TSE_Folder_64-bit.png" alt="TSE Folder 64-bit"/>
  </p>
