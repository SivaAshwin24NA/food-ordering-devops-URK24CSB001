# Monolithic Architecture – Food Ordering System

## 1. Introduction
Monolithic Architecture is a software architecture in which all application modules are combined into a single application. All modules work together and are deployed as one unit.

## 2. Application Modules
1. User Management – Handles registration and login.
2. Restaurant Management – Manages restaurant details.
3. Food Menu Management – Displays food items and prices.
4. Cart Management – Manages selected food items.
5. Order Management – Handles customer orders.
6. Payment Management – Processes online payments.
7. Delivery Management – Tracks food delivery.
8. Admin Management – Manages the entire application.

## 3. Architecture Components

- **Frontend:** HTML, CSS and JavaScript.
- **Backend:** Python.
- **Database:** MySQL.

## 4. Working Process
1. Customers access the application through the frontend.
2. The frontend sends requests to the backend.
3. The monolithic backend processes all application modules.
4. The backend stores and retrieves information from MySQL.
5. The results are displayed to the users.

## 5. Advantages
- Easy to develop initially.
- Simple to deploy.
- Easy communication between modules.
- Suitable for small applications.

## 6. Disadvantages
- Difficult to maintain as the application grows.
- Changes may affect other modules.
- Scaling individual modules is difficult.
- A failure in the application can affect the entire system.

## 7. Conclusion
Monolithic Architecture combines all Food Ordering System modules into one application. It is simple to develop and deploy, but maintenance becomes difficult as the application grows.