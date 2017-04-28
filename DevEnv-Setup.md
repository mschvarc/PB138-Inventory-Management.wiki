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
![](https://lh4.googleusercontent.com/xSo_CzMBZ2cAY33i2LK_cjzusf4xkyH9x-ywZA8W_W1dslRZncID-7b87n4hq7bdEsQ3Qxt33lAj4w=w1920-h1093-rw)
