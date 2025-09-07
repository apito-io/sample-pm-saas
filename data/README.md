# Project Management SaaS Sample Data

This folder contains realistic multi-tenant sample data for the Project Management SaaS template:

## Workspace-Based Multi-Tenancy Structure

```
data/
├── workspace/          # 3 tenant workspaces
│   ├── [uuid].json     # Individual workspace files
│   └── relation.json   # Workspace relationships
├── project/            # 15 projects across workspaces
│   ├── [uuid].json     # Individual project files
│   └── relation.json   # Project relationships
├── task/              # 60 tasks with assignments
│   ├── [uuid].json     # Individual task files
│   └── relation.json   # Task relationships
└── team_member/       # 15 team members
    ├── [uuid].json     # Individual member files
    └── relation.json   # Member relationships
```

## SaaS Multi-Tenancy Features

### Workspace-Based Isolation
- **3 Workspaces**: Different team environments and use cases
- **Tenant Filtering**: All data properly isolated by workspace_id
- **Cross-Workspace Security**: Complete data separation

### Sample Workspaces
1. **Tech Startup Workspace** - Agile software development team
2. **Marketing Agency Workspace** - Campaign and creative project management
3. **Consulting Firm Workspace** - Client project tracking and delivery

## Sample Data Features

### Workspaces (3 records - Tenant Model)
- Complete workspace profiles with settings
- Team-specific configurations
- Status and creation tracking
- Tenant isolation boundaries

### Projects (15 records)
- Project management within workspaces
- Start/end dates and priority levels
- Status tracking and progress monitoring
- Proper workspace_id tenant isolation

### Tasks (60 records)
- Individual work items and activities
- Priority levels and due date management
- Assignment tracking to team members
- Estimated hours and completion status
- Workspace-based data isolation

### Team Members (15 records)
- User profiles within workspaces
- Role-based access and permissions
- Join dates and status tracking
- Workspace membership isolation

## Relationship Format

### Workspace Relations (Tenant)
```json
{
  "workspace-uuid": {
    "project": {
      "relation_type": "has_many",
      "ids": ["project-uuid-1", "project-uuid-2"]
    },
    "team_member": {
      "relation_type": "has_many", 
      "ids": ["member-uuid-1", "member-uuid-2"]
    }
  }
}
```

### Project Relations
```json
{
  "project-uuid": {
    "workspace": {
      "relation_type": "has_one",
      "id": "workspace-uuid"      // Tenant isolation
    },
    "task": {
      "relation_type": "has_many",
      "ids": ["task-uuid-1", "task-uuid-2"]
    }
  }
}
```

### Task Relations
```json
{
  "task-uuid": {
    "project": {
      "relation_type": "has_one",
      "id": "project-uuid"
    },
    "team_member": {
      "relation_type": "has_one",
      "id": "member-uuid"        // Task assignment
    },
    "workspace": {
      "relation_type": "has_one",
      "id": "workspace-uuid"     // Tenant isolation
    }
  }
}
```

## Multi-Tenant Data Patterns

### Tenant Isolation
- All models reference workspace_id for data separation
- Cross-workspace queries automatically filtered
- Secure tenant boundaries maintained

### Project Workflows
- Agile project management patterns
- Task assignment and tracking
- Team collaboration features
- Progress monitoring and reporting

### Team Management
- Role-based access within workspaces
- Member onboarding and status tracking
- Workspace-specific permissions
- Collaborative work assignments

## Data Generation

This SaaS data was generated using the Apito Data Generator with multi-tenant support:

```bash
# Regenerate multi-tenant data
./apito-gen

# Verify tenant isolation
grep -r "workspace_id" *.json
```

## Statistics

- **Total Files**: 97
- **Workspaces**: 3 tenant entities (isolation boundaries)
- **Projects**: 15 project portfolios across tenants
- **Tasks**: 60 work items with proper assignments
- **Team Members**: 15 user profiles with workspace isolation
- **Relationships**: 100% tenant isolation maintained
- **UUID Format**: All files use UUID v4 naming
- **SaaS Architecture**: Proper multi-tenant data separation

## Import Instructions

### Via Apito Dashboard
1. Create new SaaS project with workspace tenant model
2. Import schema.json with multi-tenant configuration
3. Upload data folder maintaining workspace isolation
4. Verify tenant filtering in queries

### Via Apito CLI
```bash
apito import schema.json --saas --tenant-model=workspace
apito import data/ --preserve-tenant-structure
```

## Use Cases Demonstrated

- **Agile Project Management**: Sprint-based development workflows
- **Team Collaboration**: Task assignment and progress tracking  
- **Multi-tenant SaaS**: Workspace-based data isolation
- **Project Portfolio**: Multiple projects per workspace
- **Resource Management**: Team member allocation and workload

---

**Note**: This demonstrates proper SaaS multi-tenant architecture with workspace-based data isolation for project management and team collaboration scenarios. All relationships maintain tenant boundaries for secure multi-tenancy.
