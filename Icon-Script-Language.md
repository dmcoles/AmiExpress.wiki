
       In this new 4.0 release, acp has the new option of setting up all the
       directories and icons from scratch. So anyone even if they do not
       know  how to get a bbs going can have a default script file,
       (that we have provided in the s:dir of the main support disk), get
       there bbs up from just hitting the Setup Button on the ACP.
       What is so nice about this is that you guys who write doors or
       utilities for express, can create script files that will
       automatically create the directories, icons, and put your default
       commands in the icon automaticlly by the acp custom installer,
       just the way you want them, without wondering if the end user is
       installing your program correctly.  Now let me explain
       how this works:

       The script file provided will set up a default express. You can add
       or delete to your liking. We have it now so it will create a bbs
       in RAM: so be CAREFUL it will delete what you have already set up
       if you change the script to BBS:

       When you start the acp and it does not find any configured BBS ready
       to go, the acp will pop up a requestor asking you what file (script)
       you want to use. If you have the aeicon.config in your dh0:s dir,
       it will automatically configure a new bbs. The only thing you will
       need are the default icons that you found originaly in your storage
       dir. The setup procedure uses those icons to copy over, and then
       uses the information you (us) gave in the script file. Now you can
       change the icons the way you want, and the options you want in the
       icons. In the script file (aeicon.config) you will see an explanation
       of the options. I will not go into any more right now, but it is
       pretty much self explanatory, especially for you guys that program
       in C.
