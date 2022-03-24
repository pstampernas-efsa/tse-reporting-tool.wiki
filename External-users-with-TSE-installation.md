## Manual Actions
EFSA has released a new installer for the TSE reporting tool
due to [security issues](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-44832) associated with the log4j library of Java and [license issues](https://www.oracle.com/downloads/licenses/javase-license1.html) for Oracle Java SE, we can no longer distribute the JRE with the external installer.
Due to the above issues we suggest
you to reinstall the application and follow the whole process again.

In order to avoid losing the information
already locally stored in the tool, follow the steps below:

### Download the latest installer and Java
  - Find the folder where the TSE tool is currently installed (see [instructions](#find-your-tse-installation-folder) below if you don’t know how) and in this folder:

  ![Step 1](images/step1.png)

  - Download the latest installer zip file, depending on whether you are using the 32-bit or 64-bit version:
      - If `jre1.8.0_221` folder download **[64-bit](https://github.com/openefsa/tse-reporting-tool/releases/latest/download/EFSA-TSE-data-submission-tool-installer-win-64bit.zip)**
      - If `jre1.8.0_221_x86` folder download **[32-bit](https://github.com/openefsa/tse-reporting-tool/releases/latest/download/EFSA-TSE-data-submission-tool-installer-win-32bit.zip)**
      
    ![Step 2](images/step2.png)

  - Delete the `TSE.exe` file and `jre1.8.0_221` or `jre1.8.0_221_x86` folder:

    ![Step 3](images/step3.png)
  - Extract the contents of the zip file

    ![Step 4](images/step4.png)
  - Select **Yes to All**

    ![Step 5](images/step5.png)

    and the result will be:

    ![Step 5 final](images/step5final.png)

  - Download **jre1.8.0_221** or **jre1.8.0_221_x86**. To do that, open the [**Oracle create account**](https://profile.oracle.com/myprofile/account/create-account.jspx) webpage,
  to create an Oracle account and log in.
  ![Create your Oracle Account](images/create-your-oracle-account.png)
  - Next, navigate to the
  [Java SE 8 Archive Downloads (JDK 8u211 and later)](https://www.oracle.com/java/technologies/javase/javase8u211-later-archive-downloads.html)
  - Search inside the page for the
  `Java SE Runtime Environment 8u221`
  ![Oracle JRE 8u221 download](images/oracle-jre-8u221-download_Marked.png)
  - Once you find it, download the appropriate version
    - **32-bit** `jre-8u221-windows-i586.tar.gz`
    - **64-bit** `jre-8u221-windows-x64.tar.gz`
  - Accept the license agreement
  ![Oracle JRE 8u221 download - License Agreement](images/oracle-jre-8u221-download-license-lightbox_Marked.png)
   - If the webpage prompts you to enter your credentials, do so.
  The download should start, afterwards, automatically.
  - Copy the file
  from the folder where you downloaded it,
  into your EFSA TSE Reporting Tool folder.
  ![Step 6](images/step6.png)
  - Using a file extraction program (WinRAR, 7zip, etc.),
    - Extract the contents of the file you downloaded
      - `jre-8u221-windows-i586.tar.gz` or
      - `jre-8u221-windows-x64.tar.gz`

  ![Step 7](images/step7.png)
      - The extraction process will create a `.tar` file
    - Again, use the extraction program on the `.tar` file
    and extract its contents

  ![Step 8](images/step8.png)
      - This will generate a folder named `jre1.8.0_221`

  ![Step 9](images/step9.png)
      - You can delete the files named `EFSA-TSE-data-submission-tool-installer-win-64bit.zip`, `jre-8u221-windows-x64.tar.gz`
      and `jre-8u221-windows-x64.tar`. The final result
      will be:

  ![Step 10](images/step10.png)
      - If you downloaded the 32-bit version,
      rename the folder to `jre1.8.0_221_x86` and delete the files
      named `jre-8u221-windows-i586.tar.gz`
      and `jre-8u221-windows-i586.tar`. The final result
      will be:

  ![Step 11](images/step11.png)
  - **File extraction program**:
  Required to extract the content of
  the TSE Reporting Tool and
  Java SE file,
  named
   - *jre-8u221-windows-i586.tar.gz* or
   - *jre-8u221-windows-x64.tar.gz*
  (e.g. 7zip, WinRAR etc.)

  - Launch the `TSE.exe` to get the latest version of the TSE tool.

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
