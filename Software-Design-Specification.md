# 1. Introduction

## 1.1. Abstract

The purpose of this design specification document is to give a low-level representation for the "Health Watch" web application. It is intented to give the reader a detailed description about the core working principles i.e. structure and design of each component of the "Health Watch" system.

## 1.2. Scope

The scope and general requirements (and the detailed elicitation) can be found on [System Release Document for "Health Watch" ](https://github.com/taygungdmr/SWE573Fall16_TaygunGokdemir/wiki/Software-Release-Document-for-%22Health-Watch%22)

# 2. System Architecture Description

## 2.1. Overview of Components

System architecture diagram can be found below:

<a href="http://imgur.com/V9KwaMK"><img src="http://i.imgur.com/V9KwaMK.jpg" title="source: imgur.com" /></a>

## 2.2. Environmental Model View

This model shows the environment behavioral of the which the system is  to be implemented. Unified Modelling Language also known as UML, allows a designer to describe the associated software system with figures and analysis modelling approach.
UML is especially constructed in two domains which are:
* UML Analysis Modelling – User model and structural modelling views.
* UML Design Modelling – Behavioral and implementation modelling views.

### 2.2.1. Use-Case Diagrams

The use-case diagrams which covers the main functionalities for “Health Watch” web application are shown below.

**Actors**

_1. Registered User_

_User who provided valid credentials in order to join the program._

_2. System_

_The "Health Watch" web application itself. _

**Registered User Use-Case Diagram**

<a href="http://imgur.com/ONyoWVF"><img src="http://i.imgur.com/ONyoWVF.png" title="source: imgur.com" /></a>

**System Use-Case Diagram**

<a href="http://imgur.com/4vlsiTa"><img src="http://i.imgur.com/4vlsiTa.png" title="source: imgur.com" /></a>

## 2.3.Structure and Relationships

### 2.3.1. Database 

MySQL Database is intented to be used however in memory database within the project is integrated instead. Although, the entity-realtionship diagram for the intented local MySQL database notation can be found below.

<a href="http://imgur.com/4tZ8kO0"><img src="http://i.imgur.com/4tZ8kO0.png" title="source: imgur.com" /></a>

### 2.3.2. Web Service

Implementation to provide the backend functionalities are used by Spring Boot Framework. The Model View Controller pattern is used.

### 2.3.3. User Interface

The below user interface diagram is represented with the respect of the mock-up diagrams.

<a href="http://imgur.com/9uOaB1P"><img src="http://i.imgur.com/9uOaB1P.png" title="source: imgur.com" /></a>

The detailed mock up design document can be found [here.](https://github.com/taygungdmr/SWE573Fall16_TaygunGokdemir/wiki/Mock-Up-Design-&-Annotation)

### 2.3.4. UML Sequence Diagram

The UML Sequence Diagram for associated pages within the "Health Watch" web application can be found [here.](https://github.com/taygungdmr/SWE573Fall16_TaygunGokdemir/wiki/UML-Sequence-Diagrams)

### 2.3.5. UML Activity Diagram

#### 2.3.5.1. Sign Up Page

The UML Activity Diagram for "Sign Up" page can be found below.

<a href="http://imgur.com/bh0Ol1o"><img src="http://i.imgur.com/bh0Ol1o.png" title="source: imgur.com" /></a>

#### 2.3.5.2. My Food Page

The UML Activity Diagram for "My Food" page can be found below.

<a href="http://imgur.com/qcBLBoD"><img src="http://i.imgur.com/qcBLBoD.png" title="source: imgur.com" /></a>

#### 2.3.5.3. My Activity Page

The UML Activty Diagram for "My Activty Page" can be found below.

<a href="http://imgur.com/RSMgIPa"><img src="http://i.imgur.com/RSMgIPa.png" title="source: imgur.com" /></a>

#### 2.3.5.4. My Recipe Page

<a href="http://imgur.com/9GrTZsK"><img src="http://i.imgur.com/9GrTZsK.png" title="source: imgur.com" /></a>