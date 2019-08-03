In a unit test, once you have a report set up (see [[Using Output|using-output]] and [[As Report|as-report]]) you can have the test validate that the output is as expected using the ```.Verify()``` extension method.

This method will work on any string, and it will carry out the following steps:

- It will write the string as a "TestClass.TestMethod.received.txt" file in your source code directory. (i.e. the library will work out what test is running using debug information, and use that to generate the file name.) 

- It will check for an "TestClass.TestMethod.approved.txt", and create that as an empty file if it is not present.

- It will compare the two files, and fail the test if they do not match.

In the event that the files are not identical, the library will attempt to run a file compare utility to show you the issue. It will only run a utility if one is [[configured|Configuring-Reporters]], so on a build server, no attempt would be made to run anything (unless you configured one on the build server, but that would be illogical).

This gives a very satisfying workflow, in that as you work on the code, and run your unit test, you get a nice clear and easy to interpret result, and depending on the compare utility, a simple way to "approve" the new output so that the test will pass next time. Even a large result text can be easy to verify because the library allows the data to be formatted for you to read, rather than only in a way only the computer can enjoy.

You will need to check the "approved.txt" file into source control with your code. It is not desirable to check the "received" files in, but this is not usually much of an issue because they are deleted automatically if the test passes.

