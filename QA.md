# Load Testing Using Jmeter

**Overview **
This test measures how systems handle heavy load volumes.

**Setup and Installation for Jmeter**

Step 1: Install Java

Step 2: Download Jmeter
You can download it [here](https://jmeter.apache.org/download_jmeter.cgi). Download the latest version.

Step 3: Installation
You simply unzip the zip/tar file into the directory where you want JMeter to be installed. Switch to the bin folder and enter the command: 
  ./jmeter

Different Scenarios in Jmeter
* Get Request: https://publisher.iatistandard.org
* Post Login Request: https://publisher.iatistandard.org/login
* Get Activity Request: https://publisher.iatistandard.org/activities
* Post Activity Request: https://publisher.iatistandard.org/activity
* Check for Activity Publish Request: https://publisher.iatistandard.org/activities/checks-for-activity-publish
* Publish Activity Request: https://publisher.iatistandard.org/activity/${__Random(2202,2280,random)}/publish
* Get User Request:  https://publisher.iatistandard.org/activity/users/page/1
* Post User Request: https://publisher.iatistandard.org/activity/user
* Get Download Request: https://publisher.iatistandard.org/activity/activities/download-csv?activities=all

For a more detailed report view [here](https://drive.google.com/drive/folders/1FsqUE0WRuSUzlOgVgMn3XQNrE7hCAjjE)
# Automation in IATI
Selenium with Java language is used for automation. The around 5 elements were automated with the completion of flow. The migration of the organization from AidStream to IATI was automated for testing.

**Setup and installation for selenium**

Step 1: Download and the [Intellij](https://www.jetbrains.com/idea/download/#section=windows) or you can also download any editor.

Step 2: Install Java (minimum:1.5 version)

Step 3: Add and setup the [WebDriver Manager](https://github.com/bonigarcia/webdrivermanager/) or can download WebDriver according to your browser too.

Step 4: Add the require maven dependencies in pom.xml file.
* [Selenium](https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java)
* [TestNG](https://mvnrepository.com/artifact/org.testng/testng)
* [JavaFaker](https://mvnrepository.com/artifact/com.github.javafaker/javafaker)







