Welcome to the superlists wiki!

- Installation - Issues with firefox driver, hence used chrome driver.
- The tutorial was developed using Django 1.8 and the latest version of Django 1.9 conflicts with some of the aspects of the code. 
- Ex. csrf_token error. Solution: exempt the csrf token from the page.
- Chapter 3-6 - **Django 1.9 errors(in terms of testcase failure)**
- The template inheritance of Django is an efficent way of excluding the redundant code of the templates.
- No error of Django 1.9 for Chapter 7 (CSS).
- I learnt the initial integration of Travis CI with my Test Driven Development project. Currently paused the integration when I came across the chrome driver installation for functional tests in Travis. Sauce lab is an efficient alternate solution for cross browser testing.
- Chapter 8&9(Deployment and automation - Skimmed):
I knew the concept of having development branch and then merging into master. The concept of staging site cleared it more as we can have a test site which is separate from the live site and we can play with the test cases and integration. Furthermore, chapter 9 tells more about automation for deployment using a tool called Fabric. This tutorial is the basis for understanding automation and some parts of continuous integration but there are better ways to achieve automation.
- Chapter 10(Input Validation & organization test):
Catching a validation error is a new concept learned in python.I have used the generic try-catch.
Updating the view in the same page like manipulating the DOM in Javascript.
* Functional test - no errors
* Unit tests - Two errors
- Integrated Coverage with the project and I am excited to use it. Knowing which part of code is not tested with additional help of missing statements is really great.
- 