## Paid Memberships Pro

**Author:** Stranger Studios  
**Author URL:** http://www.strangerstudios.com/  
**WordPress.org URL:** https://wordpress.org/plugins/paid-memberships-pro/  
**GitHub URL:** https://github.com/strangerstudios/paid-memberships-pro  
**Version:** 1.7.15.2

Several people have informed about support for the "Paid Memberships Pro" in the "Pronamic iDEAL" plugin. In response Pronamic explored the possibilities to support "Paid Memberships Pro" in the "Pronamic iDEAL" plugin. Unfortunately we must conclude that Pronamic currently can't add support for the "Paid Memberships Pro" plugin to the "Pronamic iDEAL" plugin.

The main reason for this is that the "Paid Memberships Pro" currently doesn't allow plugins like the "Pronamic iDEAL" plugin to add new gateways. The available gateways in the "Paid Memberships Pro" are built-in and can not be extended from another plugin. There is also no documentation for developers to add new gateways. Below a few links to related code:

* https://github.com/strangerstudios/paid-memberships-pro/blob/v1.7.8.2/adminpages/paymentsettings.php#L152-L171
* https://github.com/strangerstudios/paid-memberships-pro/blob/v1.7.8.2/adminpages/orders.php#L443-L459
