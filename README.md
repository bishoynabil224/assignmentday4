# assignmentday4


1- Launch this command, then Record its Job I    
 - `cat /dev/zero > /dev/null &`
   
2- Use a single command to display detailed information about this process
 - `jobs`
 - `ps -aux | grep -E 'PID|15404`

3- Save the full output of this command to a file named process_info.txt
- `touch process_info.txt`
- `ps -aux | grep -E 'PID|15404' >>  process_info.txt`

4- Change the priority of this cat process between 10 and 15
  - `renice -6 -p 15404`

5-Verify the change by displaying the process's new niceness value. Append this verification output to process_info.txt
- `top -p 15404 >> process_info.txt`

6-Terminate the original cat /dev/zero > /dev/null process using its PID
- `kill -n 15 15404`
- 
7-Verify the process is no longer running.
- `jobs`
