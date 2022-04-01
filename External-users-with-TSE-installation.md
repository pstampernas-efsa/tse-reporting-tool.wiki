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

3.  Delete the `TSE.exe` file and `jre1.8.0_221` or `jre1.8.0_221_x86` folder:

  ![Step 3](images/step3.png)

4. Extract the contents of the zip file you have downloaded:

  ![Step 4](images/step4.png)
  - Select **Yes to All**
  ![Step 5](images/step5.png)

    and the folder should look like:

  ![Step 5 final](images/step5final.png)

### Download Java SE Runtime Environment (JRE)

5. Before proceeding in the next steps, please make sure you have checked the necessary list in the [Requirements Page](Requirements), in order to successfully install the Java Runtime Environment (JRE).
6. Copy the JRE downloaded file into your EFSA TSE Reporting Tool folder.
  - 32-bit, jre-8u221-windows-i586.tar.gz or
  - 64-bit, jre-8u221-windows-x64.tar.gz

  ![Step 6](images/step6.png)

7. Extract the contents of the file you downloaded using an extraction program (WinRAR, 7zip, etc.)
  ![Step 7](images/step7.png)

8. Use the extraction program once more on the generated .tar file and extract its contents.
  ![Step 8](images/step8.png)

9. This will generate a folder named `jre1.8.0_221`

  ![Step 9](images/step9.png)

10.  You can delete the files named `EFSA-TSE-data-submission-tool-installer-win-64bit.zip`, `jre-8u221-windows-x64.tar.gz` and `jre-8u221-windows-x64.tar`. At the end of the process, your main folder should contain 5 folders (app, config, jre1.8.0_221, logs, temp), as well as the TSE.exe file: 

  ![Step 10](images/step10.png)
11. If you downloaded the 32-bit version, rename the existing folder to `jre1.8.0_221_x86` and delete the files named `jre-8u221-windows-i586.tar.gz` and `jre-8u221-windows-i586.tar`. At the end of the process, your main folder should contain 5 folders (app, config, jre1.8.0_221_x86, logs, temp), as well as the TSE.exe file: 

12. Launch the `TSE.exe` to get the latest version of the TSE tool.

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
