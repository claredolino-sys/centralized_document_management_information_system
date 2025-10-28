# CDMIS Login Page

## Overview
This is a comprehensive Centralized Document Management Information System (CDMIS) for Biliran Province State University (BIPSU). The system supports three user roles (Admin, Departmental Record Custodian, Staff) with role-based access control, document inventory management, automated disposal reminders, file uploads, activity logging, document request workflows with ID verification, and analytics reports with visual charts.

## Project Architecture
- **Frontend Framework**: React 18.3.1 with TypeScript
- **Build Tool**: Vite 6.3.5
- **Styling**: Tailwind CSS with shadcn/ui components
- **UI Components**: Radix UI primitives
- **Charts**: Recharts for analytics visualization
- **Backend**: Express.js with PostgreSQL
- **Database**: PostgreSQL (Replit managed)
- **Authentication**: JWT with bcrypt
- **Development Server**: Frontend on port 5000, Backend on port 3001

## Project Structure
```
CDMIS LOG IN PAGE/
├── src/
│   ├── components/
│   │   ├── ui/           # Reusable UI components (shadcn/ui)
│   │   ├── AdminLogin.tsx
│   │   ├── CustodianLogin.tsx
│   │   └── StaffLogin.tsx
│   ├── pages/
│   │   ├── Reports.tsx   # Analytics with pie charts and disposal reminders
│   │   ├── Inventory.tsx # Excel-style grid with inline editing
│   │   ├── SystemInventory.tsx # Admin system-wide inventory
│   │   ├── ActivityLog.tsx # Activity tracking
│   │   ├── DocumentList.tsx # Document browsing with request feature
│   │   └── RequestNotifications.tsx # Admin request management
│   ├── layouts/
│   │   └── DashboardLayout.tsx # Main dashboard layout with navigation
│   ├── contexts/
│   │   └── AuthContext.tsx # Authentication context
│   ├── services/
│   │   └── api.ts        # API service layer
│   ├── assets/           # Image assets
│   ├── App.tsx           # Main application component
│   └── main.tsx          # Entry point
├── server/
│   ├── config/
│   │   ├── database.js   # PostgreSQL configuration
│   │   └── init-database.js # Database initialization
│   ├── middleware/
│   │   └── auth.js       # Authentication middleware
│   ├── routes/
│   │   └── [API routes]  # All API endpoints
│   └── server.js         # Express server
├── index.html
├── package.json
├── vite.config.ts        # Vite configuration with proxy
├── tsconfig.json         # TypeScript configuration
└── tailwind.config.js    # Tailwind CSS configuration
```

## Setup Date
- October 20-22, 2025 - Full CDMIS implementation with PostgreSQL

## Key Features
### User Roles
1. **Administrator**
   - Full system access
   - System-wide inventory management
   - Request approval/rejection
   - Activity log monitoring
   - Disposal reminder tracking
   - Analytics for all departments

2. **Departmental Record Custodian**
   - Department-specific inventory management
   - Document upload capabilities
   - Activity log access
   - Department analytics
   - Document browsing

3. **Staff**
   - Document browsing
   - Document request submission
   - Limited access to publicly available documents

### Core Features
- **Authentication**: Secure login with JWT tokens and bcrypt password hashing
- **Document Inventory**: Excel-style grid with inline editing and file uploads
- **Analytics Dashboard**: Pie charts showing document distribution by office/department
- **Disposal Reminders**: Automated reminders for document disposal based on retention schedules
- **Request Workflow**: Document access requests with ID verification
- **Activity Logging**: Complete audit trail of all system actions
- **File Management**: Upload and download document attachments
- **Role-Based Access**: Different features and views based on user role

## Database
- **Type**: PostgreSQL (Replit managed)
- **Tables**: users, departments, records, files, requests, activity_logs
- **Sample Users**:
  - Admin: School ID `22-1-02242`, Password `0812`
  - Custodian: School ID `19-1-03343`, Password `2398`
  - Staff: School ID `15-1-783323`, Password `4537`

## Recent Changes
- **October 22, 2025**: Complete CDMIS features implementation
  - Enhanced Reports page with role-based filtering and disposal reminders
  - Updated Inventory with Excel-style grid format
  - Implemented System Inventory for Admin with statistics
  - Completed Request Notifications for approval workflow
  - Added Document List with request modal and ID upload
  - Full PostgreSQL integration with all features
  - Role-based navigation and access control
  - Activity logging for all actions
  - **Automated Disposal Filtration Engine**: Comprehensive disposal management system based on GENERAL RECORDS DISPOSITION SCHEDULE
  - **Enhanced Activity Logging**: Tracks all user actions with role-based filtering
  - **Collapsible Side Panel**: Improved navigation with hamburger menu toggle
  - **Security Fixes**: Proper CORS configuration and authenticated API calls

## Deployment
- **Platform**: Replit Reserved VM
- **Frontend**: Port 5000 (exposed to public)
- **Backend**: Port 3001 (internal)
- **Database**: PostgreSQL managed service
- **Proxy**: Vite proxy configuration for API calls

## Additional Files
- `cdmis_db.sql` - Original database schema
- `CDMIS Inventory Form.pdf` - Form documentation
- `GENERAL RECORDS DISPOSITION SCHEDULE.docx` - Records management documentation
- `POSTGRES_MIGRATION_COMPLETE.md` - Migration documentation

## Configuration
- **Vite Proxy**: Configured to route `/api` requests to backend port 3001
- **CORS**: Enabled for cloud deployment
- **Host**: 0.0.0.0 for Replit environment
- **Authentication**: JWT tokens stored in localStorage