Links:
* LibCal Checkout Page
  * Public: https://muohio.libcal.com/equipment
  * Library Staff: https://muohio.libcal.com/reserve/StaffAdobeCC
  * Admin: https://muohio.libcal.com/admin/equipment
* SoftwareCheckout Update Link: https://ulblwebt03.lib.miamioh.edu:9000/
* DAM tool (campus LDAP): https://community.miamioh.edu/directory-accounts/
  * search for "patron" to find lists related to library patron permissions lists
* Adobe user management API documentation: https://adobe-apiplatform.github.io/umapi-documentation/en/
* Adobe Admin Console: https://adminconsole.adobe.com/overview
  * Documentation: https://helpx.adobe.com/enterprise/managing/user-guide.html
* Adobe Developer Console: https://console.adobe.io/projects
  * Manage API keys and Certs
  * certs expire once a year -- next one expires February 15, 2024
  * to upgrade the certs:
    * In the developer console, navigate to the keypairs:
      * First, make sure you're using the institutional user ("Miami University", no the individual user -- if you see your own email address in the top right corner of the menu bar, pull it down to select the institutional user)
      * In the top menu go to "Projects" and select the relevant project ("Miami Users") 
      * In the left hand menu, select "Service Account (JWT)" and scroll to the bottom of the page where it lists a "Public Key / Expiration Date" for the current keypair. 
    * Generate a public/private keypair. This will download a zip file containing `certificate_pub.crt` & `private.key` 
    * backup the existing versions of those files in the `certs/` folder
    * scp or otherwise transfer the newly generated files to the `certs/` folder overwriting the old versions
    * delete the old key pairs from the Adobe Console to keep it from sending more messages about how you're about to run out of time.

 
* Miami instance deployed to: ulblwebp11:/opt/SoftwareCheckout/