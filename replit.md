# Pola Wall - Photo-Based Event Web App

## Overview

Pola Wall is a full-stack photo-based event web application that enables event organizers to create photo-sharing sessions with Polaroid-style frames. The app provides three main user experiences: admin panel for event management, host galleries for viewing session photos, and guest camera interfaces for photo capture. The application transforms captured photos into vintage Polaroid-style frames with customizable captions, fonts, and watermarks.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Changes (August 2025)

✓ Firebase Authentication fully configured and tested
✓ Admin login working with hellopollwall@gmail.com credentials
✓ Real QR code generation implemented using qrcode library
✓ Enhanced Polaroid frame processing with custom logo watermarks
✓ 25+ font options added for caption customization
✓ Logo updated with white background as requested
✓ Application successfully tested and ready for deployment

## System Architecture

### Frontend Architecture
The client-side application is built with React and TypeScript, utilizing a component-based architecture with modern React patterns. The frontend uses Vite as the build tool and development server, configured with hot module replacement and runtime error handling. The application implements client-side routing with Wouter for navigation between different user interfaces (admin, host, guest). State management is handled through React Query for server state and local React state for UI interactions.

### UI Framework and Styling
The application leverages shadcn/ui components built on top of Radix UI primitives for accessible, customizable interface components. Styling is implemented using Tailwind CSS with a custom design system featuring CSS variables for theming. The design system includes custom Pola Wall brand colors and maintains consistency across different user interfaces.

### Authentication and Authorization
Firebase Authentication is integrated for secure admin and host login functionality. The authentication flow supports email/password authentication with predefined admin credentials for testing. Guest users access the camera interface without authentication through QR code links, providing frictionless photo capture experience.

### Data Storage and Management
The application uses Firebase Firestore as the primary database for storing event sessions, photos, and guest information. The data structure includes collections for sessions and photos with real-time synchronization capabilities. Firebase Storage handles image uploads and serves processed Polaroid-style photos. The schema defines TypeScript interfaces for EventSession, Photo, and GuestSession entities.

### Camera and Image Processing
The camera functionality is implemented using the browser's MediaDevices API for accessing device cameras. The system supports both front and rear camera switching on mobile devices. Captured photos are processed client-side using HTML5 Canvas API to create Polaroid-style frames with customizable captions, fonts, colors, and watermarks. The image processing includes proper sizing, padding, and text rendering to achieve the authentic Polaroid aesthetic.

### Real-time Features
The application implements real-time data synchronization using Firebase Firestore listeners. This enables live updates in the host gallery when guests capture new photos and real-time statistics in the admin dashboard. The system uses Firestore's onSnapshot listeners to maintain current data across all connected clients.

### QR Code Generation and Guest Access
QR code generation is handled client-side for creating shareable links to guest camera interfaces. Each event session has a unique URL that allows guests to access the camera interface directly without authentication. The QR codes are displayed in the admin interface for easy distribution at events.

## External Dependencies

### Firebase Services
- **Firebase Authentication**: Handles secure admin and host login with email/password authentication
- **Firebase Firestore**: NoSQL database for storing event sessions, photos metadata, and guest session information
- **Firebase Storage**: Cloud storage for uploaded images and processed Polaroid photos

### UI and Component Libraries
- **Radix UI**: Provides accessible primitive components for building the user interface
- **shadcn/ui**: Pre-built component library based on Radix UI with consistent design patterns
- **Tailwind CSS**: Utility-first CSS framework for responsive design and styling
- **Lucide React**: Icon library providing consistent iconography throughout the application

### Development and Build Tools
- **Vite**: Modern build tool and development server with hot module replacement
- **TypeScript**: Type-safe JavaScript development with compile-time error checking
- **React Query**: Server state management and caching library for efficient data fetching

### Media and Image Processing
- **HTML5 Canvas API**: Client-side image processing for creating Polaroid frames
- **MediaDevices API**: Browser API for accessing device cameras and media capture

### Routing and Navigation
- **Wouter**: Lightweight React router for client-side navigation between different interfaces

The application is designed to work seamlessly across desktop and mobile devices, with responsive design patterns and touch-optimized interfaces for mobile camera usage.