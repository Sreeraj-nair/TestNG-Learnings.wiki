# TestNG Learnings

### What is TestNG? 
TestNG is a testing framework. It is inspired by JUnit and NUnit but introducing some new functionalities that make it more powerful and easier to use. Such as: 
- Annotations
- Run your tests in arbitrarily big thread pools with various policies available. 
- Support for data-driven testing (with @DataProvider)
- Powerful execution model (no more TestSuite)
- Supported by a variety of tools and plug-ins (Eclipse, IDEA, Maven etc)

TestNG is designed to cover all categories of tests: unit, functional, end-to-end, integration, etc. 

### How to configure TestNG in Eclipse? 
- 1. Open Eclipse. Go to "Help", then click "Marketplace". 
- 2. Search for "TestNG" and then hit "Go". 
- 3. Click on "Install". TestNG M2E Integration Optioal. 
- 4. Select both and click "Confirm" button. 
- 5. Accept the license
- 6. It will take some time to install. Restart the eclipse, and TestNG should be available for use. 

### Which is the latest version of Eclipse? 
Eclipse Neon. 

### How to test or check whether TestNG was installed successfully? 
Create a mew "Java Project". Create a new class called TestNGVerify. Write a method 
public void testMethod(); and try to write a @Test annotation. If the @Test annotation is not being shown go to Project Properties. Click on Java Build Path and add Library. Select TestNG and then click Next and then click "Finish". 
Now the TestNG libraries will get added. Click an "Apply" and Ok. 

 ` public class TestExample`
  `{`
      `@Test`
      `public void testTestNG(){`
      `System.out.println("Right click and Run as TestNG test");`
      `}`
  `}`


