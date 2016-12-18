#1.Abstract

## 1.1.Objective

The objective of this document is to provide an overview of the system design method, design patterns, design models such as black and white box models, design of components for the "Health Watch" web application project for the class SWE 573 Software Development Practice.

## 1.2.Scope

The scope of the "Health Watch" project is to develop a web application to provide a platform for users to input their daily food consumption and activity logs in order to track nutritional intake and calorical output trends. User should be able to save meals according to the food consumption entered and save daily activity logs according to the activity spent through out the day. System is functioning for only registerated visitors (users) and has a gamification and reporting system to alert user on dangerous and healthy times as well as the graphical visualization of the nutiritional intake and calorical output.

# 2. OS and System Requirements 

## 2.1. Operating Systems Supported

The purpose of the "Health Watch" project is to develope a web application running on an object oriented programming language Java. This application should work on Windows OS and use Tomcat and MySQL Database.

## 2.2. System Requirements

The general annotations of what has to be achieved within the scope of the project has given below.

1. The user will be able to register to the system with the credential provided such as:

* Date of Birth
* Gender
* Height
* Weight
* Notes: Goals, desired weight, nutrition, etc.

2. User must be able to update profile information as they gain or lose weight.

3. User will be search food consumption to save as a meal as well as the activity spent throughout the day.

4. Nutritional and calorical trend will be displayed in the dashboard in order to inform the user daily. History of data - within the range of time interval selected - will be also selected by the user.

5. BMI should be calculated by user's weight and height input. 

The detailed requirements elicitation can be found [here](https://github.com/taygungdmr/SWE573Fall16_TaygunGokdemir/wiki/Software-Requirements-Elicitation).

# 3. Known Issues, Limitations and Restrictions

## 3.1.Known Issues

**3.1.1. Save Functionality:** Saving added meals and activities functionality is not implemented due to the time restriction and lack of development knowledge.

**3.1.2. My Profile, My Food and My Activity Pages:** My Profile, My Food and My Activity pages are not added due to the time restriction and lack of development knowledge.

**3.1.3. My History:** My History page is not added on the application. It was also intented to implement graphical visualization of the nutritional intake and calorical output to display the trend within the selected time interval by the user.

**3.1.4. Recipe:** Recipe functionality is not added. It was intented to be a feature for a user to create original food selection which is not listed in the food API such as Karniyarik or Iskender Kebab.

**3.1.5. In Memory:** Activity List is stored as in memory database system within the Java Project instead of a local MySQL Database. 

## **3.2. Dependencies**

Spring Boot framework is used to build the project for the server side. JavaScript frame work is used for the web application side.




