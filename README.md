
# ASSIGMENT A1
Contract Monthly Claim System
A comprehensive ASP.NET Core MVC application for managing monthly contract claims within an educational institution. Streamlines the entire workflow from claim submission to payment processing.

 Table of Contents
Overview

Features

User Roles

Workflow

Technology Stack

Installation

Default Credentials

Project Structure

Screenshots

Contributing

License

Overview
The Contract Monthly Claim System is a web-based application designed to automate and streamline the process of managing monthly contract claims for lecturers and staff. It provides a secure, role-based workflow that ensures claims are properly submitted, reviewed, approved, and processed for payment.

Key Benefits
✅ Automated Workflow - Reduces manual paperwork and processing time

✅ Real-time Tracking - Users can track claim status at any stage

✅ Role-based Access - Secure access control for different user types

✅ Audit Trail - Complete history of all actions and decisions

✅ Financial Reporting - Comprehensive reports for HR and management

✨ Features
For Lecturers
📤 Submit monthly claims with hours worked and hourly rate

📁 Upload supporting documents (PDF, Word, Images)

📊 Track claim status in real-time

📜 View complete claim history

💰 Automatic amount calculation

For Programme Coordinators
⏳ Review pending claims from department lecturers

✅ Approve or reject claims with comments

📊 Monitor claim progress and history

🏢 Department-specific claim management

For Academic Managers
🔍 Final approval of coordinator-approved claims

📋 Comprehensive view of all department claims

🎯 Quality control and compliance checking

📈 Department-wide analytics

For HR
💳 Process payments for approved claims

📊 Generate financial reports and analytics

📋 View payment history

💰 Track total amounts paid

👥 User Roles
Role	Responsibilities
Lecturer	Submit claims, upload documents, track status
Programme Coordinator	Review and approve/reject department claims
Academic Manager	Final approval of claims
HR	Process payments and generate reports
🔄 Workflow
text
┌─────────────────────────────────────────────────────────────┐
│                     CLAIM WORKFLOW                          │
└─────────────────────────────────────────────────────────────┘

     ┌──────────┐
     │ LECTURER │
     │ Submits  │
     │  Claim   │
     └────┬─────┘
          │
          ▼
┌─────────────────┐
│  PROGRAMME      │
│  COORDINATOR    │
│  Reviews &      │
│  Approves       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  ACADEMIC       │
│  MANAGER        │
│  Final          │
│  Approval       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  HR             │
│  Processes      │
│  Payment        │
└─────────────────┘
💻 Technology Stack
Backend
ASP.NET Core MVC (.NET 8)

C# - Programming Language

Cookie Authentication - Security

Frontend
Razor Pages - View Engine

Bootstrap 5 - UI Framework

CSS3 - Custom Styling

JavaScript - Client-side interactivity

Data Storage
In-Memory Store - Development data persistence

Dependencies
Microsoft.AspNetCore.Authentication.Cookies

Microsoft.EntityFrameworkCore.InMemory (optional)

🚀 Installation
Prerequisites
Visual Studio 2022 or later

.NET 8 SDK

Git

Step-by-Step Setup
Clone the Repository

bash
git clone https://github.com/yourusername/contract-monthly-claim-system.git
cd contract-monthly-claim-system
Open in Visual Studio

bash
# Double-click the .sln file or open via Visual Studio
Restore NuGet Packages

bash
# Visual Studio will auto-restore, or run:
dotnet restore
Build the Solution

bash
# Build via Visual Studio (Ctrl+Shift+B) or:
dotnet build
Run the Application

bash
# In Visual Studio, press F5 or:
dotnet run
Access the Application

text
https://localhost:5001
http://localhost:5000
🔑 Default Credentials
Use these credentials to test the system:

Username	Password	Role
admin	admin123	Academic Manager
lecturer1	lecturer123	Lecturer
coordinator	coord123	Programme Coordinator
manager	manager123	Academic Manager
hr	hr123	HR
Note: You can also register new users through the registration form.

📁 Project Structure
text
ClaimsSystemApp/
├── Controllers/
│   ├── AccountController.cs      # Authentication & Registration
│   ├── ClaimsController.cs       # Claim submissions & tracking
│   ├── ApprovalsController.cs    # Coordinator approvals
│   ├── ManagerController.cs      # Manager approvals
│   ├── HrController.cs           # HR payment processing
│   └── HomeController.cs         # Home page & error handling
│
├── Models/
│   ├── User.cs                   # User model & roles
│   ├── Claim.cs                  # Claim model
│   ├── SupportingDocument.cs     # Document model
│   ├── ClaimApproval.cs          # Approval tracking
│   ├── LoginRequest.cs           # Login view model
│   ├── RegisterRequest.cs        # Registration view model
│   └── ErrorViewModel.cs         # Error view model
│
├── Data/
│   └── InMemoryStore.cs          # In-memory data persistence
│
├── Views/
│   ├── Account/
│   │   └── Login.cshtml          # Login/Register page
│   ├── Claims/
│   │   ├── Dashboard.cshtml      # Lecturer dashboard
│   │   ├── Create.cshtml         # Submit claim form
│   │   ├── TrackStatus.cshtml    # Claim tracking
│   │   └── SupportDocuments.cshtml
│   ├── Approvals/
│   │   ├── Dashboard.cshtml      # Coordinator dashboard
│   │   ├── Pending.cshtml        # Pending claims
│   │   └── Review.cshtml         # Review history
│   ├── Manager/
│   │   ├── Dashboard.cshtml      # Manager dashboard
│   │   └── Pending.cshtml        # Manager approvals
│   ├── Hr/
│   │   ├── Dashboard.cshtml      # HR dashboard
│   │   ├── Approved.cshtml       # Process payments
│   │   └── Reports.cshtml        # Financial reports
│   └── Shared/
│       ├── _Layout.cshtml        # Main layout
│       └── Error.cshtml          # Error page
│
├── wwwroot/
│   ├── css/
│   ├── js/
│   └── uploads/                  # Uploaded documents
│
├── Program.cs                    # Application entry point
├── appsettings.json              # Configuration
└── GlobalUsings.cs               # Global using directives
