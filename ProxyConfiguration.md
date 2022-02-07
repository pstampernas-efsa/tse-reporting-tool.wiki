![European Food Safety Authority](http://www.efsa.europa.eu/profiles/efsa/themes/responsive_efsa/logo.png)

# Proxy Configuration
The proxy configuration allows setting a customized proxy address which will be used by the TSE data reporting tool to open internet connections. Note that by default the tool does not use any proxy, therefore if a proxy is present in your network, you will receive a connection error, even if your machine is correctly connected to the internet. In this case the proxy configuration is needed.

Once the proxy is configured, the application can be launched (see [Installation](Tool-Installation), Launching the application Section).

## Manual Configuration
The proxy host name and port can be set in the _**EFSA-TSE-data-submission-tool-installer-win-64\config\proxyConfig.xml**_ file, which is contained in the directory where the application was installed (_**EFSA-TSE-data-submission-tool-installer-win-32\config\proxyConfig.xml**_ for 32-bit versions). This file contains the 3 entries in .xml format:

* set the _**Proxy.Mode**_ property to MANUAL
* put inside the _**Proxy.HostName**_ property the host name or the IP address of your proxy
* put inside the _**Proxy.Port**_ property the port which is listened by your proxy (in most of the cases this is 8080)

The final configuration should appear as following:

    <entry key="Proxy.Mode">MANUAL</entry>
    <entry key="Proxy.HostName">your.proxy.hostname</entry>
    <entry key="Proxy.Port">yourport</entry>

## Automatic Configuration
It is also possible to set the _**Proxy.Mode**_ property to AUTO. In this case, other settings will be ignored and the tool will try to identify proxy settings automatically.

## No proxy 
If the _**Proxy.Mode**_ property is set to NO_PROXY then the tool will not use any proxy. This is the default setting, but if you reached this page of the help, you probably have some connection issues.

## Changing proxy configuration after the first installation
It is necessary to configure the proxy the first time, by modifying the .xml file, in order to launch the tool correctly. However, once the application is launched, it is possible to configure the proxy also in the user interface. In particular, the proxy configuration can be accessed in the main menu by clicking the _**proxy configuration**_ button, as shown in the following image:


<p align="center">
    <img src="images/proxyConfiguration.png" alt="Image"/>
</p>


This will open another window which allows editing the proxy settings.


<p align="center">
    <img src="images/proxyConfigurationDialog.png" alt="Image"/>
</p>


This reflects the logic explained in the previous sections. For example, it is possible to set the proxy to manual setting in order to manually put the address and port of the proxy.

Once the configuration is completed, press first _**Test connection**_ to check if the application can connect or not and then _**Save**_ to save the configuration.

<p align="right">
   <a href="Report-Definition" align="right">Next</a>
</p>
<p align="right">
   <a href="Settings">Previous</a>
</p>