# Overview
This open-source project is meant to serve following purpose:
1. A working sample to demonstrate real-time transcription capability of Amazon Transcribe with Java based applications.
1. A reference code to help with the design and Transcribe WebSocket APIs required to integrate your Java application code with Amazon Transcribe for real-time transcription. 
1. A step-by-step guide to Mavenize your java project and automate the build.

Amazon Transcribe is an AI service offering part of AWS AIML stack that automatically converts speech to text and supports variety of languages. For details, refer [AWS documentation](https://docs.aws.amazon.com/transcribe/latest/dg/what-is-transcribe.html)

The supplied sample code can be used as-is or adjusted such that it can be part of your Java code. Regardless of where the app is deployed (i.e., whether on-prem server, your local workstation, AWS environment or other Cloud), as long as the app has network path open to invoke Amazon Transcribe service, the code should function as expected. 

**The solution contains following key resources:**
1. **App.java** under package com.example.myapp. This is the java program that takes stream of the audio data from your computer's microphone and transcribes streaming audio to text in near real-time. The transcription is returned progressively to the app, and transcribed segments are printed on your computer’s standard output, with each response containing more transcribed speech until the entire segment is transcribed. Click [here](https://github.com/aws-samples/machinelearning-amazonai-amazontranscribe/blob/main/myApp/src/main/java/com/example/myapp/App.java) to navigate to the java code.
1. **pom.xml** under the project root is the sample pom file to mavenize and build the java application jar with all of its dependencies. Click [here](https://github.com/aws-samples/machinelearning-amazonai-amazontranscribe/blob/main/myApp/pom.xml) to navigate the pom file.  
1. **myapp-1.0-SNAPSHOT-jar-with-dependencies.jar** under the project “target” is compiled app that can be run to see the app in action without performing section “Step 2” and “Step 3” of the “Deployment Steps” section below. Click [here](https://github.com/aws-samples/machinelearning-amazonai-amazontranscribe/blob/main/myApp/myapp-1.0-SNAPSHOT-jar-with-dependencies.jar) to navigate to the jar file.

Tooling and technologies used to realize the solution are:
1. JDK 
1. Apache maven
1. AWS Services: AWS IAM, S3, AWS CLI, AWS SDK 2.x, and Amazon Transcribe. 

Below are the steps to follow to build and run the provided sample app. 

# Deployment Steps
There are four main steps in launching this application from scratch. Follow all the instructions as outlined, if you want to setup and build the application locally yourself. As an alternate, you can run the provided compiled app jar file by only completing sections “Step 1” and Step 4”. 
 
## Step 1. Prepare an AWS Account and Environment
1. Install AWS CLI : Follow installation steps outlined [here](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html).
1. Follow the instructions outlined under section [Step 1: Set up for this tutorial](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/get-started.html#get-started-setup) to setup AWS Account and IAM User.

Note – Only complete “Step 1: Set up for this tutorial”. Other sections following it do not apply to this project. 

If you created a new AWS account, be sure you’ve signed up for the AWS S3 and Amazon Transcribe services.

3. Perform below to attach additional policies to IAM user “TestSDK” created in previous step:
> 1. Go to the IAM user “TestSDK”.
> 1. Under Set permissions, select Attach existing policies directly.
> 1. In the list of policies, select the checkbox for the AmazonTranscribeFullAccess policy. Choose Next: Tags.
> 1. Choose Next: Review. Then choose Add Permissions.
4. Run aws configure command to set the credentials for “TestSDK” user, and
> 1. Set “AWS Access Key ID” and “AWS Secret Access Key” to the value from credential file for “TestSDK” user (i.e., the file saved in step # 2 above).
> 1. Set “Default region name” to “us-west-2” 
  
For details on instructions, refer documentation [here](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html)

## Step 2. Create the project with sample java app
To create the project for this app, you first create a Maven project. Next, you configure your project with a dependency on AWS SDK for Java and for any AWS service you use, for example Amazon Transcribe Streaming, S3 etc. Then you configure the Maven compiler to use Java 1.8.
1. Create the Maven project
> 1. Open a terminal or command prompt window and navigate to a directory of your choice to create maven project, for example, your Desktop or Home folder etc. 
> 2. Use the following command to create a new directory called "myapp":

mvn -B archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DgroupId=com.example.myapp -DartifactId=myapp

> 3. Verify that a directory "myapp" is created with a project configuration file (pom.xml) and "src" directory containing basic Java class.

2. Configure your project for dependencies 
> 1. cd myapp
> 2. Replace pom.xml file in the directory "myapp" that you created in the previous procedure, with [pom.xml](https://github.com/aws-samples/machinelearning-amazonai-amazontranscribe/blob/main/myApp/pom.xml) file. 

Notice that the dependencyManagement section in the file contains a dependency to the AWS SDK for Java and the dependencies section has a dependency for Amazon Transcribe streaming and S3. The Apache Maven Compiler Plugin is configured in the build section to use Java 1.8.

3. Update project to use sample java code
> 1. In your project folder "myapp", navigate to the directory src/main/java/com/example/myapp. 
> 1. Replace the existing "App.java" file with this [App.java](https://github.com/aws-samples/machinelearning-amazonai-amazontranscribe/blob/main/myApp/src/main/java/com/example/myapp/App.java) file. 

## Step 3. Build the application
Perform following steps to build the application jar for sample code using maven project created above: 
1. On the terminal or command prompt window, navigate to your project directory "myapp". 
1. Use the following command to build your project:
 
   mvn package

1. A successful completion of build should result in target directory in your project with SNAPSHOT jars and other resources. Content of the target directory should look like below:

  ![](https://github.com/aws-samples/machinelearning-amazonai-amazontranscribe/blob/main/myApp/images/Verify-Build.png)

## Step 4. Run the application
Option 1: To run the application jar built using instructions provided in above sections.
1. Open a terminal or command prompt window and navigate to your project directory myapp. 
1. Use the following command to run the application.

   java -jar myapp-1.0-SNAPSHOT-jar-with-dependencies.jar
		

Option 2: To run application jar provided in this project.
1. Open a terminal or command prompt window and navigate to the directory where the jar file myapp-1.0-SNAPSHOT-jar-with-dependencies.jar is saved.
1. Use the following command to run the application.

   java -jar myapp-1.0-SNAPSHOT-jar-with-dependencies.jar

_Console output like below indicates a successful launch of the app:_

  ![](https://github.com/aws-samples/machinelearning-amazonai-amazontranscribe/blob/main/myApp/images/Verify-Launch.png)

_Start speaking to your mic and see the transcribed output displaying on the same console. For e.g. console output for audio “Mm hmm Hello, welcome to Amazon Transcribe” should look like:_

  ![](https://github.com/aws-samples/machinelearning-amazonai-amazontranscribe/blob/main/myApp/images/Test-Run.png)