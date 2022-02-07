# Update of TSE installer to 2.0.1 (February 7th, 2022)

## Manual Actions
EFSA has released a new installer for the TSE reporting tool
due to [security issues](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-44832)
associated with the log4j library of Java.
The security risks are considered unlikely
for the type of application like the TSE tool,
but we invite you to update the tool to the new version
that uses a secure version of log4j
at your earliest convenience.

<ins>**New users**</ins> that do not already have
the v2.0.0 of the tool already
installed and used,
can simply follow
the instructions in the [wiki](https://github.com/openefsa/tse-reporting-tool/wiki/External-users).

<ins>**Users that have already installed
the v2.0.0 but do not have any reports prepared for 2021**</ins>
could delete the currently installed tool
and follow again the installation instructions
from the [wiki](https://github.com/openefsa/tse-reporting-tool/wiki/External-users).

<ins>**Users that have already installed
and used the v2.0.0 to create 2021 reports**</ins>
could follow the installation process below
to avoid losing the information
already locally stored in the tool.

### Tool update for current users of v2.0.0
  - Download the latest zip file, depending on whether you are using the 32-bit or 64-bit version (see [instructions](#find-the-correct-tse-version-32-bit-or-64-bit) if you are unsure):
    - **[32-bit](https://github.com/openefsa/tse-reporting-tool/releases/latest/download/EFSA-TSE-data-submission-tool-installer-win-32bit.zip)**
    - **[64-bit](https://github.com/openefsa/tse-reporting-tool/releases/latest/download/EFSA-TSE-data-submission-tool-installer-win-64bit.zip)**
  - Extract the contents of the zip file
  - Find the folder where the TSE tool is currently installed (see [instructions](#find-your-tse-installation-folder) below if you don’t know how) and in this folder:
    - Delete the `TSE.exe` file
    - Copy and paste the `TSE.exe` file from the folder you unzipped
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

### Find the correct TSE version (32-bit or 64-bit)
If you are unsure if you have installed
the 32-bit or 64-bit version,
you can check it by accessing the folder
where the TSE tool is installed (instructions above)
and locate the folder
that starts with the letters “jre”.
  - If the folder's name ends in “x86”, you are using the **32-bit** version
  <p>
    <img src="images/TSE_Folder_32-bit_Marked.png" alt="TSE Folder 32-bit"/>
  </p>
  - Otherwise, you are using the **64-bit** version
  <p>
    <img src="images/TSE_Folder_64-bit_Marked.png" alt="TSE Folder 64-bit"/>
  </p>

Once you have retrieved
the information regarding
the version of your TSE tool,
please proceed with downloading the respective version,
by following the instructions provided
in the section [Tool update for current users of v2.0.0](#tool-update-for-current-users-of-v200).
