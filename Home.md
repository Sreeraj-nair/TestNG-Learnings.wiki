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
1. Create a mew "Java Project". 
2. Create a new class called TestNGVerify. 
3. Write a method public void testMethod(); and try to write a @Test annotation. If the @Test annotation is not being shown go to Project Properties. Click on Java Build Path and add Library. Select TestNG and then click Next and then click "Finish". 
4. Now the TestNG libraries will get added. Click an "Apply" and Ok. 

package com.test.learntestng;

import org.testng.annotations.AfterClass;
import org.testng.annotations.AfterMethod;
import org.testng.annotations.AfterSuite;
import org.testng.annotations.AfterTest;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.BeforeSuite;
import org.testng.annotations.BeforeTest;
import org.testng.annotations.Test;

public class Annotations {
	
		//First
		@BeforeSuite
		public void beforeSuite(){
			System.out.println("beforeSuite()");
		}
		
		//Second
		@BeforeTest
		public void beforeTest(){
			System.out.println("beforeTest()");
		}
		
		//
		@BeforeClass
		public void beforeClass(){
		System.out.println("beforeClass()");
		}
	
		@Test
		public void test1(){
		System.out.println("test1()");
		}
	
		@Test
		public void test2(){
		System.out.println("test2()");
		}
	
		@AfterClass
		public void afterClass(){
		System.out.println("afterClass()");
		}
	
		@BeforeMethod
		public void beforeMethod(){
		System.out.println("beforeMethod()");
		}
	
		@AfterMethod
		public void afterMethod(){
		System.out.println("afterMethod()");
		}
	
		@AfterTest
		public void afterTest(){
		System.out.println("afterTest()");
		}
		
		@AfterSuite
		public void afterSuite(){
		System.out.println("afterSuite()");
		}

}

Output: 
[RemoteTestNG] detected TestNG version 6.14.2
beforeSuite()
beforeTest()
beforeClass()
beforeMethod()
test1()
afterMethod()
beforeMethod()
test2()
afterMethod()
afterClass()
afterTest()
PASSED: test1
PASSED: test2

===============================================
    Default test
    Tests run: 2, Failures: 0, Skips: 0
===============================================

afterSuite()

===============================================
Default suite
Total tests run: 2, Failures: 0, Skips: 0
===============================================

