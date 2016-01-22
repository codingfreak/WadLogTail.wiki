#Welcome!

WadLogTail is a simple Console Application created in .NET 4.6 with Visual Studio. It' main and only purpose is to watch a single WADLogsTable inside a Microsoft Azure Storage Account and keeping track of it.

##WADLogsTable?

Micrsoft provide a lot of services in it's cloud (Azure). One of them are Cloud Services which are program running like Windows Services in the cloud. If you develop such a program one way of monitoring them is to write trace messages inside this logic. When you do so those messages will be stored in a automatically created Azure Storage Table called WADLogsTable.

##Why a program

Accessing the WADLogsTable can be hard because of the nature of Azure Storage Tables and the amount of log entries a single cloud service can produce. All a programmer often wants is a view which shows the latest entries of this table at the top. You can achieve this by knowing the WCF data query synthax behind the scenes or you can use WadLogTail.

##How to use it

Just download the sources, build it using Visual Studio and the open a command shell in the build-output. Here you can type

    WadLogTail.exe ?

to get help hints.

If you want to retrieve some data from your Azure storage WADLogsTable just go to the Azure management portal find the Storage Account you are interested in and get the Connection String under `Keys` section in the portal. Then paste this as the first parameter to WadLogTail

   WadLogTail.exe TheUltraLongAndVeryConfusingAzureStorageConnectionString

The result should be something like this:

![Screenshot in action](http://codingfreaks.de/files/WadLogTail/screen01.png)

Just let the console open and wait. The program will query your table every 5 second and update the screen, if new entries are there. Now you can watch your table convenient.

Meanwhile you can resize your console and the program will detect this and resize the list too.

If you don't like to pass arguments you can edit the `WadLogTail.exe.config` and change the appSettings. If you have valid entries there you can omit any command line arguments and just call

    WadLogTail.exe

That's it!

##Known issues

This is the first version of the app. We already have some issues in it:

* It only shows 2 columns of the original table (which should be sufficient for most tasks). 
* It sometimes leaves some dirty artifacts when resizing happens. Just resize your console slightly.
* There are plenty of possible options which are not included yet