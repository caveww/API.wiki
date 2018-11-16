>`SleepC` - `public static extern void SleepC(int time);` - `time` amount of time  - ex; `SleepC(5000);`

***

>`ExitC` - `public static extern void ExitC(int code);` - `code` exit the program and return a value of 10 - ex; `ExitC(10);`

***

>`MessageC` - `public static extern void MessageC(string Message);` - `Message` string message - ex; `MessageC("hello");`

***

>`GetHwid` - `public static extern string GetHwid();` - `GetHwid();` return to a value

***

>`MakeFileC` - `public static extern string MakeFileC(string Filename, string Write);` - `Filename` the name of the file to make - `Write` stuff that you want to write in the file - ex; `MakeFileC("test.txt", "Hello Every one");`

***

>`FTP` - `public static extern string FTP(string HOST, string USER, string PASSWORD, int PORT, string FILE, string FILEDESTINATION);` - `HOST` host name like google.com but put your own - `USER` the ftp username - `PASSWORD` the password of the ftp server (client) - `PORT` the port of the server the default Port is 21 - `FILE` the file to upload - `FILEDESTINATION` the destination file in the ftp server (client) - ex; `FTP("Google.com", "user12340", "password12340", 21, "test.txt", "LOGS/test.txt"); // default Port is 21`
