# Activity 6 – API Gateway and Best Practices

## 1. What Does an API Gateway Do?

An API Gateway provides a single entry point for clients
to communicate with multiple microservices.

### Main Responsibilities

1. Request Routing:
   Routes incoming client requests to the appropriate service.

2. Authentication and Authorization:
   Verifies user identity and access permissions.

3. Rate Limiting:
   Controls the number of requests to prevent overloading services.

4. Load Balancing:
   Distributes incoming requests across available service instances.

### Example – Food Ordering System

When a customer places an order through the mobile application,
the API Gateway receives the request and routes it to the
Order Service.

The Order Service processes the request and communicates
with other required services when necessary.

## 2. Five Microservices Best Practices

### 1. Single Responsibility
Each microservice should focus on one specific business function.

Example: Order Service manages customer orders.

### 2. Loose Coupling
Services should communicate through well-defined APIs
without depending heavily on each other's internal implementation.

### 3. Independent Deployment
Each microservice should be deployable independently
without requiring the entire application to be redeployed.

### 4. Fault Isolation
A failure in one microservice should not bring down
the entire application.

### 5. Independent Scaling
Each microservice should be scalable according to
its individual workload and resource requirements.

## Conclusion

An API Gateway simplifies communication between clients
and microservices by providing a single entry point.

Following microservices best practices improves
maintainability, scalability, flexibility and reliability.