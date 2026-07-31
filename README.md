<div align="center">

# Simple CRM

**An Angular 17 foundation for a lightweight customer relationship management application.**

![Angular](https://img.shields.io/badge/Angular-17-DD0031?style=flat&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.2-3178C6?style=flat&logo=typescript&logoColor=white)
![RxJS](https://img.shields.io/badge/RxJS-7.8-B7178C?style=flat&logo=reactivex&logoColor=white)
![SCSS](https://img.shields.io/badge/SCSS-C6538C?style=flat&logo=sass&logoColor=white)
![SSR](https://img.shields.io/badge/Rendering-Angular%20SSR-0F9D58?style=flat)
![Express](https://img.shields.io/badge/Express-4.18-000000?style=flat&logo=express&logoColor=white)

[📂 Repository](https://github.com/EbubekirElicora/simple-crm)

</div>

---

## Overview

Simple CRM is an Angular project intended as the technical foundation for a lightweight customer relationship management application.

The repository was created with **Angular CLI 17** and uses Angular's standalone-component architecture. It also includes the configuration required for **server-side rendering with Angular SSR and Express**.

The long-term purpose of the project is to provide a structured interface for managing customers, contact information, activities and related CRM data while practising modern Angular development patterns.

---

## Current Project Status

> **Development status: Initial Angular foundation**

The repository currently contains the generated Angular 17 application structure and development configuration. The root component still uses the default Angular starter template, and no application routes or CRM-specific features have been implemented yet.

The current version therefore represents the **starting point of the project**, not a completed CRM application.

This README documents both the existing technical foundation and the intended development roadmap without claiming functionality that is not yet present in the repository.

---

## Current Technical Foundation

The repository currently includes:

- Angular 17 application setup
- Standalone root component
- Angular Router configuration
- TypeScript 5.2
- RxJS 7.8
- SCSS support
- Angular animations
- Angular forms package
- Server-side rendering configuration
- Express-based Node server
- Karma and Jasmine test setup
- Development and production build configurations
- Angular CLI scripts for serving, building, watching and testing

---

## Tech Stack

### Frontend

- Angular 17
- TypeScript 5.2
- HTML5
- SCSS
- RxJS 7.8
- Angular Router
- Angular Forms
- Angular Animations

### Rendering and server

- Angular SSR
- Angular Platform Server
- Express 4.18
- Node.js

### Testing

- Jasmine
- Karma
- Karma Chrome Launcher
- Karma Coverage

### Development tools

- Angular CLI 17
- npm
- Git
- GitHub
- Visual Studio Code

---

## Architecture

The project uses Angular's standalone-component approach instead of a traditional root `NgModule`.

The root component is configured with:

```typescript
@Component({
  selector: 'app-root',
  standalone: true,
  imports: [CommonModule, RouterOutlet],
  templateUrl: './app.component.html',
  styleUrl: './app.component.scss'
})
export class AppComponent {
  title = 'simple-crm';
}
```

The current router configuration is prepared but does not yet contain application routes:

```typescript
import { Routes } from '@angular/router';

export const routes: Routes = [];
```

This structure provides a clean starting point for adding feature areas through standalone components and route-based navigation.

---

## Server-Side Rendering

The project includes Angular SSR support and an Express server.

After a production build, the server can:

- Serve generated browser assets
- Render Angular routes on the server
- Handle direct navigation to application pages
- Support improved initial rendering
- Provide a foundation for future server or API integration

The SSR server uses port `4000` by default unless another port is provided through the environment.

```bash
npm run build
npm run serve:ssr:simple-crm
```

---

## Project Structure

```text
simple-crm/
├── src/
│   ├── app/
│   │   ├── app.component.html       # Current Angular starter interface
│   │   ├── app.component.scss       # Root component styles
│   │   ├── app.component.spec.ts    # Root component tests
│   │   ├── app.component.ts         # Standalone root component
│   │   ├── app.config.ts            # Browser application configuration
│   │   ├── app.config.server.ts     # Server application configuration
│   │   └── app.routes.ts            # Route definitions
│   ├── assets/                       # Static application assets
│   ├── index.html                    # Main HTML document
│   ├── main.ts                       # Browser bootstrap entry point
│   ├── main.server.ts                # Server bootstrap entry point
│   └── styles.scss                   # Global application styles
├── angular.json                      # Angular workspace configuration
├── package.json                      # Scripts and dependencies
├── server.ts                         # Express SSR server
├── tsconfig.json                     # TypeScript configuration
├── tsconfig.app.json                 # Application TypeScript configuration
├── tsconfig.spec.json                # Test TypeScript configuration
└── README.md                         # Project documentation
```

---

## Available Scripts

### Start the development server

```bash
npm start
```

The application will be available at:

```text
http://localhost:4200/
```

Angular automatically rebuilds and reloads the application when source files change.

### Create a production build

```bash
npm run build
```

The generated files are written to:

```text
dist/simple-crm/
```

### Watch development changes

```bash
npm run watch
```

This creates development builds whenever project files change.

### Run unit tests

```bash
npm test
```

The test suite runs through Karma and Jasmine.

### Run the SSR build

```bash
npm run build
npm run serve:ssr:simple-crm
```

The Express server will normally be available at:

```text
http://localhost:4000/
```

---

## Getting Started

### Requirements

- Node.js
- npm
- Angular CLI 17 or a compatible version
- A modern web browser

### Clone the repository

```bash
git clone https://github.com/EbubekirElicora/simple-crm.git
cd simple-crm
```

### Install dependencies

```bash
npm install
```

### Start development

```bash
npm start
```

Open the application in the browser:

```text
http://localhost:4200/
```

---

## Planned CRM Features

The following sections describe a suitable roadmap for turning the current foundation into a complete CRM application.

### Dashboard

- Overview of customer statistics
- Recent activities
- Upcoming appointments
- Open follow-up tasks
- Sales or lead indicators

### Customer management

- Customer list
- Customer detail page
- Create, edit and delete customers
- Contact details
- Company information
- Customer status
- Search, filtering and sorting

### Contact and activity tracking

- Contact persons
- Phone and email history
- Notes
- Meetings
- Follow-up reminders
- Activity timeline

### Lead and opportunity management

- Lead status
- Sales stages
- Opportunity values
- Expected closing dates
- Responsible users

### Task management

- Customer-related tasks
- Due dates
- Priorities
- Completion status
- Assigned team members

### Authentication and authorization

- Secure login
- Protected routes
- User roles
- Permission-based actions
- Session management

---

## Suggested Angular Feature Structure

A future application structure could follow this layout:

```text
src/app/
├── core/
│   ├── guards/
│   ├── interceptors/
│   ├── models/
│   └── services/
├── shared/
│   ├── components/
│   ├── directives/
│   └── pipes/
├── features/
│   ├── dashboard/
│   ├── customers/
│   ├── contacts/
│   ├── activities/
│   ├── leads/
│   └── tasks/
├── layout/
│   ├── header/
│   ├── sidebar/
│   └── shell/
└── app.routes.ts
```

This would keep shared functionality separate from business features and allow the project to grow without placing all logic inside the root component.

---

## Suggested Customer Model

A future customer model could be structured as follows:

```typescript
export interface Customer {
  id: string;
  firstName: string;
  lastName: string;
  company?: string;
  email: string;
  phone?: string;
  status: 'lead' | 'active' | 'inactive';
  createdAt: Date;
  updatedAt: Date;
}
```

This is a proposed model for future implementation and is not yet part of the current repository.

---

## Development Goals

The project is suitable for practising and demonstrating:

- Angular standalone components
- TypeScript models and interfaces
- Angular routing
- Reactive forms and form validation
- Dependency injection
- Service-based data access
- RxJS observables
- Reusable components
- Route guards
- HTTP interceptors
- State management
- Responsive SCSS layouts
- Angular unit testing
- Server-side rendering
- Clean feature-based architecture

---

## Recommended Next Steps

1. Replace the default Angular starter template.
2. Create a reusable application layout with header and sidebar.
3. Add dashboard and customer routes.
4. Create a customer model and customer service.
5. Implement customer-list and customer-detail components.
6. Add reactive forms for customer creation and editing.
7. Connect the application to a backend or database.
8. Add loading, empty and error states.
9. Add authentication and route protection.
10. Add tests for services, components and forms.

---

## Possible Backend Options

The frontend could later be connected to one of the following solutions:

- Firebase and Firestore
- Django REST Framework
- Node.js and Express
- Supabase
- A custom REST API

No database or CRM backend is currently connected to this repository.

---

## Testing Strategy

The existing project includes Karma and Jasmine. Future tests could cover:

- Root component creation
- Route configuration
- Customer-service requests
- Form validation
- Customer-list rendering
- Loading and error states
- Authentication guards
- Reusable UI components

---

## Disclaimer

This repository is an educational and portfolio project. The current version is an early Angular foundation and should not be treated as a production-ready CRM system.

Do not use real customer data until authentication, authorization, secure backend storage and appropriate data-protection measures have been implemented.

---

## Author

**Ebubekir Elicora**

[GitHub](https://github.com/EbubekirElicora) · [Portfolio](https://ebubekir-elicora.de/) · [LinkedIn](https://www.linkedin.com/in/ebubekir-eli%C3%A7ora-a27b47392/)
