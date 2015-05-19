
## Prepare the enviornment
Guide
https://share.ptc.com/sites/rd/wpg/Teams/wctag/WCTAG%20Wiki/QA/Selenium%20for%20Windchill%20QA.aspx

Comments:
1, Need to replace *.jar with radar.jar
2, Java build path and compiler should be: JDK 1.7
3,If there is a blank character in the folder name of radar.properties, we need to change the command in Eclipse.

Work flow for Git Users: CommonTest
https://share.ptc.com/sites/rd/wpg/Teams/wctag/WCTAG%20Wiki/QA/Work%20flow%20for%20Git%20Users%20Commontest.aspx

Selenium Test Script Externalization Project
http://lqatms-sh.ptcnet.ptc.com/QALink/jsp/planning/release.jsp?sub_tab=1&release_id=563&section=All

Init the radar.properties: java -jar radar.jar -i
Comment:

Testing Comments
1, *_zh_CN.xml should be stored with encoding utf-8.
2, Select a package, run with unit, then run with additional vm-arguments.
3, Checking and reviewing
 http://ah-git
4, radar.jar
java -jar radar.jar (list all parameters)
java -jar radar.jar -f radar.properties -b
java -jar radar.jar -f radar.properties -r

5, Generate language xml and test.xml from cases.csv
C:\Java\jdk1.7.0_07\bin\java -cp seleniumtool.zip com.ptc.selenium.SeleniumGenLangFiles -source C:\PTC\Selenium\repos\commontest\src_selenium -target C:\PTC\Selenium\repos\commontest\src_selenium -recurse -sourcelist C:\PTC\Selenium\repos\radar\cases.csv -suitename TEST -suitefilename C:\PTC\Selenium\repos\radar\test.xml -geninputlang zh_CN

6, Checking numkey
http://ringsend/cgi-bin/numid/search.cgi

7, English Windchill server
http://dragon.ptcnet.ptc.com:8080/


## Windchill selenium testing
-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=8000 -Dcom.ptc.test.selenium=true -Dcom.ptc.test.selenium.conf=C:\PTC\Selenium\repos\radar\radar.properties

-Dcom.ptc.test.selenium=true -Dcom.ptc.test.selenium.conf=C:\PTC\Selenium\Test\radar.properties

java -Xms512M -Xmx1024M -jar radar.jar -f radar.properties -r


C:\Java\jdk1.7.0_07\bin\java -cp seleniumtool.zip com.ptc.selenium.SeleniumGenLangFiles -source C:\PTC\Selenium\repos\commontest\src_selenium -target C:\PTC\Selenium\repos\commontest\src_selenium -recurse -sourcelist C:\PTC\Selenium\Test\cases.csv -targetlist c:\PTC\Selenium\Test\genList.txt -suitename TEST -suitefilename C:\PTC\Selenium\Test\test.xml -geninputlang zh_CN


java -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=8000 -jar radar.jar -f radar.properties -r 

jdb -connect com.sun.jdi.SocketAttach:port=8000

http://lqmuiw08rt-sh.ptcnet.ptc.com:3550/PDMPJL100

http://ah-git

git checkout -b latest_x24_m10 origin/latest_x24_m10 --track
git checkout -b WCE57 latest_x24_m10
git config remote.for-code-review.push HEAD:refs/for/latest_x24_m10
git push for-code-review

git clean -d -fx ""

Generate input files:
C:\Java\jdk1.7.0_07\bin\java -cp seleniumtool.zip com.ptc.selenium.SeleniumFileTool -source C:\PTC\Selenium\repos\commontest\src_selenium -target C:\PTC\Selenium\Test\XML -mode FILELIST -action COPY -sourcelist C:\PTC\Selenium\Test\inputfiles.txt -lang zh_CN -recurse
Text example:
com/ptc/windchill/pdmLink/dataUtil/purge/conflicts/conflictBranchPoint/ConflictBranchPoint


Wang Xian Hua Albert 
hha 
Ameya Kulkarni 
Swapnil Gupta 

solvent: Ameya and the owners


