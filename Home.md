#Welcome!

WadLogTail is a small Windows Console Application written in C# using .NET 4.6 in Visual Studio 2015. It only solves one problem: It acts like the Linux `tail` command on WADLogTable in Microsoft Azure Storage.

##What is WADLogsTable?

This is a special table in Azure Storage which is created automatically when a Azure Cloud Service runs. The service will put all traces in there. So it contains the output window of an Azure Cloud Service if you will.

##Why not using the default tools?

You can of course acceess the table using the given tools (e.g. Visual Studio Server Explorer). The problem is, that this table will contain a lot of data after a while and it's a little bit annoying to see just the latest stuff watching your service working.

##How does it work?

You simply call the executable with parameters or edit the `WadLogTail.exe.config` file. When you choose the first version you just can call the program like this (use a dos command prompt):

    WadLogTail.exe YourAzureStorageSubscriptionKey

You can get the subscription key from the Azure Management Portal. If you don't know what it is, this app is propably not for you :-).

You should see something like this then:

![Screenshot](http://codingfreaks.de/files/WadLogTail/screen01.png)

Notice that the app will update the entries periodically. It checks the table every 5 seconds and updates the UI only if new entries are available. 

Just keep the console window open and watch the table. You can resize the window any time and the app will take more screen space.

That's it! Have fun!

##What's missing?

* Not much options to set up behavior.
* Only 2 columns (Time and Message) are displayed currently.
* Poor error handling

We will work on this.