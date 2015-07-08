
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
__________________________________________________________________________________________________________
**Example of displaying content in different languages.
   i.e. either by defining manually or detecting system language.**
__________________________________________________________________________________________________________
**Commit 6 [17/06/2015]**
__________________________________________________________________________________________________________
**adding locale property in .yml file for retrieving about which locale to pass in.**

       For e.g. 'locale: hi_IN' 
         by passing above locale the content will be displayed in hindi language.

       For e.g. 'locale: en_US' 
          by passing above locale the content will be displayed in english language.

 After defining locale there is need to retrieve system locale.

       System.out.println("Getting locale:" + appProperties.getLocale());
       Locale.setDefault(new Locale(appProperties.getLocale()));

       The above code will fetch system locale and will set it.

Printing the message:

        System.out.println(ResourceBundle.getBundle("MessagesBundle").getString("hello.text"));

        The above line will print that message which will be stored in 'hello.text'

  Message defined in hello.text

          hello.text=Hello text for application

  Defining locale in AppProperties file.

          private String locale;

          public String getLocale(){
              return this.locale;
          }

          public void setLocale(String locale) {
               this.locale = locale;
          }
__________________________________________________________________________________________________________
**Commit 7 [17/06/2015]**
__________________________________________________________________________________________________________
**Adding es_MX locale and hi_IN removed.** 

       -locale: hi_IN(Removed)
       +locale: es_MX(Added)

        Added Spanish language in locale.

__________________________________________________________________________________________________________
**Commit 8** [17/06/2015]
__________________________________________________________________________________________________________
 Adding new structure for messages yml file. This will be use for default i18n.
    
    **Adding yml structure**
        _ --src/main/resources/MessagesBundle/EN/system.yml_

           welcome: Welcome to the web
      
           Error:
           PageNotFound: {0} not found. Please press home.
 
           _src/main/resources/MessagesBundle/ES/system.yml_

           welcome: Bienvenidos a la web.
      
           Error:
           PageNotFound: {0} extraviado. Por favor presione casa.
__________________________________________________________________________________________________________
**Commit 9** [07/07/2015]
__________________________________________________________________________________________________________
 Removing implementation of Spring message bundle usage. We are going to implement custom message resolver.
      
      **ApplicationSetup.java**
           Removing use of resource bundle to implement the functionalities using custom methods.

      **MessagesBundle_en_US.properties**
           Removed properties file related to resource bundle as they were only to test the working of        ResourceBundle

       **messagesBundle_es_MX.properties**
           Removed properties file related to resource bundle as they were only to test the working of        ResourceBundle
__________________________________________________________________________________________________________
**Commit 10** [08/07/2015]
__________________________________________________________________________________________________________
 Adding custom message bundle that reads from file structure and build dictionary to serve based on locale.

**Yaml files**

     **application-dev.yml**
          Adding locale to yaml file.

     **application.yml**
          Adding locale to yaml file.

**Interface**

      **MapDictionaryService.java**
            Adding interface having getValue method with key parameter.

**Implementation Class**

      **MapDictionaryServiceImpl.java**
            Implementing MapDictionaryServic interface to define functionality of the method.This method will get the values from properties file according to requirement.And the locale will be fetched from yaml file.

**Properties File**

     **error.properties**
         Adding error messages with message numbers.

     **system.properties**
         Adding system messages.
