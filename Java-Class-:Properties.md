# Java Class :Properties

### Points to Remember about properties object
1. The properties object contains key and value pair both as a string
2. Can be used to get property value based on the property key
3. Can be used to get properties of system
4. Advantage of properties file:Recompilation is not required, if information is changed from properties file

### Defining Properties File
1. Create a file with extension .properties
* Example:
    * tst.properties
    * st4.properties
    * prd.properties
2. we can use # to comment property entry

### Sample Code Snippet to Create Property Object and writing it to a file
`import java.util.*;  `
`import java.io.*`
    `Properties p=new Properties();  `
    `p.setProperty("name","Sonoo Jaiswal");  `
    `p.setProperty("email","sonoojaiswal@javatpoint.com");  `
    `p.store(new FileWriter("info.properties"),"Javatpoint Properties Example"); ` 

### Sample Code Snippet to load a properties file
1. Create Sample properties file with following Content: testDataConfig.properties
* appUrl="http://wwww.google.com"
* user=rajendra
* password=prasad
2. Code Snippet to Load and use Properties file: testDataConfig.properties

*  `import java.util.*;  `
*  `import java.io.*;  `
*  `FileReader reader=new FileReader("db.properties");  `
*  `Properties p=new Properties();  `
*  `p.load(reader);  `
*  `System.out.println(p.getProperty("user"));  `
*  `System.out.println(p.getProperty("password"));`  


