## File and Directory Operations Commands
<table><tr><td>  Command  </td><td>  Description  </td><td>  Example  </td></tr>
<tr><td>  grep  </td><td>  </td><td>  grep -i 'available with' TWS.0.log  </td></tr>
<tr><td>  cp file1 file2  </td><td>  copy file1 and call it file2  </td><td>     </td></tr>
<tr><td>  mv file1 file2  </td><td>  move or rename file1 to file2  </td><td>     </td></tr>
<tr><td>  rm file  </td><td>  remove a file  </td><td>     </td></tr>
<tr><td>  rmdir directory  </td><td>  remove a directory  </td><td>     </td></tr>
<tr><td>  cat file  </td><td>  display a file  </td><td>     </td></tr>
<tr><td>  less file  </td><td>  display a file a page at a time  </td><td>     </td></tr>
<tr><td>  head file  </td><td>  display the first few lines of a file  </td><td>     </td></tr>
<tr><td>  tail file  </td><td>  display the last few lines of a file  </td><td>     </td></tr>
<tr><td>  grep 'keyword' file  </td><td>  search a file for keywords  </td><td>     </td></tr>
<tr><td>  wc file  </td><td>  Count number of lines/words/characters in file  </td><td>  * match any number of characters?match one character  </td></tr>
<tr><td>  man command  </td><td>  read the online manual page for a command  </td><td>     </td></tr>
<tr><td>  whatis command  </td><td>  brief description of a command  </td><td>     </td></tr>
<tr><td>  apropos keyword  </td><td>  match commands with keyword in their man pages  </td><td>     </td></tr>
<tr><td>  find  </td><td>  Find command  </td><td>  find -iname "*.*" \xargs grep -R 'FileSystemFolder'  </td></tr>
<tr><td>  sed  </td><td>  Find and Replacing  </td><td>  find . -name "*.props" -print0 \ xargs -0 sed -i 's/<string1>/<string2>/g'find string1 and replace with string2  </td></tr>
<tr><td>  which  </td><td>  check details  </td><td>  which java Expected response is :   /opt/java/j2sdk1.6.<version_no> /bin/java  </td></tr>
<tr><td>  echo  </td><td>  print message  </td><td>  echo $JAVA_HOME  </td></tr>
<tr><td>  filter log details  </td><td>  </td><td>  tail -500f TWS.3.log \grep --line-buffer -v com.aepona.tws.dcb.broker.instrumentation.TransactionCounter \ grep --line-buffer -v "Database cleanup" tail -500f TWS.21.log \grep --line-buffer -v com.aepona.tws.dcb.broker.instrumentation.TransactionCounter \ grep --line-buffer -v "Database cleanup" tail -500f ../logs/TWS.15.log\grep --line-buffer "ERROR"  </td></tr>
<tr><td>  Find file names and count  </td><td>  </td><td>  find . -name "*-billing-feed-*" \wc -lgrep -o "<ticket>" ASEServicePlatform_272.infocdr.new.transferred \ wc -w  </td></tr>
<tr><td>  zip  </td><td>  file archive/compressed  </td><td>  zip -r fooz foo  </td></tr>
<tr><td>  echo "">  </td><td>  Delete file content without deleting the file  </td><td>  echo "" > TWS.3.log  </td></tr>
<tr><td>     </td><td>  File Descriptor >  </td><td>  Linux maximum number of open files or file descriptorsThere are two levels of control on Linux maximum number of open filessystem limit and per-user/group/process limitCheck the system-wide maximum number of open files:Check the system-wide maximum number of open files:  </td></tr>
<tr><td>  install rpm  </td><td>  </td><td>  For installing a software package, you use the rpm command with -i option (which stands for "install"). For example, to install an RPM package called software-2.3.4.rpm:# rpm -i software-2.3.4.rpm  </td></tr>
<tr><td>  crontab -e  </td><td>  </td><td>  crontab -e  </td></tr>
<tr><td>  var log  </td><td>  Checking the cron task is working  </td><td>  sudo tail -500f /var/log/cron  </td></tr>
<tr><td>  ls  </td><td>  Displays file types, owner, group, size, date and filename.Displays all files, including hidden files (suffixed with “.”).Displays files with human readable format, e.g. 1k, 100MB, 1G.  </td><td>  ls -lls -als -h  </td></tr>
<tr><td>  -l  </td><td>  display all programs in the console   </td><td>  sudo -l  </td></tr>
<tr><td>  find  </td><td> ckeck fiels sizes in system </td><td>  find . -ls \ sort -nrk7 \head -10  </td></tr>
<tr><td>  cat  </td><td> Checking OS version </td><td>  cat /etc/*release*  </td></tr>
<tr><td>  tail </td><td> log taking continuously </td><td>  tail -F ase.log  </td></tr>
<tr><td>  ssh </td><td> opening remote window  </td><td>  ssh aseuser@gram -Y  </td></tr>
<tr><td>   cronjob </td><td>  cronjob to delete logs</td><td> find /u01/app/oracle/diag/rdbms/aepdb/aepdb/trace/alert_aepdb.log -mtime +7 -exec rm -f {} \;  </td></tr>
<tr><td>  sed </td><td> copy context from line number to </td><td>  sed -n '8,13p' datafile.txt > newfile.txt  </td></tr>
<tr><td>  rm </td><td> recover rm file </td><td>  https://www.linux.com/news/bring-back-deleted-files-lsof  </td></tr>
<tr><td> vi  </td><td> copy range of lines and create a file </td><td>  :100,200w filename  </td></tr>

</table>

## Networking Commands
<table>
<tr><td>	Command	</td><td>	Description	</td><td>	Example	</td></tr>
<tr><td>	vncserver	</td><td>	start vnc server	</td><td>	vncserver	</td></tr>
<tr><td>	vncpass	</td><td>	to setup the password of the vncserver	</td><td>	vncpass	</td></tr>
<tr><td>	manage vnc server	</td><td>	manage vnc server	</td><td>	"1) If the VNC server process stills exists, and it was started with DISPLAY:1, then kill it will command  vncserver -kill :1

2) Start it again by executing vncserver :1

Now, you can confirm the VNC server is up again by executing netstat command:

netstat -tulpan | grep vnc
"	</td></tr>
<tr><td>	network	</td><td>	network restart	</td><td>	sudo /sbin/service network restart	</td></tr>
<tr><td>	netstat -a	</td><td>	check networ details	</td><td>	netstat -a | grep 19001	</td></tr>
<tr><td>	netstat -tulpn	</td><td>	running all the ports by process id	</td><td>	netstat -tulpn |grep 9001	</td></tr>
<tr><td>	network restart	</td><td>		</td><td>	 sudo /etc/init.d/network restart	</td></tr>
<tr><td>	netstat -an	</td><td>		</td><td>	netstat -an |grep 389	</td></tr>
<tr><td>	ssh -X	</td><td>	X window loging	</td><td>	ssh -X oracle@10.30.2.49	</td></tr>
<tr><td>	CTL +SHIFT+ ]	</td><td>	telent escape	</td><td>	CTL +SHIFT+ ]	</td></tr>
<tr><td>	Export DISPLAY in solaris	</td><td>	vnc User setup	</td><td>	"
cho $DISPLAY , and get the display id
xhost +
log to correct user
change to bash
export DISPLAY=:3.0"	</td></tr>
<tr><td>	snoop	</td><td>	Snoop >>	</td><td>	http://www.solarisblog.org/network/snoop-command-examples/	</td></tr>
<tr><td>		</td><td>		</td><td>	ssh danube.aepona.com -l tws -X	</td></tr>
<tr><td>	wireshark	</td><td>	start wireshark	</td><td>	usr/sbin/wireshark	</td></tr>
<tr><td>	nslookup	</td><td>		</td><td>	nslookup	</td></tr>
<tr><td>		</td><td>		</td><td>	find machine name from IP	</td></tr>
<tr><td>	tcpdump	</td><td>		</td><td>	sudo /usr/sbin/tcpdump -w  /opt/aepona/tcp-dump/2010-sep-15.tcpdump-primary -s 3038 host 203.94.90.244 and port 19001 -i any -p 	</td></tr>
<tr><td>	Getting line counter of the file	</td><td>		</td><td>	wc -l ase.log	</td></tr>
<tr><td>	trace on command line	</td><td>		</td><td>	tcpdump -i eth0 | grep 172.30.40.116	</td></tr>
</table>

## Environment Variable Commands
<table>
<tr><td>	Command	</td><td>	Description	</td><td>	Example	</td></tr>
<tr><td>	$ env | grep ORA	</td><td>	check environment paths	</td><td>	$ env | grep ORA	</td></tr>
<tr><td>	sentenv	</td><td>	environment variables	</td><td>		</td></tr>
<tr><td>	restore bash environment	</td><td>	bash: sentenv: command not found	</td><td>	"check following entries:
root> /usr/bin/tcsh
...
root# setenv
LESSKEY=/etc/lesskey.bin
NNTPSERVER=fart
INFODIR=/usr/local/info:/usr/share/info:/usr/info
MANPATH=/usr/share/man:/usr/local/man:/usr/X11R6/man:/opt/gnome/share/man
...
_=/usr/bin/tcsh
VENDOR=suse
GROUP=root"	</td></tr>
</table>

## Process Management Commands

<table>
<tr><td>	Command	</td><td>	Description	</td><td>	Example	</td></tr>
<tr><td>	ps aux	</td><td>	check process details by name	</td><td>	ps aux|grep oam	</td></tr>
<tr><td>	reboot [-n] [-w] [-d] [-f] [-i]	</td><td>	rebooting	</td><td>	"d Don't write the wtmp record. The -n flag implies -d.
-h Put all harddrives on the system in standby mode just before halt or poweroff.
-i Shut down all network interfaces just before halt or reboot.
-l Suppress sending a message to the system log daemon, syslogd, about who executed halt .
-n Prevent the sync before reboot or halt.
-p When halting the system, do a poweroff. This is the default when halt is called as poweroff.
-q Quick halt. No graceful shutdown is attempted.
-r Force halt or reboot, don't call shutdown.
-y Halt the system, even from a dialup terminal.
-w Don't actually reboot or halt but only write the wtmp record (in the /var/log/wtmp file)."	</td></tr>
<tr><td>	lsof	</td><td>	check process id by port number	</td><td>	sudo /usr/sbin/lsof  -w -n -i :9216	</td></tr>
<tr><td>	top	</td><td>	display top cpu and mem usage in the kernel	</td><td>		</td></tr>
</table>

##  System Information Commands
<table>
<tr><td>	Command	</td><td>	Description	</td><td>	Example	</td></tr>
<tr><td>	free	</td><td>	show memory RAM	</td><td>		</td></tr>
<tr><td>	df	</td><td>	Show Hard-ware space	</td><td>	df -h	</td></tr>
<tr><td>	du	</td><td>	summarized space by folders	</td><td>	du -sh /*	</td></tr>
<tr><td>	meminfo	</td><td>	Check memery	</td><td>	cat /proc/meminfo	</td></tr>
<tr><td>	cpuinfo	</td><td>	Check cpu	</td><td>	cat /proc/cpuinfo	</td></tr>
</table>

## User Management Commands
<table>
<tr><td>	Command	</td><td>	Description	</td><td>	Example	</td></tr>
<tr><td>	uname -a	</td><td>		</td><td>	OS details : 64 /32 bit	</td></tr>
<tr><td>	chown	</td><td>	change ownership	</td><td>	chown -R pseuser:causeway <install-directory>	</td></tr>
<tr><td>	chmod	</td><td>	grand permission	</td><td>	chmod -R 775 <install-directory>	</td></tr>
<tr><td>	passwd	</td><td>	change password	</td><td>	passwd <username>	</td></tr>
<tr><td>	usermod 	</td><td>	Change home directory	</td><td>	"sudo /usr/sbin/usermod -d /opt/aepona/tws/pxuser/ pxuser
"	</td></tr>
<tr><td>	adduser	</td><td>	Add user	</td><td>	"
sudo /usr/sbin/adduser/pxuser
"	</td></tr>
<tr><td>	usermod	</td><td>	modify user	</td><td>	"
Modify user home
sudo /usr/sbin/usermod -d /opt/aepona/pse/ pse
"	</td></tr>
</table>

## Environment Variable Commands
<table>
<tr><td>	Command	</td><td>	Description	</td><td>	Example	</td></tr>
<tr><td>	$ env | grep ORA	</td><td>	check environment paths	</td><td>	$ env | grep ORA	</td></tr>
<tr><td>	sentenv	</td><td>	environment variables	</td><td>		</td></tr>
<tr><td>	restore bash environment	</td><td>	bash: sentenv: command not found	</td><td>	"check following entries:
root> /usr/bin/tcsh
...
root# setenv
LESSKEY=/etc/lesskey.bin
NNTPSERVER=fart
INFODIR=/usr/local/info:/usr/share/info:/usr/info
MANPATH=/usr/share/man:/usr/local/man:/usr/X11R6/man:/opt/gnome/share/man
...
_=/usr/bin/tcsh
VENDOR=suse
GROUP=root"	</td></tr>
</table>

## File Compression and Archiving Commands
<table>
<tr><td>	Command	</td><td>	Description	</td><td>	Example	</td></tr>
<tr><td>	tar	</td><td>	file archive/unzip	</td><td>	"tar -xzvf aaaa.tar.gz
/usr/local: tar xvf Desktop/firefox-2.0.0.3.tar.gz -C/usr/local/lib/"	</td></tr>
<tr><td>	tar	</td><td>	file archive/unzip	</td><td>	"x = eXtract, this indicated an extraction ( c = create to create )
v = verbose (optional) the files with relative locations will be displayed.
z = gzip-ped; j = bzip2-zipped
f = from/to file ... (what is next after the f is the archive file)
tar xvzf file-1.0.tar.gz - for a gzip compress tar file (.tgz or .tar.gz)
tar xvjf file-1.0.tar.bz2 - for a bzip2 compressed tar file (.tbz or .tar.bz2)
tar xvf file-1.0.tar - for uncompressed tar file (.tar)"	</td></tr>
</table>

## Shortcuts Commands
<table>
<<tr><td>	Command	</td><td>	Description	</td><td>	Example	</td></tr>
<tr><td>	vi	</td><td>	Find and replace on vi editor	</td><td>	:%s/\n/;\r/g	</td></tr>
</table>
