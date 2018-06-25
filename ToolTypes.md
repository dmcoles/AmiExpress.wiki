To run AmiExpress you need a lot of ICONS contained in differentdirectories. These ICONS contain much of information to run /X.

This Information are stored as TOOLTYPES. Now I will list for you all needed ICONS and the TOOLTYPES for it. To change the configuration of your BBS you should click on the icon and go with the right mousebutton to the workbench menu to view the information of the ICON. There you will find the TOOLTYPES to configurate your personal AmiExpress. For more information look at the example icons on disk.

* [ACP.INFO](#acpinfo)
* [ACCESS.INFO](#accessinfo)
* * [ACS.\<level\>.INFO](#acslevelinfo)
* * [AREA.\<AXSName\>.INFO](#areaaxsnameinfo)
* * [PRESET.\<x\>.INFO](#presetxinfo)
* [COMMANDS <Directory>](#commandsdirectory)
* * [BBSCmd.INFO](#bbscmdinfo)
* * * [Module.INFO](#moduleinfo)
* * [SYSCmd.INFO](#syscmdinfo)
* * * [Module.INFO](#moduleinfo)
* * [ConfxCmd.INFO](#confxcmdinfo)
* * * [Module.INFO](#moduleinfo)
* * [NodexCmd.INFO](#nodexcmdinfo)
* * * [Module.INFO](#moduleinfo)

* [COMPUTERLIST.INFO](#computerlistinfo)
* [\<CONF\>.INFO](#confinfo)
* [CONFCONFIG.INFO](#confconfiginfo)
* [DRIVES.INFO](#drivesinfo)
* [FCHECK\<Directory\>](#fcheckdir)
* [NAMESNOTALLOWED.INFO](#namesnotallowedinfo)
* [NODE(x)\<Directory\>](#nodedir)
* [NODE(x).INFO](#nodeinfo)
* [PROTOCOLS\<Directory\>](#protocolsdir)
* [SCREENTYPES.INFO](#screentypesinfo)
* [STORAGE\<Directory\>](#storagedir)

### ACP.INFO
This ICON only represents the definition to ACP, and required data for the BBS to operate and locate the other definition files.

| Tooltype                       | Description                                                         |
|------------------------------- |-------------------------------------------------------------------- |
| ACPFONT=\<font\>               | Tell ACP what font you would like to have. IE: ACPFONT=cleanibm.font |
| BACKUP.\<numb\>=\<file\>       | tells ACP to make backup from a specified file. A history of 5 backups will be made.\<numb\> is number occurrence of this tooltype. |
| BBS_NAME=\<name\>                | Specifies the name of your BBS.
| BBS_STACK=\<stack\>              | Specifies the STACK number of your System.
| BBS_LOCATION=\<dir\>             | Specifies the location of all BBS main files. This directory will be the directory where the Node(x) directories should be. Along with all of the .DEF files. If the location is a directory, then the directory name must have trailing '/' when specified in the tooltype. |
| BUTTON_NAME.<numb>= | defines the name of the specified button, the <numb> can range from 1-15. |
| BUTTON_COMMAND.<numb> | defines the command to be executed when this button is selected, <numb> can range from 1-15.
| BBS_GEOGRAPHIC=\<geo\> | Specifies the Geographic Location of Your BBS this will be mentioned in the LOGON Sequence...|
| CREDIT_BY_KBYTES   | This allows the sysop to make xpress keep track of credits, (files) by Kbytes instead of Bytes.|
| ICONFIED  | Will toggle ACP to start ICONFIED or not |
| ICONIFY.LEFTEDGE=\<left\>  | tells ACP the number of pixels from the left edge of the screen to place the ICONFIED window. |
| ICONIFY.TOPEDGE=   | tells ACP the number of pixels from the top edge of the screen to place the ICONFIED window. |
| LONG_WHO           | This tooltype will provide a separator between each node listed in the WHO command.|
|  MULTICOM_PORT      | If this tooltype is placed the MULTICOM PORT of AmiExpress is turned on for multinode systems. |
|  NEW_ACCOUNTS=APPEND | This tells ACP to ADD new User to the End of the Databases. |
|  NODE\<x\>_LOCATION=\<loc\>  | This lets you specify the location of a given node |
|  NODEx_NAME=\<string\> | This lets you specify a name for your node, the default is the same as the BBS_NAME |
|  NODEx_SYSOP=\<string\> | This lets you have a different SYSOP per node, this should effect comment to SYSOP and paging the SYSOP. The default is BBS_SYSOP. |
|  NODES=\<n\>        | Tells ACP how many Nodes you have |
|  NUTTON_NAME.<numb>=\<name\> | defines the name of the specified nutton, the \<numb\> can range from 1-15. |
|  NUTTON_COMMAND.\<numb\>=\<cmd\> |defines the command to be executed when this nutton is selected, \<numb\> can range from 1-15. All NUTTONS will be passed the selected NODE number as a command line argument.
|  PRIORITY=\<numb\>   | Specifies the taskpriority for ACP to run. |
|  RESTRICT.\<numb\>=  | tells ACP to place a filenote on the specified file. This prevents users from viewing or downloading the restricted files. |
| SHORT_DONOTMOVE   | if this tooltype is placed, then if the '/X' gadget is selected your ACP window will not move.|
|  SYSOP_NAME= \<name\> | Specifies your name.|

### ACCESS.INFO
This ICON tooltypes specify the access defaults assigned to a users account when he/she logs on.

ACS.DEF.INFO ICON - These defaults can be used by using the ACS.OVERRIDE_DEFAULTS Option.

The following list are ICONS which should be placed in this directory to have ACCESS Levels,AREA Names & PRESETS for the User Accounts:

### ACS.\<level\>.INFO 
This ICON Must be placed in the ACCESS directory and it can be the USERNAME or the Accesslevel. i.e.: ACS.010, ACS.200, ACS.255, BYTEMASTER, USER

| Tooltype                       | Description                                                         |
|------------------------------- |-------------------------------------------------------------------- |
|  ACS.ACCOUNT_EDITING  | Gives Access to Account Editing. |
|  ACS.ATTACH_FILE      | Allows user to make a file attached to messages. |
|  ACS.BREAK_CHAT       | Allows user to break the sysopchat with CTRL-C. |
|  ACS.CONFFLAGS        | Allows user to use the CF command. |
|  ACS.CONFERENCE_ACCOUNTING |This will turn on the Conference Account for a User. So now you can define a Ratio for each Conference to each User. |
|  ACS.CREDIT_ACCESS    | Allows a user (co-sysop/sysop) to view CREDIT ACCOUNTS as long as they have ACCOUNT EDITING access. |
|  ACS.COMMENT_TO_SYSOP | Allows user to leave comment to SYSOP. |
|  ACS.DUPE_FILECHECK   | This will turn on the DUPE FILECHECKING after  the upload for the specified user. |
|  ACS.DOWNLOAD         | Allows user to download files. |
|  ACS.DISPLAY_USER_STATS | Allows user to view his/her status on the system. |
|  ACS.DELETE_MESSAGE   | Allows user to delete Messages. |
|  ACS.EDIT_DIRS        | Allows user to Edit catalogs of Files.|
|  ACS.EDIT_FILES       | Allows user to Edit Files in your BBS.|
|  ACS.EDIT_USER_INFO   | Allows a user to edit his/her account.|
|  ACS.EDIT_USER_NAME   | Allows user to change his/her handle.|
|  ACS.EDIT_USER_LOCATION | Allows user to change his/her location.|
|  ACS.EDIT_PHONE_NUMBER | Allows user to change his/her phone number.|
|  ACS.EDIT_PASSWORD    | Allows user to change his/her password.|
|  ACS.ENTER_MESSAGE    | Allows user to enter messages.|
|  ACS.EALL_MESSAGES    | Allows user to enter EMAIL to All user so that they are forced to read them. |
|  ACS.FULL_EDIT        | Allows User to use the FULL-SCREEN-EDITOR if one is located in the SYSCMD \<dir\>. |
|  ACS.FILE_LISTINGS    | Allows to view catalog of available files.|
|  ACS.FILE_EXPANSION   | Allows user to wildcard files.|
|  ACS.FREE_RESUMING    | Allows user the free resuming of partuploads.|
|  ACS.HIDE_FILES       | Prevents the user from seeing which files are being transferred via the WHO command and NEWCHAT (who).|
|  ACS.JOIN_CONFERENCE  | Allows user to Join a Conference.|
|  ACS.LIST_NODES       | Allows user to view the On-line Nodes.|
|  ACS.MAX_PAGES=\<numb\> | This will set the maximum number of pages allowed per session. If a user goes above this limit, then page sysop will be translated to Comment to Sysop. |
|  ACS.MCI_MESSAGE      | Allows user to write MCI Messages in the BBS. |
|  ACS.MODIFY_VOTE      | Allows the Sysop access to change or modify the information in the voting booth. |
|  ACS.NEW_FILES_SINCE  | Allows user to list recent catalog entries. |
|  ACS.OVERRIDE_DEFAULTS| OverRide access defined in the ACCESS Icon tooltypes above. |
|  ACS.OLM              | Allows users to send OLM, (Internal ONLINE Message sender), messages to ALL Nodes. |
|  ACS.OVERRIDE_CHAT    | Allows user to OverRide the /X chat flag and successfully page the SYSOP. |
|  ACS.OVERRIDE_TIMES   | Allows user to bypass the time restrictions placed on a Node.|
|  ACS.PAGE_SYSOP       | Allows user to page sysop. If the sysop page flag on express is turned off the user will be notified that you are not available. |
|  ACS.PUB_MSGFILES     | Allows user to upload a file into the MSGBASE and to make it automatically ATTACHED to (ALL) Users with "X"Option. |
|  ACS.PRI_MSGFILES     | Allows user to upload a file into the MSGBASE and to make it automatically ATTACHED to another user with "X" Option.|
|  ACS.QUIET_NODE       | Allows user to make himself invisible from other nodes by the "Q" command in Main Menu.|
|  ACS.READ_BULLETINS   | Allows user to read the normal Bulletins.|
|  ACS.READ_MESSAGE     | Allows user to read messages.|
|  ACS.RELOGON          | Allows user to make a RELOGON by pressing "RL" in the Main Menu Prompt.|
|  ACS.REMOTE_SHELL     | Allows user to gain access to the Remote Shell.|
|  ACS.SYSOP_READ       | Allows user to read mail, regardless of whose it is.|
|  ACS.SHOW_PAYMENTS    | Allows user to be able to see when there credit account will expire via the 'S' command.|
|  ACS.SYSOP_VIEW       | Allows user to view Files like a SYSOP.|
|  ACS.SYSOP_DOWNLOAD   | Allows user to make a SYSOPDOWNLOAD of any path.|
|  ACS.SYSOP_COMMANDS   | Allows user to make normal SYSOP Commands.|
|  ACS.ULSTATS          | Allows user to view number of new uploads since the last SYSOP LOGON.|
|  ACS.UPLOAD           | Allows user to Upload files.|
|  ACS.VOTE             | Allows user to vote in the voting booth.|
|  ACS.WHO_IS_ONLINE    | Allows user to view Nodes with "WHO" command.|
|  ACS.VIEW_A_FILE      | Allows user to view downloadable text files.|
|  ACS.XPR_RECEIVE      | Allows user to receive file with XPR Libraries.|
|  ACS.XPR_SEND         | Allows user to send files with XPR Libraries.|
|  ACS.ZIPPY_TEXT_SEARCH| Allows user to search the catalog for key items with the ONLINE search features of /X.|
|  ACS.ZOOM_MAIL        | Allows user to Zoom Mailing from some message.|

### AREA.\<AXSName\>.INFO
This ICON should be placed in the ACCESS dir. It defines the Access a user has to Conferences. The same name should be placed in the ACCOUNT EDITING at "AREA NAME"

| Tooltype                       | Description                                                         |
|--------------------------------|---------------------------------------------------------------------|
|  CONF.\<x\>            | Allows a user with that AREA NAME to join the specified conference you inserted at\<x\> |

### PRESET.\<x\>.INFO
Allows you to choose PRESETS for the Account editing over tooltypes. This ICON should be <x> = 1 - 8 placed in the  ACCESS directory.

| Tooltype                       | Description                                                         |
|--------------------------------|---------------------------------------------------------------------|
| PRESET.AREA=\<name\>   | Specifies the AREANAME for the UserAccess that the user has access to. |
| PRESET.ACCESS=\<numb\> | Specifies the Access for the Preset you want to set. |
| PRESET.CONFRJOIN=      | Specifies the Conference when a User is selected with this PRESET. Then he will automatically join this CONF in his next LOGON.
| PRESET.DAILY_BYTE_LIMIT= | Specifies the Daily Byte Limit for the Preset you want to set. |
| PRESET.RATIO_TYPE=   | Specifies the RatioType for the Preset you want to set.|
| PRESET.RATIO=<numb>  | Specifies the Ratio you want to have for the preset.|
| PRESET.TIME_LIMIT=   | Specifies the Time Limit for the Preset you want to set.|

### COMMANDS<Directory>
This ICON only represents a Directory. This Directory is required to be within the BBS: directory.

ABOUT: This directory will contain Module definitions for Modules that are in different directories and will now be listed,

### BBSCmd.INFO
This ICON only represents a Directory. This Directory is required to be within the COMMANDS directory.

ABOUT: This directory will contain Module definitions for Modules that are allowed to be executed globally throughout the BBS.

The following list are ICONS which can be placed in this directory:
* [\<module\>.INFO](#moduleinfo)

### SYSCmd.INFO
This ICON only represents a Directory. This Directory is required to be within the COMMANDS directory.

ABOUT: This directory will contain Module definitions for Modules that are allowed to be executed only from MCI Message/Textures or internal Module execution but not from Main Menu prompt.

The following list are ICONS which can be placed in this directory:
* [\<module\>.INFO](#moduleinfo)

### CONF\<x\>.INFO
This ICON only represents a Directory. This Directory is required to be within the COMMANDS directory.

ABOUT: This directory will contain Module definitions for Modules that are allowed to be executed only in that Conference you choose by changing <x>.

The following list are ICONS which can be placed in this directory:
* [\<module\>.INFO](#moduleinfo)

### NODE\<x\>.INFO
This ICON only represents a Directory. This Directory is required to be within the COMMANDS directory.

ABOUT: This directory will contain Module definitions for Modules that are allowed to be executed only in that Node you choose by changing <x>.

The following list are ICONS which can be placed in this directory:
* [\<module\>.INFO](#moduleinfo)

### \<module\>.INFO
This ICON defines a MODULE for /X. The Name of the \<module\> should be the same as the executing in MainMenu prompt, and should be in one of the three Directories.

1. BBSCmd     - Modules in this directory are allowed to be executed from any menu prompt or MCI text file.
2. SYSCmd     - Modules in this directory are only accessible by MCI text files and internal BBS operations.
3. CONF(x)    - Modules in this directory are allowed to be executed from conference (x) menu prompt or from any MCI text file in conference (x).
4. Node(x)    - Modules in this directory are allowed to be executed from node (x) menu prompts or from any MCI text file in Node (x).

| Tooltype                       | Description                                                         |
|--------------------------------|---------------------------------------------------------------------|
|  ACCESS= \<numb\>       | tells /X the access level required to run this module. This option is ignored for internal Module options. |
|  INTERNAL= \<command\>  | Specifies if you want to have this Module the same as a internal AmiExpress command. if you  choose this option you don`t need the following tool types.|
|  LOCATION= \<string\>   | Specifies the location of the Module.|
|  MULTINODE=\<YES\|NO\>  | tells /X if the module may be simultaneously accessed from other nodes.|
|  PASSWORD= \<string\>   | force the user to enter password before executing this module. |
|  PASS_PARAMETERS=\<res\> | This tooltype only takes effect if you use the INTERNAL tooltype as well, so the following result options are available:<BR>PASS_PARAMETERS=1 - This will tell express to not execute the internal command.<BR>PASS_PARAMETERS=2 - This will tell express to swap the customcommand with the internal command but retain the commandline pars.<BR>PASS_PARAMETERS=3 - This will do the same as the previous entry except will additionally tell express to redo the menu command from the top of the routines, which means that express will re-check the customcommands to see if anything meets the criteria.<BR>PASS_PARAMETERS=4 - This option will tell AmiExpress to bypass checking the BBSCmd modules. This option was primarily introduced to allow a sysop to invoke an INTERNAL command from a ConfXCMD and forcing it to bypass checking the BBSCmd directory for the INTERNAL command.|
 | PRIORITY= \<numb\>    | Let's you set the priority of the door. If you use PRIORITY=SAME, it will use the same Priority that express uses.|
 | QUICKMODE           | This simply tells AmiExpress not to run the Module in question if the user has logged onto the BBS using the QUICK LOGON option.|
 | STACK= \<numb\>        | tells /X the stacksize to use when launching this module. Default is 4096. |
 | TYPE= \<XIM \| AIM \| TIM \| IIM \| SIM \| MCI \> | tells /X which type of module it is to support:<BR>XIM = /X Standard Module<BR>AIM = Arexx Module (requires REXXDOOR in BBS:Utils directory)<BR>TIM = Traditional BBS Module (requires PARADOOR in the BBS:Utils directory)<BR>IIM = NO INTERFACE | This type of Module will SPAWN the specified MODULE and not wait on it to finish.<BR>SIM = Script BBS Module - This type will execute any normal BatchScript.<BR>MCI = MCI Commanding.|
|  TRAPON               | This makes LOGON Output go to a Log for Error Checking.|