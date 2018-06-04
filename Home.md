Welcome to the CC-B wiki!

How To Create A New Multi-Tab Portal Using Configuration Tools (Doc ID 1356225.1) 


Applies to: 
 Oracle Utilities Mobile Workforce Management - Version: 2.0.1.4 and later   [Release: 2.0 and later ]
Oracle Utilities Framework - Version: 2.2.0 to 4.1.0   [Release: 2.2 to 4.1]
Information in this document applies to any platform.

Goal
 How do you create a new Portal with additional Tabs in MWM?

Solution
 The creation of a new Portal with additional Tabs can be accomplished through the use of Configuration Tools. 
The following steps can be used to create Multi-tab Portal metadata manually in Framework versions 2.2.x and 4.0.x.


Perform steps 1-3 using the on-line application:

 1. Create new Standalone Portal (or use existing one). E.g. ZZMAIN is your standalone portal. All zones for this portal will appear on the main tab. 

 2. Create new Tab Page Portal. E.g. ZZTAB2 is your tab page portal that will be rendered next to the main tab. 

 3. Create new work field (or use existing one) for the tab page portal label. For this field name follow the naming convention: the portal code with “_T_LBL”. E.g. ZZTAB2_T_LBL in our example. 

Create additional multi-tab portal metadata in steps 1-4:

 1. In CI_MD_PRG_COM table create new record for the tab page portal program component.
•PROG_COM_ID value is exactly the same as your tab page portal code, i.e. ZZTAB2 in our      example. 
•LOC_ID value is F1_SYSGEN. 
•PROG_COM_NAME value is exactly the same as your tab page portal code, i.e. ZZTAB2 in our example. 
•TMPL_CD value is UIXPP. 
•VERSION value. 
•OWNER_FLG value. 
 Note that this step may also be performed via the AWB. 

 2. In CI_MD_NAV table create navigation key record for the tab page portal program component. 
•NAVIGATION_KEY is exactly the same as your tab page portal code, i.e. ZZTAB2 in our example. 
•PROG_COM_ID value is the value of your tab page portal prog com id created in prog com table, i.e. ZZTAB2 in our example. 
•URL_LOC_FLG value is SYST. 
•VERSION value. 
•OWNER_FLG value. 
 Note that this step may also be performed via the on-line application. 

 3. In CI_MD_PRG_VAR table create new record for the tab page portal template variable. 
•PROG_COM_ID value is the value of your tab page portal prog com id created in prog com table, i.e. ZZTAB2 in our example. 
•VAR_NAME value portalName. 
•VAR_SEQ_NUM value 0. 
•VAR_VALUE value is exactly the same as your tab page portal code, i.e. ZZTAB2 in our example. 
•VERSION value. 
•OWNER_FLG value. 

 4. In CI_MD_PRG_TAB table create new record to link the standalone portal program component to the tab page portal navigation key. 
•PROG_COM_ID value is your standalone portal prog com id that is stored in CI_PORTAL. This value is the same as your standalone portal code with “TM” suffix.E.g. ZZMAINTM in our example. 
•TAB_NAME value is your tab page portal code, i.e. ZZTAB2 in our example. 
•SEQ_NUM value is ‘20’ in our example. For the 3rd and 4th tabs it will be ‘30’, ‘40’, etc. Do not enter value ‘10’, this value is reserved for the main page. 
•URL value is NONE. 
•LABEL_FLD_NAME value is your work field name created in step 3. E.g. ZZTAB2_T_LBL is our example. 
•NAVIGATION_KEY value is your tab page portal navigation key created in step 2. 
•VERSION value. 
•OWNER_FLG value.
 
 
