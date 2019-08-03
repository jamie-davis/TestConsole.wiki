The ```.Verify()``` extension method (see [[Approving Reports|approving-reports]]) will attempt to use a file compare utility to show you the difference between a received file and an approved file. To enable it to do this you need to configure a file compare tool for it to use.

This is done by creating a one line text file called ".testconsole" somewhere in the directory tree above your test library. TestConsole will walk up the file tree looking for any folder with a file called ".testconsole" containing a single line like this:

```ps
reporter=winmerge
```

This is my file as I run on windows and want to use [WinMerge](http://winmerge.org/) as my compare tool. The other directly supported tools are [Kompare](https://kde.org/applications/development/org.kde.kompare) (use "reporter=kompare") and [Meld](https://meldmerge.org/) (use "reporter=meld").

If you want to use a different file compare tool you can add your own by implementing ```TestConsoleLib.Testing.IApprovalsReporter``` like this:

```c#
    [ApprovalsReporter("winmerge")]
    public class WinMergeReporter : IApprovalsReporter
    {
        public string FileName => "WinMergeU";
        public string Arguments => "$1 $2";
    }
```

- The ```[ApprovalsReporter("winmerge")]``` attribute provides the name to be used in the .testconsole file. 

- The ```FileName``` property provides the name of the executable that should be run.

- The ```Arguments``` property provides a template for the command line arguments. ```$1``` will be replaced with the file path for the new output, ```$2``` will be replaced with the file path of the old (or Approved) output.

You will also need to let TestConsole know about the assembly in which you define your reporters by calling its ```CompareUtil.RegisterReporters``` method, passing in your ```Assembly``` reference.
