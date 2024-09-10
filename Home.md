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
<tr><td>  display all programs in the console  </td><td>     </td><td>  sudo -l  </td></tr>
<tr><td>  ckeck fiels sizes in system  </td><td>  </td><td>  find . -ls \ sort -nrk7 \head -10  </td></tr>
<tr><td>  Checking OS version  </td><td>  </td><td>  cat /etc/*release*  </td></tr>
<tr><td>  log taking continuously  </td><td>  </td><td>  tail -F ase.log  </td></tr>
<tr><td>  opening remote window  </td><td>  </td><td>  ssh aseuser@gram -Y  </td></tr>
<tr><td>  cronjob to delete logs  </td><td>  </td><td>  * * * * * find /u01/app/oracle/diag/rdbms/aepdb/aepdb/trace/alert_aepdb.log -mtime +7 -exec rm -f {} \;  </td></tr>
<tr><td>  copy context from line number to  </td><td>  </td><td>  sed -n '8,13p' datafile.txt > newfile.txt  </td></tr>
<tr><td>  recover rm file  </td><td>  </td><td>  https://www.linux.com/news/bring-back-deleted-files-lsof  </td></tr>
<tr><td>  copy range of lines and create a file >>  </td><td>  </td><td>  :100,200w filename  </td></tr>
<tr><td>  GuessEdition replacing  </td><td>  </td><td>  sudo -lexecute /media/VBOXADDITIONS_*/autorun.sh  </td></tr>
</table>
