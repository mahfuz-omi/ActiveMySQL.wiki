 **Project Dependencies**:

   1)mysql-connector-java.jar(any version).
   2)ActiveMySQL.jar.

**How to start**:

   1) Add ActiveMySQL.jar and mysql-connector-java.jar to your project and include them to your classpath.

   2) The Class which will act as a Table for mysql and whose member will be saved as columns on that table must extend 
activemysql.Model. No method is needed to override.Let, the Class is Sample.

   3) Sample Class must have some annotations such as: database name, mysql username, mysql password. if database name is not provided, this library assumes that the database name is "test".So, in mysql, there must be a database with name "test". This is pre-requisite. Default value for username is "root" and password is "". The table name for Sample class will be the The name of the class itself. Column names will be the names of the fields(private,public,protected,default) of the class.

   4) Sample class must have setter method strictly followed Java Conventions. Such as-

`private String myName;   `
`public void setMyName(String myName)`
`{`
   `this.myName = myName;`
`}`

   5) Operations supported by this library is create,insert,select. More operations will be added on future versions.

   6) Create an object of your class, in this case, Sample. Sample object may have several constructors or may call several methods. Meanwhile,Save the object by calling sampleObject.save(). In mysql, the current value of the object will be saved.

