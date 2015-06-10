
This example reads properties from Yaml file instead of reading it from properties file.

Gradle version:2.2.1

**What is Yaml?**
     YAML is a flexible, human readable file format that is ideal for storing object trees.
In Yaml the data is being represented in hierarchical strucuture.Yaml file can be saved using .yml extension. Yaml files can be kept under config or resources directory.

In this project .yml file is kept under config directory.

This example focuses on reading complex objects using .yml file. 

**Example of .yml file:**

	name: Production
	version: 0.1
	releaseDate: 1/1/2005

	server:
	  name: CI
	   host:
	    ip: 127.0.0.1
	    port: 3306

Mainly two ways are being defined for reading properties from .yml file
          1.Using collections.
          2.Using @Value annotation
          
Using @Value annotation:
	@Value(“${property}”)
	private [Datatye] [variable_name];

**Example:**
	@Value("${name}")
        private String name;

----------------------------------------------------------------------------------------------------------
                                            **COMMITS**                        
----------------------------------------------------------------------------------------------------------
**COMMIT-1: [Date:05/06/2015])**
__________________________________________________________________________________________________________
**Initial commit:**
	In initial commit some required files are being made like
		.gitignore
		 License
		 ReadMe		
__________________________________________________________________________________________________________
**COMMIT2: [Date:05/06/2015])**
__________________________________________________________________________________________________________
Adding lending page and gradle build:
	Creating following files:
		build.gradle:
			 file for adding configuration related to project.
		index.jsp
			 file to run sample.
		settings.gradle
                         For defining rootProject name.
__________________________________________________________________________________________________________
**COMMIT-3: [Date:08/06/2015])**
__________________________________________________________________________________________________________
Adding profile support for spring application. Tests are there to check profiles with supplied switch as well as particular overrides.
	
	In this commit the profiles are being added in .yml file which is being used instead of properties file.The data is being fetched on the basis of active profile i.e. the profile which is active at the time of project execution.
	To check particular profile has been fetched or not the test cases have been written.

Three .yml files are created:

	1.application-default.yml
	2.application-dev.yml
	3.application.yml

	The above .yml file contains data about the profiles.

**Interface:**

            ProfileService.java
                This interface provides the method which needs to be implemented further.

**Implementation class:**

	 ProfileServiceImpl.java
        	This class intantiate value of name using @Value annotation.
	        	 @Value("${name:World}")
		         private String name;

**Main Class:**

	  ApplicationSetup.java
		This class is defined to execute the functionality of ProfileService.

**Test Classes:**

		SampleApplicationTest.java
			This test class checks whether the output is coming according to the parameter and if 
                         not then it will print the default message which is Wrong output along with the  
                         parameter passed.
		SpringSampleApplicationTest.java
			This test class checks for the existance of the beans.
__________________________________________________________________________________________________________
**COMMIT-4: [Date:09/06/2015])**
__________________________________________________________________________________________________________
Adding more configuration to show how group of properties can be read. 
	Some unecessary files are being deleted.
          
           Removing unnecessary .yml file.

**Interface:**

          ProfileService.java
               changing method name from getMessage() to getToString()
**Implementation Class:**

          ProfileServiceImpl.java
               Mapping of properties using @Value annotation.
               Replacing getMessage() with getToString()
**Main Class:**

          ApplicationSetup.java
               Replacing getMessage() with getToString()
**Test Class:**

          SampleApplicationTests.java
              Passing parameters in the test cases.
__________________________________________________________________________________________________________
**COMMIT-5: [Date:09/06/2015])**
__________________________________________________________________________________________________________

        AppProperties.java
              Defining getters and setters for the properties which are to be retrieved from .yml file
        ApplicationSetup.java
              Adding configuration of AppProperties.java into main class file.