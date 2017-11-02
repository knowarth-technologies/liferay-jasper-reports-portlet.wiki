# **Jasper report Plug-in**
Jasper report is most popular open source reporting engine. Keeping that in mind, KNOWARTH has created “Jasper Report” a flexible plug-in that can be customized to meet various organizational requirements.

### **Problems:**
* Report Admin portlet in Liferay is sensitive and users need to navigate different pages in order to upload and download reports with jrxml files. 
* Manually adding Keys and type of parameters increase possibility of errors in reports.
* Visibility of all the definitions of based on permissions is challenging.

### **Solution:**
* Jasper Report Plug-in is configurable to choose between definitions based upon role’s view permission.
* Parameters will be fetched automatically from the jrxml file and it will generate input elements based on selected jrxml so we don’t have to add key and type of parameters manually.
* Jasper report plug-in is user-friendly because from single page we can generate, download and Preview report.
* Jasper Report Plug-in is accessible to any user, even if user don’t have a any role or permissions. Admin has to add jrxml definition from Configuration.

### **Steps for easy Configuration:**

**Step 1**:  Please download lpkg or jar files of Liferay reports plugin from below URL [https://web.liferay.com/marketplace/-/mp/application/15100467](https://web.liferay.com/marketplace/-/mp/application/15100467)

**Step 2:** Copy the downloaded lpkg or jar files into deploy folder of liferay tomcat.

![](https://github.com/knowarth-technologies/liferay-jasper-reports-portlet/blob/master/Images/First.png)

**Step 3:** Disable Expose global from Control Panel -> System Setting  ->  Foundation  -> JavaScript Loader .

![](https://github.com/knowarth-technologies/liferay-jasper-reports-portlet/blob/master/Images/Second.png)

**Step 4:** Copy the Jasper Report Jars file in deploy folder of Tomcat Application Server.
1. jasper-report-api.jar
2. jasper-report-impl.jar
3. jasper-report-web.jar

**Step 5 :** Now add definition from Configuration -> Report Admin -> Definitions.

![](https://github.com/knowarth-technologies/liferay-jasper-reports-portlet/blob/master/Images/Third.png)

![](https://github.com/knowarth-technologies/liferay-jasper-reports-portlet/blob/master/Images/Forth.png)

**Step 6:** Navigate to “Configuration” in Jasper Report plug-in , where you can select definition based on role’s view permission.

![](https://github.com/knowarth-technologies/liferay-jasper-reports-portlet/blob/master/Images/Fifth.png)

**Step 7:** After Selecting definition you can download and preview report.
![](https://github.com/knowarth-technologies/liferay-jasper-reports-portlet/blob/master/Images/Sixth.png)

### **NOTE :** 
   You can Preview report in case of only data not for charts and graphs.

### **Support:** 
   Please feel free to contact us on contact@knowarth.com for any issue/suggestions.You can report issues through Github issues.