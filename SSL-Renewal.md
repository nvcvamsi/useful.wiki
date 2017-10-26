SSL Renewal on WAS/IHS
Date: 12 September, 2016.
Owner: Middleware Team
Author: Vamsi/Uday
2 | P a g e
1. Introduction...................................................................................................................................................................3
1.1 Purpose........................................................................................................................................................................3
1.2 Scope...........................................................................................................................................................................3
1.3 Assumptions.................................................................................................................................................................3
2. IHS SSL Renewal Procedure.........................................................................................................................................4
3. IHS Plugin SSL Renewal Procedure..............................................................................................................................7
4. WAS SSL Renewal Procedure.......................................................................................................................................8
3 | P a g e
1. Introduction
This document can be used to perform SSL renewal on WAS and HIS for Applications.
1.1 Purpose
The document outlines all the necessary steps to be followed for SSL Renewal on WAS and IHS.
1.2 Scope
This document to be followed by Middleware team.
1.3 Assumptions
User have basic knowledge of WAS and is able to sudo as wasadmin/ihsadmin
4 | P a g e
IHS SSL Renewal Procedure
Step Narrative and expected result.
1.1 Middleware Administrator Team perform this step
Log on to the IBM HTTP server per env your working and switch to ihsadmin user.
1.2 Middleware Administrator Team perform this step
Locate the httpd.conf file location for respective HTTP instance.
1) grep the httpd.conf file to locate KDB keystore location.
ihsadmin@sa44bsinsasweb01:/opt/IBM/ihs85/conf>grep -i kdb httpd.conf
KeyFile /opt/IBM/ihs85/keys/sa44bsinsasweb01.kdb
KeyFile /opt/IBM/ihs85/keys/sa44bsinsasweb01.kdb
1.3 Middleware Administrator Team perform this step
Set the environment variable LIBPATH to reference gskkit libraries
export set LIBPATH=%LIBPATH%:/opt/IBM/ihs85/gsk8/lib64
cd /opt/IBM/ihs85/gsk8/bin
1.4 Middleware Administrator Team perform this step
5 | P a g e
Use the gsk commands to list certificates in kdb
gsk8capicmd_64 -cert -list -expiry 3650 -db /tmp/sa44bsinsasweb01.kdb -pw *********
To get the details of the each certificate in KDB use the below command with respective Label.
gsk8capicmd_64 -cert -details -db /tmp/sa44bsinsasweb01.kdb -pw ****** -label SASPA
When there are many certificates in KDB to list which is default certificate use below command.
gsk8capicmd_64 -cert -getdefault -db /tmp/sa44bsinsasweb01.kdb -pw *********
1.5 Middleware Administrator Team perform this step
Recreate certificate request (CSR) for those certificates going to expire shortly.
gsk8capicmd_64 -certreq -recreate -target /tmp/SASPS.csr -db /tmp/sa44bsinsasweb01.kdb -pw ****** -label SASPA
1.6 Middleware Administrator Team perform this step
1) Go to the crypto tool where we can submit Generated certificate request to get CA signed certificate.
https://vshare.eu.visa.com/sites/itsecurity/itsam/SitePages/SSLCertificateRequest.aspx
2) Please download and complete CRF Form. Certificate and CRF From details both should match. Attach
the CRF Form to the mail and send it to itsra@visa.com. ITSRA team will process and return the signed certificate in 3 – 5
working days or will respond back in case of any query
6 | P a g e
1.7 Middleware Administrator Team perform this step
1) After receiving signed certificate from CA through crypto tool use the gsk commands to renew The certificate in respective kdb
and add the signer , intermediate certificates
export set LIBPATH=%LIBPATH%:/opt/IBM/ihs85/gsk8/lib64
cd /opt/IBM/ihs85/gsk8/bin
Add signer (root) certificates.
gsk8capicmd_64 -cert -add -file /tmp/vica4.cer -db /tmp/sa44bsinsasweb01.kdb -pw ***
Renew personal certificate
gsk8capicmd_64 -cert -receive -file /tmp/SASP.cer -db /tmp/sa44bsinsasweb01.kdb -pw **
1.8 Middleware Administrator Team perform this step
export set LIBPATH=%LIBPATH%:/opt/IBM/ihs85/gsk8/lib64
cd /opt/IBM/ihs85/gsk8/bin
1) If certificate is default before renewal then set the certificate to default after renewal.
gsk8capicmd_64 –cert -setdefault -db /tmp/sa44bsinsasweb01.kdb -pw ** –label label name
7 | P a g e
IHS Plugin SSL Renewal Procedure
2 Middleware Administrator Team perform this step
IBM HTTP Plug-in configuration SLS certificate Renewal
2.1 Middleware Administrator Team perform this step
Log on to the IBM HTTP server per env your working and switch to ihsadmin user.
2.2 Middleware Administrator Team perform this step
Locate the plug in kdb file through httpd.conf file.
ihsadmin@sa44bsinsasweb01:/opt/IBM/ihs85/conf>grep -i plug httpd.conf
LoadModule was_ap22_module /opt/IBM/ihs85/Plugins/bin/64bits/mod_was_ap22_http.so
WebSpherePluginConfig /opt/IBM/ihs85/Plugins/config/webserver1/plugin-cfg.xml
/opt/IBM/ihs85/conf>grep -i kdb /opt/IBM/ihs85/Plugins/config/webserver1/plugin-cfg.xml
<Property Name="Keyfile" Value="/opt/IBM/ihs85/Plugins/config/webserver1/plugin-key.kdb"/>
<Property Name="keyring" Value="/opt/IBM/ihs85/Plugins/config/webserver1/plugin-key.kdb"/>
<Property Name="keyring" Value="/opt/IBM/ihs85/Plugins/config/webserver1/plugin-key.kdb"/>
8 | P a g e
<Property Name="keyring" Value="/opt/IBM/ihs85/Plugins/config/webserver1/plugin-key.kdb"/>
2.3 Middleware Administrator Team perform this step
After locating plug-in Plug-in kdb file repeat the steps from step 1.4 to 1.8 in above.
2.4 Middleware Administrator Team perform this step
Restart IHS Instance to reflect SSL renewal .
WAS SSL Renewal Procedure
3 Middleware Administrator Team perform this step
WebSphere Application Server SSL certificate Renewal Process
Log on to the either DMGR or App server per env your working and switch to wasadmin.
3.1 Middleware Administrator Team perform this step
1. Logon to the WebSphere Application Server administrative console. Example https://*************:10002/ibm/console/
Go to Security  SSL certificate and key management > Key stores and certificates and you will see the below window
Below window list all the ssl configuration at different scope cell and node level
9 | P a g e
3.2 Middleware Administrator Team perform this step
Go to SSL certificate and key management > Key stores and certificates > NodeDefaultKeyStore > Personal certificates
10 | P a g e
Click on the respective certificate which is going to expire shortly by checking expiration column.
3.3 Middleware Administrator Team perform this step
Personal certificates
11 | P a g e
Follow the highlighted green marked column to know the Issued Authority of current personal certificate.
If Issued By has CN value to LPAR name then it is Self-signed certificate else value is third party
Certification Authority like VICA4, VICA2 ...etc.
Self-signed certificate
12 | P a g e
Certification Authority Issued by Certificate (CA is Visa Informational Certification Authority)
13 | P a g e
3.4 Middleware Administrator Team perform this step
Please follow below steps to renew self-signed certificate.
Go to SSL certificate and key management > Key stores and certificates > CellDefaultKeyStore > Personal certificates
Click on Self-signed certificate Under create option.
14 | P a g e
3.5 Middleware Administrator Team perform this step
Complete the mandatory fields Alias, CN and validity Period .default values will be populated to Keysize, Signature Algorithm and
Validity Period. These default values allow us to change as for requirement.
After click on Apply and submit the request.
15 | P a g e
3.6 Middleware Administrator Team perform this step
Select the certificate which is going to expire in list and click on Replace button which will
16 | P a g e
Direct you to another page where it will have list certificates.
.
3.7 Middleware Administrator Team perform this step
Please select the self-signed certificate that you have created from the list Replace with.
Do not tick any check leave it as it is.
17 | P a g e
We have successfully renewed self-signed certificate.
3.8 Middleware Administrator Team perform this step
Go to SSL certificate and key management > Key stores and certificates > CellDefaultKeyStore > Personal certificates and verify
renewed certificate expiration dates to confirm.
18 | P a g e
3.9 Middleware Administrator Team perform this step
Steps to create a Certificate Signing Request (CSR)
1. Logon to the WebSphere Application Server administrative console. Example https://10.165.185.112:10002/ibm/console/
19 | P a g e
3.10 Middleware Administrator Team perform this step
1. Expand the security tab on the left hand side, click on SSL certificate and key management > Key stores and certificates
20 | P a g e
3.11 Middleware Administrator Team perform this step
Click on the required keystore, for example CellDefaultKeyStore
21 | P a g e
3.12 Middleware Administrator Team perform this step
1. Click on the Personal certificate requests tab on the right hand side
22 | P a g e
3.13 Middleware Administrator Team perform this step
1. Click on New tab
23 | P a g e
3.14 In the following screen fill all the certificate details as seen in below example
File for certificate request - Provide a location to hold the CSR file
Provide a Key Label (Ensure you remember this)
Fill in the b
CN = sa44bsinsasweb01.eu.visa.net
OU = MIDDLEWARE:SASPA01:PROXY
O = VISA EUROPE
C = GB
S = Hampshire
L = RPC1
24 | P a g e
1. Once you click on Apply/OK button the CSR will be generated and stored in the given path.
2. Upload this CSR details in the VICA URL to apply for the corresponding certificate.
3.15 Receiving the VICA signed certificate and importing into Key Store
Save the VICA Root, Intermediate and personal certificate from the CA as a *.cer file on the server and note down the path
25 | P a g e
3.16
1.Open the WebSphere Application Server administrative console. Example https://10.165.185.112:10002/ibm/console/
2. Open the SSL certificate and key management > Key stores and certificates > CellDefaultTrustStore > Signer certificates
26 | P a g e
3.17
3. Click on Add button
27 | P a g e
3.18
28 | P a g e
Enter the alias and file name, leaving the Data Type default - Base64 encoded - ASCII data.
Add both Root and intermediate certificates in the similar way (If Signers are already present then this step should be skipped) and
click on Apply
5. Once signers are installed, go to SSL certificate and key management > Key stores and certificates > CellDefaultKeyStore > Personal
certificates
6. Click Receive from a certificate authority
7. Enter Certificate file name, Leave the Data Type as the default - Base64 encoded - ASCII data, Click Apply
8. Select the certificate alias to import.
9. Click OK.
10. Click Save to save the changes to the WebSphere Application Server master configuration.
11. Click SSL certificate and key management > Key stores and certificates > CellDefaultKeyStore > Personal certificates
12. Select the corresponding old certificate, click on repalce and select the new certificate to be replaced with.
13. Repeat steps 5 to 12 for all available nodes (if the nodes use a separate certificate)
14. Restart complete WAS environment and verify.
29 | P a g e
4 CA Signed certificate can be performed using CLI also
4.1 Log in to the respective LPAR. After logged in go to the Cell Config Root directory. Locate the keystore file the from security.xml using
below commands.
After located key store file at cell and Node level list the certificates in keystore using tolls like keytool, gkskit or ikeyman.
Example: /var/was85/profiles/SASQA01_dmgrProf/config/cells/sa44bsqa1sasapp01Cell01
location="${CONFIG_ROOT}/cells/sa44bsqa1sasapp01Cell01/key.p12
location="${CONFIG_ROOT}/cells/sa44bsqa1sasapp01Cell01/nodes/SASQA01_asrv1Mnode/key.p12
Note: decrypt the password for keystore using WebSphere password decoder online tool.
wasadmin@sa44bsqa1sasapp01:/var/was85/profiles/SASQA01_dmgrProf/config/cells>cd sa44bsqa1sasapp01Cell01
wasadmin@sa44bsqa1sasapp01:/var/was85/profiles/SASQA01_dmgrProf/config/cells/sa44bsqa1sasapp01Cell01>ls -lrt secu*
-rwxr-xr-x 1 wasadmin wasgroup 51862 21 Aug 21:30 security.xml
/var/was85/profiles/SASQA01_dmgrProf/config/cells/sa44bsqa1sasapp01Cell01>grep -i jks security.xml
/var/was85/profiles/SASQA01_dmgrProf/config/cells/sa44bsqa1sasapp01Cell01>grep -i p12 security.xml
<keyStores xmi:id="KeyStore_1" name="CellDefaultKeyStore" password="{xor}CGsMDwgb" provider="IBMJCE"
location="${CONFIG_ROOT}/cells/sa44bsqa1sasapp01Cell01/key.p12" type="PKCS12" fileBased="true" hostList=""
description="Default key store for sa44bsqa1sasapp01Cell01" usage="SSLKeys" managementScope="ManagementScope_1"/>
<keyStores xmi:id="KeyStore_1380534957756" name="NodeDefaultKeyStore" password="{xor}CGsMDwgb" provider="IBMJCE"
location="${CONFIG_ROOT}/cells/sa44bsqa1sasapp01Cell01/nodes/SASQA01_asrv1Mnode/key.p12" type="PKCS12"
fileBased="true" hostList="" description="Default key store for SASQA01_asrv1Mnode" usage="SSLKeys"
managementScope="ManagementScope_1380534957756"/>
Once you have located all the key store which is using by application server raise the certificate request(CSR).
Please follow steps from Step 1.4 to step 1.8 in IHS Renewal process to renew signed certificate in each keystore which we have
located using security.xml file.