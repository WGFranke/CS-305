# CS-305

Artemis Financial is a consulting firm that provides financial plans including savings, retirement, and insurance to individuals. They wanted to modernize their operations by updating their RESTful web API. Their main requirment they had was to protect sensitive financial plans and data from external threats and to mitigate vulnerabilities in their software. 

I was able to identify several risks to Artemis's software including outdated dependencies like Spring Boot2.2.4 RELEASE and Tomcat Embed Core. Secure code is the foundation of business integrity and gaining trust with customers. Software security adds not only technical safety but helps protect the companies reputation, legal compliance, and prevents loss of data and money. 

The most helpful part of the assessment was using dependency-check report to see the vulnerabilities. It provided a data-driven look at the risks with the software. The most challenging aspect assessment was doing manual checks for CRUDController.java and MyDateTime.java to identify possible mapping that could lead to data leaks or errors.

I increased security layers by looking at structural changes. I proposed spring-boot-starter-security to enforce authentication. I also recommended using other testing tools early in development to catch any vulnerabilites from the beginning. 

To ensure the application remained functional and secure after refectoring I ran a regression test to ensure features still worked. After refactoring the code I ran another dependency-check to see if new vulnerabilites were introduced.

Maven and dependency checks will help be very helpful in future. I am excited to use/learn more about Maven for assignments and personal projects in the future!

This project taught me a lot and gave me great knowledge to share with future job prospects. Showing I have the skills to run a dependency check and read the results show I can implement what I learn. I also had a lot of points in the project I got stuck on. Sharing my critical thinking skills and problem solving skills to future employers will show them I am able to push through problems and not get discouraged by them. 
