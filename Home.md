[Just take me to the SSDT Static code analysis rules.](#the-ssdt-static-code-analysis-rules)

[Further Links](https://github.com/dedmedved/cheburashka/wiki/FurtherLinks)

# Overview

## What is it ?
Cheburashka is a partial re-implemention for SSDT of a set of static analysis rules written for the previous version of Microsoft's database project technology.

## What's it based on ?
It's based on code that was written 10 years for the GDR version of MS's database project technology, grafted onto the rootstock of the official MS Sample SSDT project, and decorated with tips and techniques lifted from Ed Elliott's Agile SQL pages.  There's a 3rd party open-source graph module used for working out dependencies.

## Why the name ?
Cheburashka is an "animal unknown to science" - it more or less defines this project.  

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
As they say in YouTube land - this project was in part made possible by those nice people at JetBrains, and also by those other nice people at PVS-Studio. (which is the reason for the copyright notices everywhere which all have to say the same thing.)
And, of course, to the author of QuickGraph.
And, not least, but last, to Microsoft for giving us the best Database Development tools I've ever used.

## Why 10 years ?
Well, it's a long story.



# The SSDT Static code analysis rules.

## Notes

* The rules concerning indexing assume traditional index structures.  Column-store indexes are not explicitly considered by the code, neither are hash indexes for memory-optimised tables.
* If there is no schema name given for an object in the analysed code, then `dbo` is assumed when looking up the object's definition.  
  In general it's impossible to derive the 'correct' schema if none is provided.
* Aggregate functions are assumed to consist only of the built-in aggregate functions. I don't know of a way to determine which user functions may be aggregates (outside of the clues given by a `GROUP BY` clause or a windowing function call). `CREATE AGGREGATE` isn't the only way to create an Aggregate function.  


***
* [DM0001](https://github.com/dedmedved/cheburashka/wiki/DM0001)- AvoidUninitialisedVariables      
* [DM0002](https://github.com/dedmedved/cheburashka/wiki/DM0002)- AvoidUnusedVariables                         		
* [DM0003](https://github.com/dedmedved/cheburashka/wiki/DM0003)- AvoidWriteOnlyVariables                      		
* [DM0004](https://github.com/dedmedved/cheburashka/wiki/DM0004)- AvoidUnusedTableVariable                     		
* [DM0005](https://github.com/dedmedved/cheburashka/wiki/DM0005)- AvoidUnusedParameter                         		
* [DM0006](https://github.com/dedmedved/cheburashka/wiki/DM0006)- EnforceSingleReturn
***
* [DM0011](https://github.com/dedmedved/cheburashka/wiki/DM0011)- EnforcePrimaryKey                            		
* [DM0012](https://github.com/dedmedved/cheburashka/wiki/DM0012)- EnforceClusteredIndex                        		
* [DM0013](https://github.com/dedmedved/cheburashka/wiki/DM0013)- EnforceClusteredIndexIsPrimaryOrForeignKey    		
* [DM0014](https://github.com/dedmedved/cheburashka/wiki/DM0014)- EnforceForeignKeyIsIndexed                    		
* [DM0016](https://github.com/dedmedved/cheburashka/wiki/DM0016)- EnforceIndexKeyColumnSeparation               		
* [DM0017](https://github.com/dedmedved/cheburashka/wiki/DM0017)- CheckUniqueIndexHasNoNullColumns              		
* [DM0018](https://github.com/dedmedved/cheburashka/wiki/DM0018)- CheckUniqueConstraintHasNoNullColumns         		
* [DM0019](https://github.com/dedmedved/cheburashka/wiki/DM0019)- CheckUniqueKeysAreNotDuplicated               		
* [DM0020](https://github.com/dedmedved/cheburashka/wiki/DM0020)- PreferExplicitNullInColumnDefinition
* [DM0021](https://github.com/dedmedved/cheburashka/wiki/DM0021)- AvoidExplicitCollateInDefinition
* [DM0022](https://github.com/dedmedved/cheburashka/wiki/DM0022)- EnforceNamedConstraint                        		
* [DM0023](https://github.com/dedmedved/cheburashka/wiki/DM0023)- AvoidBareReturn                              		
* [DM0024](https://github.com/dedmedved/cheburashka/wiki/DM0024)- AvoidDirectUseOfRowcount                     		
* [DM0025](https://github.com/dedmedved/cheburashka/wiki/DM0025)- AvoidGoto                                    		
* [DM0026](https://github.com/dedmedved/cheburashka/wiki/DM0026)- EnforceCaptureSPReturnStatus                 		
* [DM0027](https://github.com/dedmedved/cheburashka/wiki/DM0027)- EnforceReturn                                		
* [DM0028](https://github.com/dedmedved/cheburashka/wiki/DM0028)- EnforceTryCatch                              		
* [DM0029](https://github.com/dedmedved/cheburashka/wiki/DM0029)- AvoidOnePartNames                            		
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
* [DM0046](https://github.com/dedmedved/cheburashka/wiki/DM0046)- EnforceColumnPrefix
* [DM0047](https://github.com/dedmedved/cheburashka/wiki/DM0047)- EnforceTableAlias                                   
* [DM0048](https://github.com/dedmedved/cheburashka/wiki/DM0048)- PreferThrowToRaiserror                              
* [DM0049](https://github.com/dedmedved/cheburashka/wiki/DM0049)- PreferConstantInitialisation                        
* [DM0050](https://github.com/dedmedved/cheburashka/wiki/DM0050)- AvoidRaiseErrorOutsideTryCatch                      
* [DM0051](https://github.com/dedmedved/cheburashka/wiki/DM0051)- EnforceExplicitInsertColumnList                     
* [DM0052](https://github.com/dedmedved/cheburashka/wiki/DM0052)- CheckForInsteadOfTriggersOnTables
* [DM0053](https://github.com/dedmedved/cheburashka/wiki/DM0053)- CheckForMultipleOutputVariables
* [DM0054](https://github.com/dedmedved/cheburashka/wiki/DM0054)- CheckCallerDefinesCorrectOutputVariables
* [DM0055](https://github.com/dedmedved/cheburashka/wiki/DM0055)- EnforceSingleColumnPrefix
* [DM0056](https://github.com/dedmedved/cheburashka/wiki/DM0056)- EnforceUniqueTableAlias
* [DM0057](https://github.com/dedmedved/cheburashka/wiki/DM0057)- CheckUniqueConstraintImpliedBySubQuery
* [DM0058](https://github.com/dedmedved/cheburashka/wiki/DM0058)- PreferDropIfExists
* [DM0059](https://github.com/dedmedved/cheburashka/wiki/DM0059)- AvoidSelectInto
* [DM0060](https://github.com/dedmedved/cheburashka/wiki/DM0060)- EnforceNoCountXactAbort
* [DM0061](https://github.com/dedmedved/cheburashka/wiki/DM0061)- CheckMissingInsertColumns
* [DM0062](https://github.com/dedmedved/cheburashka/wiki/DM0062)- AvoidUnusedTempTable
* [DM0063](https://github.com/dedmedved/cheburashka/wiki/DM0063)- AvoidUsingNonLocalTempTable
* [DM0064](https://github.com/dedmedved/cheburashka/wiki/DM0064)- AvoidDroppingTempTable
* [DM0065](https://github.com/dedmedved/cheburashka/wiki/DM0065)- AvoidReadOnlyTempTable
* [DM0066](https://github.com/dedmedved/cheburashka/wiki/DM0066)- CheckMissingDefaultableInsertColumns
* [DM0067](https://github.com/dedmedved/cheburashka/wiki/DM0067)- PreferSelfAssignmentOperators
* [DM0068](https://github.com/dedmedved/cheburashka/wiki/DM0068)- AvoidExplicitCollateOnModelTables
* [DM0069](https://github.com/dedmedved/cheburashka/wiki/DM0069)- EnforceDatabaseCollationOnTempTables       
* [DM0070](https://github.com/dedmedved/cheburashka/wiki/DM0070)- AvoidProcessingHints
* [DM0071](https://github.com/dedmedved/cheburashka/wiki/DM0071)- PreferMinMax
* [DM0072](https://github.com/dedmedved/cheburashka/wiki/DM0072)- AvoidUnusedCtes
* [DM0073](https://github.com/dedmedved/cheburashka/wiki/DM0073)- CheckUniqueFilteredIndexImpliedBySubQuery (incomplete)
* [DM0074](https://github.com/dedmedved/cheburashka/wiki/DM0074)- CheckMissingNullableInsertColumns
* [DM0075](https://github.com/dedmedved/cheburashka/wiki/DM0075)- PreferMergeUsesExceptForChangeDetection
***
