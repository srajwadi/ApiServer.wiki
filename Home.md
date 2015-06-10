
This example reads properties from Yaml file instead of reading it from properties file.

Gradle version:2.2.1

What is Yaml?
	YAML is a flexible, human readable file format that is ideal for storing object trees.
In Yaml the data is being represented in hierarchical strucuture.Yaml file can be saved using .yml extension. Yaml files can be kept under config or resources directory.

In this project .yml file is kept under config directory.

This example focuses on reading complex objects using .yml file. 

Example of .yml file:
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

Example:
	@Value("${name}")
	private String name;
