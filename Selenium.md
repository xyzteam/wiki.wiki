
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


