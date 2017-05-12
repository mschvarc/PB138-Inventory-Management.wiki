To deploy this project using IDEA Pro follow these steps:
1. Download [Apache Tomcat Core ZIP](http://tomcat.apache.org/download-90.cgi)
2. Extract the ZIP
3. If using IDEA Pro: Enable 'Tomcat and TomEE Integration' plugin support and resart
4. Run/Debug Configuration > Tomcat Server, point to extracted ZIP directory
5. Run/Debug Configuration > Deployment: Artifact: inventory-management-web:war (do not use exploded deployment)
6. Run/Debug Configuration > After launch: http://localhost:8080/
7. Start the above configuration
8. Done, main webpage should open


Manual deployment:
1. mvn clean install
2. Start Tomcat
3. Deploy web/target/inventory-management-web.war manually (via CLI or other tool)
