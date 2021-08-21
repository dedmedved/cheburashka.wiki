[Home](https://github.com/dedmedved/cheburashka/wiki)

### How-to 

I build cheburashka using VS2019, but I use it in VS2017 as I find VS2017 much more stable for database development.

Cheburashaka should build out of the box on your desktop, but you may need to refresh the nuget packages first.
Cheburashka builds on the default Azure devops pipeline, so there shouldn't be any problems in building it on the desktop.

Once it built, copy the cheburashka build artefacts and the QuickGraph dlls and config files to your version of the following directory -

**C:\Program Files (x86)\Microsoft Visual Studio\2019\Enterprise\Common7\IDE\Extensions\Microsoft\SQLDB\DAC\150**

Which will be **Common7\IDE\Extensions\Microsoft\SQLDB\DAC\150** under the base installation folder of Visual Studio, then one of _2017/2019_ followed by one of _Professional/Enterprise/Community_ depending on the edition and version of Visual Studio you have installed.

The rules work with both VS2017 and VS2019.  

In this example the highlighted files were copied.

![FilesToCopy](https://github.com/dedmedved/cheburashka/blob/master/files.png?raw=true)

Do not copy any of the DACFx or other MS files



