Welcome to the WCTCInnovaIT2017Competition wiki!

This documentation covers the inner working of the WCTCInnovaIT2017Competition Journaling App.

Pages:
calendar.html
settings.html
journal.html

Sections:
IndexDB/Dexie.js
TinyMCE.js
cordova-plugin-file
cordova-plugin-jc-googledrive
cordova-plugin-app-event
cordova-plugin-network-information
de.appplant.cordova.plugin.local-notification

common.js - contains the 'common' object which houses the functions for database access, setting the theme, setting the language, the initialize function array, etc...

connector.js - contains functions which add event listeners to the right elements. This file is suppose to separate the logic from the implementation.

notifications.js - 
