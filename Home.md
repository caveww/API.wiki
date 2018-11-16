>         [DllImport("EZAPI-V1.dll", CharSet = CharSet.Unicode)]
>         public static extern void SleepC(int time);

>         SleepC(5000); //5000 = 5 sec
***
>         [DllImport("EZAPI-V1.dll", CharSet = CharSet.Unicode)]
>         public static extern void ExitC(int code);

>         ExitC(10); //exit the program and return a value of 10
***
>         [DllImport("EZAPI-V1.dll", CharSet = CharSet.Unicode)]
>         public static extern void MessageC(string Message);

>         MessageC("hello");
***
>         [DllImport("EZAPI-V1.dll", CharSet = CharSet.Unicode)]
>         public static extern string GetHwid();

>         GetHwid(); //return to a value
***
>         [DllImport("EZAPI-V1.dll", CharSet = CharSet.Unicode)]
>         public static extern string MakeFileC(string Filename, string Write);

>         MakeFileC("test.txt", "Hello Every one");
***
>         [DllImport("EZAPI-V1.dll", CharSet = CharSet.Unicode)]
>         public static extern string FTP(string HOST, string USER, string PASSWORD, int PORT, string FILE, string FILEDESTINATION);

>         FTP("Google.com", "user12340", "password12340", 21, "test.txt", "LOGS/test.txt"); // default Port is 21

`SleepC` = `public static extern void SleepC(int time);`