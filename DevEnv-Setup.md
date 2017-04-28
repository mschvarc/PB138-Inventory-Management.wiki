Project uses Hibernate Metamodel. To support this in IDEA follow these steps:

1. run 'mvn clean install' from the project root
2. From IDEA: Build > Build project (ignore any errors)
3. Open IDEA Settings > Build, Execution, Deployment > Compiler > Annotation Processors
4. Enable annotation processing
5. Obtain processors from project classpath
6. Select: Module content root
7. Production sources: target\generated-sources\annotations  (On Linux use forward slash /)
8. Test sources: target\generated-sources\annotations (On Linux use forward slash /)
9. Apply. Do **not** specify Processor FQ Name
![Usage image](https://lh5.googleusercontent.com/og7HW0zSSzp312j7MqfrS0572_QIive8KQ9VLgnOsM-NsG_g4cc5SbomC-228YuKZ_iCOE1ufZIKhA=w1920-h1093-rw)
