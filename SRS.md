## CONTENTS
------------------
# 1 Introduction
> This Software Requirements Specification (SRS) document provides a detailed framework for the "Interactive Vehicle Configurator for MAN" project. It covers essential aspects of the configurator's functionality, the technology behind its development, and the specific usage restrictions within the SRS context.
> The configurator is designed to revolutionize the way customers and dealers interact with MAN's offerings, particularly in selecting KSWs or customer-specific requests. It allows users to access in-depth information about bus types and models, enabling them to visualize their selections with enhanced clarity. The configurator's visual aids offer a unique opportunity for customers to view and refine their vehicle choices in real-time before placing an order, thereby streamlining the decision-making process and enhancing overall user experience.
## 1.2 Scope
> The scope of the "Interactive Vehicle Configurator for MAN" project is centered around providing an innovative and user-friendly solution for vehicle customization and ordering. This configurator aims to replace the traditional method of vehicle customization, which often involves complex and unclear free-text requests within the eCON system. By introducing an intuitive and interactive platform, the configurator simplifies the process, allowing customers to visually select and customize their desired vehicles. This digital transformation in the vehicle ordering process is not only expected to enhance customer experience by providing clear, visual representations of their choices, but also aims to streamline communication between customers and MAN, reducing the likelihood of errors and misunderstandings. The configurator will offer a wide range of customizable options, including exterior and interior features, and will be seamlessly integrated with MAN's existing systems, ensuring a smooth transition and operation. This project is a significant step towards modernizing the vehicle ordering process, aligning with current technological advancements and consumer expectations.
## 1.3 Glossary
TERM | DEFINITION
-- | --
eCON | Electronic Configuration System
KSW | Kundensonderwunsch (Customer Special Request)
Gatung | Area or Components of the vehicle.
SRS | Software Requirements Specifications
User interface (UI) | The component of a software application that the user can see and interact with.
------------------
## 2.General Description
> The aim of this project is to enable customers to order the vehicles they want with the help of an easy-to-use configurator instead of free text. Thanks to this configurator, customers will be able to see the vehicles they want before placing an order. Currently, in order to make a special request for the vehicle of their choice from the eCON system, customers have to leave a message in the free text section, which can be very complicated to understand. With this project, MAN will be saved from this complex system.
## 2.1 Product Perspective
> This vehicle configurator is a cutting-edge tool, revolutionizing and simplifying the ordering process for customers. Acting as a dynamic interface with the eCON system, it seamlessly integrates into the existing ecosystem, enhancing efficiency and user experience. Rather than replacing, it complements the current framework, ensuring compatibility while introducing a user-centric design. Emphasizing collaborative integration, the configurator is positioned as a pivotal component in the evolution of MAN's vehicle ordering infrastructure, contributing to the broader automotive procurement system.

## 2.2 Product Functions: ////////////
  

## 2.3 User Characteristics
### 2.3.1 Users
> #### Customers: 
> End users actively utilizing the Configurator. This user profile includes individuals or corporate representatives aiming to personalize MAN vehicles according to their needs. The Configurator should not only offer a broad range of vehicle options but also transparently display the technical details and costs of the designed vehicle.
> #### Admin: 
> Employees at dealerships who will use the Configurator to guide customers and manage the order process. Admin must effectively use the Configurator to understand customer preferences and integrate incoming orders into the MAN system. This user profile plays a critical role in enhancing customer satisfaction and improving the order process.
> #### Manager:
>  …..

## 2.4 General Constraints
* The Configurator must be compatible with the existing MAN system infrastructure to facilitate seamless data flow and integration of updates.
* Internet access is a prerequisite for using the Configurator, ensuring customers and admins have access anytime, anywhere.
* The project budget and timeframe must be maintained within the initially defined limits for successful completion.

## 2.5 Assumptions and Dependencies
### 2.5.1 Assumptions
* Users are assumed to possess basic computer skills. However, the Configurator aims to have a user-friendly and intuitive interface.
* Necessary training and guidance resources for using the Configurator will be provided to ensure effective utilization by customers.
* Customers are expected to regularly update the Configurator, ensuring critical information like accurate pricing and stock status is always current.
### 2.5.2 Dependencies
* Continuous internet access is fundamental for the Configurator to function smoothly.
* The Configurator should be linked to the MAN system through regular and timely data integrations.

# 3.REQUIREMENTS SPECIFICATION 

## 3.1 External Interface Requirements
> * **Input Methods:** Keyboard inputs, mouse clicks
> * **Compatibility:** Ensure compatibility across various devices, browsers, and operating systems to reach a wider audience.
* > **Integration with Existing Systems:** The new configurator needs to seamlessly integrate with the existing eCON system, allowing for smooth data transfer and communication between systems.
> * **Data Input and Validation:** Define the data format required from users when configuring their vehicles. Validate inputs to prevent errors and ensure accuracy.

### 3.1.1 User Interface
> * **Intuitive Design:** The interface should be intuitive and easy to navigate, allowing users to find customization options effortlessly.
> * **Visual Clarity:** Clear and appealing visuals should represent vehicle options, colors, features, and configurations. High-quality images or 3D renders can enhance the user experience.
> * **Responsive Design:** Ensure the interface is responsive across various devices (desktop, mobile, tablet) and screen sizes.
> * **Navigation and Layout:** Intuitive menus, categories, or tabs should organize customization options logically. Users should easily move between sections without confusion.
> * **Customization Flow:** Guide users through a step-by-step process to configure their vehicle, displaying available options progressively.
> * **Real-time Updates:** Provide immediate visual feedback when users make changes. Show how modifications affect the vehicle's appearance or specifications instantly.

### 3.1.2 Hardware Interface  //MAN
### 3.1.3 Software Interface  //MAN
### 3.1.4 Communication Interface //MAN

## 3.2 Functional Requirements 
### 3.2.1 Admin Management:
> * **REQ-ADM-1:** An admin account management where admins can log into the system.
> * **REQ-ADM-2:** Admins should be able to enter data into the system.   
> * **REQ-ADM-3:** Admins should be able to delete a specific category or sub-options of the category.   
> * **REQ-ADM-4:** High-level admins must have the authority to approve the action taken.
### 3.2.2 Customize Management:
> * **REQ-CM-1:** Users should be able to select gattung options for the region they choose from the eCON system.
> * **REQ-CM-2:** Users should be able to view the features they select on the screen.
### 3.2.3 Delete Custom Option:
> * **REQ-DCO-1:**
### 3.2.4 Add Custom Option:
> * **REQ-ADO-1:**
### 3.2.5 Role Management:
> * **REQ-RM-1:** The system shall provide functionality for the Admin to manage user roles within the system. This includes creating new roles, modifying existing roles, and deleting roles if necessary.
> * **REQ-RM-2:** The Admin should be able to assign specific permissions and access levels to each user role, determining the functionalities and features available to users in different roles.

### 3.3.1 Use Case Diagrams
![image](https://github.com/bahadirsanalmis/git_deneme/assets/138588642/0aec839e-2027-413a-bd8f-b4ec314ac9f0)
### 3.3.2 Use Case
#### 3.3.2.1 Select Custom Part
#### 3.3.2.2 Export Choice
#### 3.3.2.3 Add New Custom Part
#### 3.3.2.4 Delete Custom Part
#### 3.3.2.5 Check User Role 
#### 3.3.2.6 View Selection
#### 3.3.2.7 Update Custom Part

# 4.Non-Functional Requirements
