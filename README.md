# RezeptManager – Full-Stack Recipe Management Application

![Java](https://img.shields.io/badge/Java-17-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4-green)
![React](https://img.shields.io/badge/React-Frontend-61dafb)
![Database](https://img.shields.io/badge/Database-H2-blue)
![Status](https://img.shields.io/badge/Status-Active%20Development-brightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)

## Overview

RezeptManager is a full-stack web application for managing,
organizing and digitizing recipes.

The project combines a React frontend with a Spring Boot
REST API and a relational database. It explores practical
software development workflows, including structured data
processing, document handling, image storage and API integration.

This is an independently developed portfolio project focused
on practical full-stack development and continuous learning.

**Project status:** Active development.

## Features

The application includes functionality for:

- Creating, viewing, editing and deleting recipes (CRUD)
- Organizing recipes by category
- Managing recipe data through a REST API
- Uploading and storing recipe images
- Extracting text from scanned documents using OCR
- Processing and mapping extracted recipe data
- Exporting recipes as PDF documents
- Managing database schema changes with Flyway

Some features are still being refined and tested.

## Technology Stack

### Frontend

- React
- JavaScript
- REST API integration

### Backend

- Java 17
- Spring Boot
- Spring Data JPA
- Maven
- REST APIs

### Database

- H2 Database
- Flyway database migrations

### Document and Image Processing

- Tesseract OCR
- Apache PDFBox
- Local image storage

### Development Tools

- Git and GitHub
- Visual Studio Code
- IntelliJ IDEA
- Postman

## Architecture

The application follows a layered backend architecture
with a clear separation of responsibilities.

```text
React Frontend
      |
      | REST / JSON
      v
Spring Boot REST Controllers
      |
      v
Service Layer
      |
      v
Repository Layer (Spring Data JPA)
      |
      v
H2 Database

Additional Services:
- OCR and text extraction
- Recipe data processing
- PDF generation
- Image storage
```

### Architectural Concepts

- Separation of frontend and backend
- Layered backend structure
- DTO-based API communication
- Mapping between API and domain models
- Reusable frontend components and form logic
- Dedicated services for document processing
- Database versioning with Flyway
- Separation of the recipe scanning workflow

## Screenshots

### Recipe List

![Recipe List](docs/screenshots/list.png)

### Recipe Detail

![Recipe Detail](docs/screenshots/detail.png)

### Scan Preview

![Scan Preview](docs/screenshots/scan.png)

## Getting Started

### Prerequisites

- Java 17 or compatible version
- Maven
- Node.js and npm
- Tesseract OCR for text extraction functionality

### Clone the Repository

```bash
git clone https://github.com/RenoR-711/RezeptManager.git
cd RezeptManager
```

### Start the Backend

```bash
cd backend
mvn spring-boot:run
```

### Start the Frontend

Open a separate terminal in the project root:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed in the frontend terminal.

OCR functionality may require additional local
Tesseract configuration.

## Current Development Status

This project is under active development.

Current areas of development include:

- Refining recipe editing workflows
- Improving OCR-based recipe extraction
- Improving image upload and storage
- Integrating barcode-based product information
- Improving error handling and validation
- Refactoring and testing existing functionality

The repository represents an ongoing development process
rather than a finished production application.

## Learning Focus

- Full-stack application development
- REST API design and integration
- Relational database design
- Structured data processing
- File upload and document handling
- OCR integration
- PDF generation
- Error handling and debugging
- Reusable frontend components
- Maintainable software architecture

## Author

**Renumol Reinhardt**

Junior Full-Stack Developer

GitHub: https://github.com/RenoR-711

## License

This project is licensed under the MIT License.
