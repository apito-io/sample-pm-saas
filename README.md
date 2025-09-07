# Project Management SaaS - Apito Engine Template

🚀 **A complete project management SaaS platform with workspace-based multi-tenancy and team collaboration**

[![Apito Engine](https://img.shields.io/badge/Apito-Engine-blue?style=flat&logo=graphql)](https://apito.io)
[![Project Type](https://img.shields.io/badge/Project%20Type-SaaS-red?style=flat)](#project-type)
[![Tenant Model](https://img.shields.io/badge/Tenant%20Model-Workspace-purple?style=flat)](#multi-tenancy)
[![Models](https://img.shields.io/badge/Models-4-orange?style=flat)](#data-models)
[![Sample Data](https://img.shields.io/badge/Sample%20Data-97%20Files-purple?style=flat)](#sample-data)

## 🚀 Quick Start

1. **Import Schema**: Use `schema.json` to set up your Apito Engine project
2. **Configure Multi-tenancy**: Reference `config.yml` for SaaS setup
3. **Load Sample Data**: Import the `data/` folder for realistic examples
4. **Set Up Workspaces**: Configure tenant isolation
5. **Customize**: Add additional project management features

## 📋 Project Overview

- **Project Type**: SaaS (Multi-tenant)
- **Tenant Model**: Workspace
- **Difficulty Level**: Intermediate
- **Category**: Project Management & Collaboration

### **Key Features**

- ✅ Multi-tenant workspace support
- ✅ Project and task management
- ✅ Team member collaboration
- ✅ Workspace-based data isolation
- ✅ Complete SaaS infrastructure
- ✅ Task assignment and tracking
- ✅ Complete sample data with relationships

## 🏗️ Data Models

### **🏢 Workspace Model** (3 records) - Tenant

Multi-tenant workspace entity that isolates all project data.

**Key Fields:**

- `name`, `slug`, `description`
- `created_at`, `status`
- Tenant isolation for all related data

### **📁 Project Model** (15 records)

Project management within workspaces.

**Key Fields:**

- `name`, `description`, `status`
- `start_date`, `end_date`, `priority`
- `workspace_id` (tenant relationship)

### **✅ Task Model** (60 records)

Individual task and activity management.

**Key Fields:**

- `title`, `description`, `status`
- `priority`, `due_date`, `estimated_hours`
- `project_id`, `assigned_to` (relations)
- `workspace_id` (tenant isolation)

### **👥 Team Member Model** (15 records)

Team member and user management within workspaces.

**Key Fields:**

- `name`, `email`, `role`
- `join_date`, `status`
- `workspace_id` (tenant relationship)

## 🔒 Multi-Tenancy

Implements **workspace-based multi-tenancy**:

### **Tenant Isolation**

- Each workspace sees only their own projects and tasks
- Automatic tenant-based filtering on all queries
- Secure data separation at the database level

### **Workspace Structure**

```
Workspace (Tenant)
├── Projects (Project portfolio)
├── Tasks (Work items)
└── Team Members (Workspace users)
```

## 📊 Sample Data

**97 total files** with realistic project management content:

- **3 Workspaces** - Different team environments
- **15 Projects** - Various project types and statuses
- **60 Tasks** - Complete task breakdown with assignments
- **15 Team Members** - User profiles with roles

## 🎯 Use Cases

Perfect for building:

- **SaaS Project Management** - Multi-tenant project tools
- **Team Collaboration** - Workspace-based teamwork
- **Task Management** - Individual and team task tracking
- **Agile Project Management** - Sprint and story management
- **B2B SaaS Products** - Workspace-based applications

## 🔧 Technical Highlights

- **Multi-tenant Architecture**: Workspace-based isolation
- **Complex Relationships**: Cross-model connections within tenants
- **Status Workflows**: Project and task progression
- **Team Management**: User roles and permissions
- **Date Tracking**: Project timelines and task due dates

## 📦 Installation

```bash
# Clone repository
git clone https://github.com/apito-io/sample-pm-saas

# Import to Apito Engine (SaaS mode)
apito import schema.json --saas --tenant-model=workspace
apito import data/
```

## 🏢 SaaS Configuration

```yaml
project_type: "saas"
tenant_model: "workspace"
```

## 🙋‍♂️ Support

- **Documentation**: [Apito Engine Docs](https://docs.apito.io)
- **SaaS Guide**: [Multi-tenant Setup](https://docs.apito.io/saas)
- **Issues**: [GitHub Issues](https://github.com/apito-io/sample-pm-saas/issues)
- **Email**: support@apito.io

---

**Built with ❤️ using [Apito Engine](https://apito.io)**
