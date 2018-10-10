Welcome to the Cron_job wiki!
Schedule at a particular time
CRON
Unix commands to edit, remove commands (to be used at the unix command line)
-	crontab –e  :  Used to edit command.
-	crontab –r   :  Used to remove the entire command

The command to be used in the crontab

[* * * * *]1 cd /DATA/home/sasadm; ./.profile; cd [/DATA/home/smehta/]2; gpfs/sysapps_gpfs1/sasgrid/aix/SASHome94m2/SASFoundation/9.4/BGsas –p [SampleProgram]3.sas >  [ SampleProgram]4.log &

Bracket Description
1.	The stars refer to the five fields which are basically the date and time.
•	1st  field : minute ( 0-59 )
•	2nd field : hour ( 0-23 )
•	3rd  field : day of the month (1-31)
•	4th  field : month of the year (1-12)
•	5th  field : day of the week ( 0-6) 
( 0-Sunday, 1-Monday, 2-Tuesday, 3-Wednesday, 4-Thursday, 5-Friday, 6-Saturday)
2.	The path of the file where the program is stored.
3.	The name of the sas program.
4.	The name of log file to be generated after code execution.

Note:
•	While specifying the date and time, use EST  in 24 hour time format ( which is ten and half hours behind IST ) .
Ex: if the time to be scheduled is 7:50 pm IST on 20/1/2016, which is 19:50 in 24 hour time format is 9:20.
So, the five fields in the command would look like
20 09 19 01 * 
•	Set the profile in case already not set by using the following commands(all in your home directory).
•	Save a copy of your profile:
•	Command: cp  –p .profile .profile.$(date +%m%d%Y)
•	Copy a new profile:
•	Command: cp  –p /DATA/AIM/prod/dfs_apps/profile.d/NEW_SASGRID.profile ~/.profile
•	Copy aster.ini file in your home directory.
•	Command: cp   /DATA/AIM/prod/dfs_apps/profile.d/NEW_SASGRID.aster ~/.aster.ini
•	Command to execute a sas program 
o	BGsas -p /DATA/home/nnatar1/test.sas > test1.log &
•	And crontab : 
o	37 10 21 1 * /DATA/home/nnatar1/test.ksh > test2.log


Alternatives to the command after the five fields (to be used in a .ksh file):
•	BGsas –p <Program_Name>
•	Sas <Program_Name>
Schedule when a particular event occurs
1.INCRON AND INOTIFY
•	Incron is similar to cron, but instead of running commands based on time, it can trigger commands when file or directory events occur (e.g. a file modification, changes of permissions, etc.)
•	Inotify is a command for the same purpose.

2.Program which runs another program when a file gets created in a directory:

while true
do
sleep 60
if ls -l ["/DATA/home/pjagann/"]1 | grep ["testnew.txt"]2; then
BGsas -p [newsas.check.sas]3
if echo $?;then
echo executed
exit
fi
fi
done

Square brackets requires the specific location of the program:
1.	The path where the new file is created.
2.	The filename of the newly created file (Use $ when the file name is dynamic).
3.	The name of the sas file.

Note:
•	The program is to be edited in an UNIX editor. 
•	Command : vi <space> <filename.ksh>
•	Esc + :wq   is used to exit from the editor.
•	To edit in the editor, use esc + a
•	To delete in the editor, use esc  + r

[Also, Cronjobs will ONLY be able to execute from rwxp392.]

File Transfer Program
Version 1 (Executed)
sftpcmd=sftpcmd.tmp
rm -f $sftpcmd
echo "put /DATA/home/ndoshi/asd.txt /DATA2/AML_IIC/Monisha/today1.txt" >> "$sftpcmd" || exit $?
sftp -o NumberOfPasswordPrompts=0 -b $sftpcmd ndoshi@rwlp473.rw.discoverfinancial.com 2>&1 || rc=$?
if [[ rc -ne 0 ]]
        then
                echo "FTP Failed!"
        else
                echo "FTP successful"
fi
exit $rc
Execution Summary:
FTP Successful
Code Description : This snippet of code is use to transfer file from the local server  (rwlp473.rw.discoverfinancial.com), the DATA directory  to a location on the local server itself (rwlp473.rw.discoverfinancial.com)  and the DATA2 directory.
                
   Version 2 (Not Executed)
sftpcmd=sftpcmd.tmp
rm -f $sftpcmd
echo "put /DATA2/AML_IIC/Monisha/today1.txt /dsap/data/common/control/trigger" >> "$sftpcmd" || exit $?
echo "chmod 755 /dsap/data/common/control/trigger">>$sftpcmd ||exit $?
sftp -o NumberOfPasswordPrompts=0 -b $sftpcmd ndoshi@dsetl-dev-push.discoverfinancial.com 2>&1 || rc=$?
if [[ rc -ne 0 ]]
        then
                echo "FTP Failed!"
        else
                echo "FTP successful"
fi
exit $rc
Execution Summary:
ssh: Could not resolve hostname dsetl-dev-push.discoverfinancial.com: Name or service not known
Couldn't read packet: Connection reset by peer
FTP Failed!
Code Description :  This snippet of the code is similar to version 1 in functioning, but with modified host as dsetl-dev-push.discoverfinancial.com ,  modified landing location as /dsap/data/common/control/trigger and trigger name as DATA2/AML_IIC/Monisha/today1.txt.
Username used in this part of code is ndoshi. 

Errors
•	Errors occurred while executing the code as we did not have permissions to transfer file to the EDS Host.
•	Also, there might be ambiguity when referring to a username.

Syntax to the above versions of code:
sftpcmd=sftpcmd.tmp
rm -f $sftpcmd
echo "put $Local_File $Target_Location/$Target_File" >> $sftpcmd || exit $?
echo "chmod 755 $Target_Location/$Target_File" >> $sftpcmd || exit $?
sftp -o NumberOfPasswordPrompts=0 -b $sftpcmd $User_ID@$Target_Host 2>&1 || rc=$?
if [[ rc -ne 0 ]]
  then
    echo "FTP failed!"
  else
    echo "FTP was successful"
  fi
exit $rc




Scheduling the entire process step by step:

•	Schedule the cron command in crontab :
{ the five fields} nohup  followed by the path of ksh/filename.ksh &
•	The .ksh file contains the following
1.	The sas program execution command.
2.	Program which contains the file transfer commands to send a file to trigger actimize part.
3.	Program which runs another program(i.e. the tableau part)  when a file gets created in a directory,.
