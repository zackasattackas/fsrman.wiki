Welcome to the fsrman wiki!

# FsrmUtil

This class contains static methods for enabling & disabling the "FS-Resource-Manager" Windows feature on the local machine. There is also a method for testing that the File Server Resource Manager service is installed and running on the local machine or a remote computer. 

## Enable the Windows feature
```C#
using MsftFsrm;

static void Main() {
    if (FsrmUtil.EnableWindowsFeature(out bool restartNeeded)) {
        Console.Write("Feature installed successfully.");
        if (restartNeeded) {
            Console.WriteLine(" A reboot is needed to complete the installation.");
        }
        return;
    }
    Console.WriteLine("Error: The feature did not install successfully.");
}
```

## Check if service installed and running
```C#
using MsftFsrm;

static void Main() {
    if (FsrmUtil.IsServiceRunning("server01", new NetworkCredential("user", "password"))) {
        Console.Write("FSRM is installed and running.");
    } else {
        Console.WriteLine("FSRM is either not installed or the service is not started.");
    }
}
```


