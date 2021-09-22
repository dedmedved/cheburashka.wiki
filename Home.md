[Just take me to the SSDT Static code analysis rules.](#the-ssdt-static-code-analysis-rules)

[Further Links](https://github.com/dedmedved/cheburashka/wiki/FurtherLinks)




# Overview

## What is it ?
Cheburashka is a partial re-implemention for SSDT of a set of static analysis rules written for the previous version of Microsoft's database project technology.

## What's it based on ?
It's based on code that was written 10 years for the GDR version of MS's database project technology, grafted onto the rootstock of the official MS Sample SSDT project, and decorated with tips and techniques lifted from Ed Elliott's Agile SQL pages.  There's a 3rd party open-source graph module used for working out dependencies.

## Why the name ?
Cheburashka is an "animal unknown to science" - it more or less defines this project.  Uspensky's creature can be seen as a not so subtle dig at the standards of Soviet manufacturing, and, well, of society as a whole under communism.  Cheburashka was also the mascot of the Moscow Olympics.  So the Soviets chose not to see that message.

## Who owns the copyright ?
Anything orginal to me, is mine, anything from the MS sample project is MS's, any other accidental copyright notices not-withstanding.  Any other code included belongs to the respective authors.

## Who can use this code ?
Any-one.  

## What are your qualifications for writing this ?
None.  None at all.

## Should I use Cheburashka rather than SQL Prompt ?
Probably not, but at least it's free.

## Why isn't there an install package ?
1. I haven't got round to it.
1. You probably feel safer compiling from source rather than installing some dodgy package off the internet
1. If you are interested in this project, you're probably already the kind of person who wants to tinker with the code.

##  How do I install it?

[Follow these instructions](https://github.com/dedmedved/cheburashka/wiki/BuildAndInstallationInstructions)


## Which version of DacFx etc do I need?
The project is compiled agains the latest verson of DacFx - currently 15.xxx so SQL Server 2019 and Azure compatible.  If you're stuck with an earlier version you'll have to make the appropriate adjustments.

## So what exactly are these rules then ?
Not recommendations for sure, let alone checks for outright errors.  Some are things commonly assumed to be, or to have been, the proper way to write T-SQL code.  At best most are stylistic preferences, which is why some rules contradict others.  At least you get a choice.  I hope you find at least one of them to be useful.

## Acknowledgenents
As they sort of say in YouTube  land - this project was in part made possible by those nice people at JetBrains, and also those other nice people at PVS-Studio.
I.E. a free open-source license for Resharper and also one for PVS-Studio.  The latter is the reason for the copyright notices everywhere which all have to say the same thing.

## Why 10 years ?
Has it really been that long?  Doesn't time fly when you're having fun ?  Life is what happens when you're making other plans. In my other life I was a success, a real success mind you.  If not now then when ?  Writing tests takes a very long time, a very very very long time.  I'm still stuck in a job where I write a lot of TSQL code.  Some times I'm just not in the mood.



# The SSDT Static code analysis rules.

## Notes

The rules concerning indexing assume traditional index structures.  
Column-store indexes are not explicitly considered by the code, neither are hash indexes for memory-optimised tables.

***


* [DM0001](https://github.com/dedmedved/cheburashka/wiki/DM0001)- AvoidUninitialisedVariables      
* [DM0002](https://github.com/dedmedved/cheburashka/wiki/DM0002)- AvoidUnusedVariables                         		
* [DM0003](https://github.com/dedmedved/cheburashka/wiki/DM0003)- AvoidWriteOnlyVariables                      		
* [DM0004](https://github.com/dedmedved/cheburashka/wiki/DM0004)- AvoidUnusedTableVariable                     		
* [DM0005](https://github.com/dedmedved/cheburashka/wiki/DM0005)- AvoidUnusedParameter                         		

***

* [DM0011](https://github.com/dedmedved/cheburashka/wiki/DM0011)- EnforcePrimaryKey                            		
* [DM0012](https://github.com/dedmedved/cheburashka/wiki/DM0012)- EnforceClusteredIndex                        		
* [DM0013](https://github.com/dedmedved/cheburashka/wiki/DM0013)- EnforceClusteredIndexIsPrimaryOrForeignKey    		
* [DM0014](https://github.com/dedmedved/cheburashka/wiki/DM0014)- EnforceForeignKeyIsIndexed                    		
* [DM0016](https://github.com/dedmedved/cheburashka/wiki/DM0016)- EnforceIndexKeyColumnSeparation               		
* [DM0017](https://github.com/dedmedved/cheburashka/wiki/DM0017)- CheckUniqueIndexHasNoNullColumns              		
* [DM0018](https://github.com/dedmedved/cheburashka/wiki/DM0018)- CheckUniqueConstraintHasNoNullColumns         		
* [DM0019](https://github.com/dedmedved/cheburashka/wiki/DM0019)- CheckUniqueKeysAreNotDuplicated               		
* [DM0020](https://github.com/dedmedved/cheburashka/wiki/DM0020)- CheckClusteredKeyColumnsNotIncludedInIndex    		
* [DM0022](https://github.com/dedmedved/cheburashka/wiki/DM0022)- EnforceNamedConstraint                        		

***

* [DM0023](https://github.com/dedmedved/cheburashka/wiki/DM0023)- AvoidBareReturn                              		
* [DM0024](https://github.com/dedmedved/cheburashka/wiki/DM0024)- AvoidDirectUseOfRowcount                     		
* [DM0025](https://github.com/dedmedved/cheburashka/wiki/DM0025)- AvoidGoto                                    		
* [DM0026](https://github.com/dedmedved/cheburashka/wiki/DM0026)- EnforceCaptureSPReturnStatus                 		
* [DM0027](https://github.com/dedmedved/cheburashka/wiki/DM0027)- EnforceReturn                                		
* [DM0028](https://github.com/dedmedved/cheburashka/wiki/DM0028)- EnforceTryCatch                              		

***

* [DM0029](https://github.com/dedmedved/cheburashka/wiki/DM0029)- AvoidOnePartNames                            		

***

* [DM0030](https://github.com/dedmedved/cheburashka/wiki/DM0030)- AvoidNullLiteral                                    
* [DM0031](https://github.com/dedmedved/cheburashka/wiki/DM0031)- DisallowAllCodeManipulationOfProjectDefinedObjects  
* [DM0032](https://github.com/dedmedved/cheburashka/wiki/DM0032)- DisallowUseOfSp_ReName                              
* [DM0033](https://github.com/dedmedved/cheburashka/wiki/DM0033)- EnforceForeignKey                                   
* [DM0034](https://github.com/dedmedved/cheburashka/wiki/DM0034)- EnforceForeignKeyIsUniquelyIndexed                  
* [DM0035](https://github.com/dedmedved/cheburashka/wiki/DM0035)- CheckMultipleForeignKeysBetweenTheSameTable         
* [DM0036](https://github.com/dedmedved/cheburashka/wiki/DM0036)- CheckMultipleForeignKeysFromOneTable                
* [DM0037](https://github.com/dedmedved/cheburashka/wiki/DM0037)- CheckOrphanedBeginEndBlocks                         
* [DM0038](https://github.com/dedmedved/cheburashka/wiki/DM0038)- CheckUnnecessaryBrackets                            
* [DM0039](https://github.com/dedmedved/cheburashka/wiki/DM0039)- EnforceVariableLengthDataSpecification              
* [DM0040](https://github.com/dedmedved/cheburashka/wiki/DM0040)- CheckDefaultsAreOnNotNullColumns                    
* [DM0041](https://github.com/dedmedved/cheburashka/wiki/DM0041)- AvoidErrorNumber                                    
* [DM0042](https://github.com/dedmedved/cheburashka/wiki/DM0042)- AvoidUnusedLabels                                   
* [DM0043](https://github.com/dedmedved/cheburashka/wiki/DM0043)- AvoidNonANSIJoins                                   

***

* [DM0045](https://github.com/dedmedved/cheburashka/wiki/DM0045)- CheckOpenTransactionCountCode                       

***

* [DM0047](https://github.com/dedmedved/cheburashka/wiki/DM0047)- EnforceTableAlias                                   
* [DM0048](https://github.com/dedmedved/cheburashka/wiki/DM0048)- PreferThrowToRaiserror                              
* [DM0049](https://github.com/dedmedved/cheburashka/wiki/DM0049)- PreferConstantInitialisation                        
* [DM0050](https://github.com/dedmedved/cheburashka/wiki/DM0050)- AvoidRaiseErrorOutsideTryCatch                      
* [DM0051](https://github.com/dedmedved/cheburashka/wiki/DM0051)- EnforceExplicitInsertColumnList                     
* [DM0052](https://github.com/dedmedved/cheburashka/wiki/DM0052)- CheckForInsteadOfTriggersOnTables
* [DM0053](https://github.com/dedmedved/cheburashka/wiki/DM0053)- CheckForMultipleOutputVariables
* [DM0054](https://github.com/dedmedved/cheburashka/wiki/DM0054)- CheckCallerDefinesCorrectOutputVariables

***

