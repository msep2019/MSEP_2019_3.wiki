# Description of the SoSSec log files

Here is a snippet of the logfiles generated using the SoSSec simulation tool when applying the
method on a smart building case study:

![](https://lh3.googleusercontent.com/Ne-9_ZaE58sb20j3AvTQZK_z01Zs-7lMv-nRAesBR-7ckDXt8mdbcjNz-m6ihm3YCO-zwya264THuPj0ghrNA_Ha1fUuFljVN_DHUlLARvzhHd8m-O03k3W7rt1VviMjgYjKOEK56gg=w2400)

The figure exhibits a snippet of the log files containing the AHMS secure architecture
execution results. We can see:

* The agents, their behaviors and interactions, in particular the BMS, Lighting and
SmartGrid agents ;
* The triggered vulnerabilities, such as WeakAuthentication, DirectoryTraversal,
PrivilageEscalation and CrossSiteScripting;
* The pre-post conditions matching that triggered the vulnerabilities (security
breaches) such as AccessPasswordInformation, RemoteAccess and BypassAuthentication;
* The agent behaviors/CSs operations to which these vulnerabilities are related, in
particular manageEnergy and automaticControlHVAC.

![](https://lh3.googleusercontent.com/ieR-Q54lswMkjYteAOV8CNRMn5rjvwlYdTFE-kcyuwj0MmVKDtdm64jva19MOpMTccRT7VAmELxAdhdS7VuxQ9TKUgAPnx-qwZNsB-LxsgYwWLw-hlwVKfp8V-vnC7k7UbP17ZWa6os=w2400)

This is another figure showing the sequence of triggered vulnerabilities (WeakAuthentication,
PrivilageEscalation and CrossSiteScripting) due to the CSs interactions. In the same way, the
other post-conditions DecodePasswords and ControlSystem of the triggered vulnerability
PrivilageEscalation; and InjectArbitraryScript post-condition of the activated vulnerabilities

DirectoryTraversal and CrossSiteScripting could match the post conditions of other pre-
condition vulnerabilities forming several other possible cascading attacks.

The main idea is to automatically identify these main elements in the simulation log files
and from these information, built a visual feedback similar to the following one:

![](https://lh3.googleusercontent.com/2dh4HJqRZPG7_u2uBwz62YUtxYPSpjHoh51i3_SD5H74uywYHTE-llIjxf0KsXwCoVYyAspMAakVh3K603qrLdIdssbPAwVr65bLpOmj-E_PHcmN2xjjzJTVRSXz-QQ3-SHNw9UGLGU=w2400)

This visual feedback should be automatically generated using the existing SoSSec
modeling tool (in the form of an activity diagram with the appropriate concepts).