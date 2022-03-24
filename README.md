# ASP.NET Core Angular Enterprise eCommerce Platform

Full-stack enterprise eCommerce application built using **ASP.NET Core** and **Angular**, demonstrating modern architecture, scalable backend design, and production-style frontend development.

Repository: https://github.com/keithevans1019/aspnet-core-angular-enterprise-ecommerce

Author: Keith Evans  
GitHub Username: keithevans1019

---

# Overview

This project demonstrates how to build a **complete enterprise-level eCommerce application** using ASP.NET Core and Angular.

The application showcases real-world architecture and development practices used in professional software systems. It combines a robust backend API with a modern Angular frontend to deliver a full shopping platform including authentication, product browsing, ordering workflow, and payment integration.

This repository is intended as a **learning resource for developers who want to understand how enterprise applications are structured and implemented using modern .NET technologies.**

---

# Key Learning Areas

## Angular Development

- Angular Lazy Loading
- Angular Routing
- Angular Reactive Forms
- Multi-Step Checkout Wizard
- Reusable Form Components
- Form Validation
- Async Validation
- Angular Interceptors
- Observables and Reactive Programming
- Angular Material Components
- Bootstrap Integration

---

## ASP.NET Core Development

- ASP.NET Core Web API
- Clean Multi-Layer Architecture
- Repository Pattern
- Unit of Work Pattern
- Specification Pattern
- Dependency Injection
- Automapper Integration
- Custom Middleware
- Extension Methods
- Consistent API Error Handling
- Modular Service Layer

---

# Enterprise Features

This project demonstrates several enterprise-level application features including:

- JWT Authentication using ASP.NET Identity
- Multiple DbContext configuration
- Paging, Sorting, Searching and Filtering
- Client-side and Server-side Caching
- Azure Redis Cache
- Stripe Payment Gateway Integration
- Multi-Step Checkout Process
- Separation of Application Layers
- Cloud-ready deployment structure

---

# Server-Side Technologies

- ASP.NET Core
- C#
- Entity Framework Core
- Generic Repository Pattern
- Unit of Work Pattern
- Specification Pattern
- Azure Redis Cache
- SQL Database
- Swagger API Documentation
- Stripe Payment Integration

---

# Client-Side Technologies

- Angular
- TypeScript
- Bootstrap
- ngx-bootstrap
- Angular Material
- RXJS
- Reactive Forms
- Lazy Loading Modules

---

# Project Architecture

The solution follows a layered architecture to separate responsibilities across the application.

API Layer  
Handles controllers, middleware, DTOs, request processing, and error handling.

Core Layer  
Contains business logic, domain entities, and interface definitions.

Infrastructure Layer  
Implements repositories, data access logic, and persistence services.

Client Layer  
Angular frontend responsible for UI, user interactions, and API communication.

This structure improves scalability, maintainability, and testability.

---

# Development Setup

The application consists of two primary components.

Backend API built using ASP.NET Core  
Frontend client application built using Angular

During development, both applications run independently and communicate via REST APIs.

---

# Payment Integration

The application includes Stripe payment integration for order checkout.

For development and testing, only Stripe test cards should be used.

---

# Disclaimer

This project is provided for educational purposes to demonstrate enterprise development practices using ASP.NET Core and Angular. Implementations are intended for learning and demonstration purposes.

---

# Author

Keith Evans  
GitHub Username: keithevans1019