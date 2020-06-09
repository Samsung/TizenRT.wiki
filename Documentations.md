## Contents
- [Porting Guide](#porting-guide)  
- [User Guide](#user-guide)  
- [API Reference](#api-reference)  
- [Coding rules](#coding-rules)  
- [Commit rules](#commit-rules)  
- [Release Notes](#release-notes)

## Porting Guide
Please find it [here](https://github.com/Samsung/TizenRT/blob/master/docs/Porting_Guide.md).

## User Guide
#### Installation
- [Getting Started](https://github.com/Samsung/TizenRT/blob/master/README.md)  
- [How to install Kconfig-frontend](https://github.com/Samsung/TizenRT/blob/master/docs/HowtoInstallKconfigFrontend.md)  
- [Board-Specific tools like programming](https://github.com/Samsung/TizenRT#supported-board--emulator)

#### Application
- [Application overall](https://github.com/Samsung/TizenRT/blob/master/apps/README.md)  
- [How to add new application](https://github.com/Samsung/TizenRT/blob/master/apps/HowtoAddNewApp.md)  
- [How to add TASH commands](https://github.com/Samsung/TizenRT/blob/master/docs/HowToAddTASHCMD.md)  
- [Shell commands list](https://github.com/Samsung/TizenRT/blob/master/apps/system/utils/README.md)  
- [How to use the timers](https://github.com/Samsung/TizenRT/blob/master/docs/HowToUseTimer.md)  
- [How to use Task Monitor](https://github.com/Samsung/TizenRT/blob/master/docs/HowToUseTaskMonitor.md)

#### SmartThings (Cloud Connection)
- [How to develop things using ST Things](https://github.com/Samsung/TizenRT/blob/master/docs/HowToDevelopThingsUsingSTThings.md)  

#### Protocols
- [How to use IoTivity (OCF)](https://github.com/Samsung/TizenRT/blob/master/docs/HowToUseIotivity.md)  
- [gRPC](https://github.com/Samsung/TizenRT/blob/master/external/grpc/README.md)  
- [Protobuf](https://github.com/Samsung/TizenRT/blob/master/external/protobuf/README.md)  

#### Audio
- [How to use Tinyalsa](https://github.com/Samsung/TizenRT/blob/master/docs/HowToUseTinyAlsa.md)  

#### Task Manager
- [How to use Task Manager](https://github.com/Samsung/TizenRT/blob/master/framework/src/task_manager/README.md)

#### FileSystem
- [How to use ROMFS](https://github.com/Samsung/TizenRT/blob/master/docs/HowToUseROMFS.md)  
- [How to use SmartFS](https://github.com/Samsung/TizenRT/blob/master/docs/HowToUseSmartFS.md)  

#### Debug methods
- [Shell commands list](https://github.com/Samsung/TizenRT/blob/master/apps/system/utils/README.md)  
- [How to use RAMDUMP](https://github.com/Samsung/TizenRT/blob/master/tools/ramdump/HowToUseRamdump.md)  
- [Logging System](https://github.com/Samsung/TizenRT/blob/master/docs/HowToUseLoggingSystem.md)  
- [Ttrace](https://github.com/Samsung/TizenRT/blob/master/tools/ttrace_parser/README.txt)  

### [TroubleShooting](https://github.com/Samsung/TizenRT/blob/master/docs/TroubleShooting.md)  

## API Reference
Please find it [here](https://github.com/Samsung/TizenRT/blob/master/docs/API_Reference/README.md).  
> **NOTE**  
> On Protected build, it has limitation of using above because separation of kernel and user binaries prevents  
> calling some kernel functions which manage kernel internal operation.  
> Please find the [API lists](https://github.com/Samsung/TizenRT/blob/master/docs/ProtectedBuildGuide.md#available-apis) with Protected build option.

## Configuration Description
Please find [Configurations Description]( http://htmlpreview.github.com/?https://github.com/Samsung/TizenRT/blob/master/docs/TinyAra_Config_Variables.html).

## Coding rules
Basically we follow Tizen Coding rules except R04.  
We recommend using braces even if it has single statement.  
Here is a [link](https://wiki.tizen.org/Native_Platform_Coding_Idiom_and_Style_Guide#C_Coding_Style).  
M means Mandatory, R means Recommendation.

### Script to apply our C and C++ coding rule
There are two **formatter.sh** to apply our coding rules at *tools* folder.  
Please find them [here](https://github.com/Samsung/TizenRT/blob/master/tools/HowToUseFormatter.md).

### Branch for handling typographical errors & coding rule violations
Please use **typo_codingrule** branch to fix typographical errors and to fix coding rule violations.  
Commits of that branch will be squashed and be merged into master periodically.

## Commit rules
1. Don't use past tense on commit title.  
   ```
   arch/s5j: added i2s peripheral to support audio (X)
   arch/s5j: add i2s peripheral to support audio (O)
   ```
2. Please fill where (folder location) and what you modify on commit title.  
   If your changes includes several different folders, please specify with commas.
   But if it includes different changes or it can be splitted by another topic, split them as different commits. 
   ```
   arch/s5j: add i2s peripheral to support audio (O)
   add i2s peripheral to support audio in arch/s5j (O)
   arch, build: change blah blah (O)
   add i2s peripheral to support audio (X)
   ```
3. Please keep short title length.  
   It makes ```git log --oneline``` beautiful (easy to see).
   ```
   framework/st_things : Remove the logic that managed the device with… (X)
   framework/st_things : Remove the device management which uses hash (O)
   ```
4. Please add an empty line at second line of commit message to distinguish title and description.
   This is good to ```oneline``` command as well.
   ```
   arch/s5j: add i2s peripheral to support audio
   
   Description starts here. 2nd line is empty.
   ```
5. Please fill commit description what you do in detail.
6. Don't mix different kinds of changes like formater and code logic change.
7. To modify your commit which is in pull request, amend original one.  
   Don't make a new commit to do it.
   ```
   arch/s5j: add i2s peripheral to support audio <- 1st commit
   arch/s5j: fix i2s <- 2nd commit (X)
   ```
8. After making pull request, Don't update yours using ```git pull```.  
   Please use ```git rebase``` instead of ```pull```.  
   ```pull``` makes unnecessary commit like ```Merge branch 'master' into ```.  
   That redundant commit is not helpful to developer and maintainer.

## Release Notes
- [v2.0](https://github.com/Samsung/TizenRT/releases/tag/2.0_Public_M2)  
- [v1.1](https://github.com/Samsung/TizenRT/releases/tag/1.1_Public_Release)  
- [v1.0](https://github.com/Samsung/TizenRT/releases/tag/1.0_Public_M1)