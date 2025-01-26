# Current Naming Conventions

To keep clarity and consistency across our project, we followed  a pattern we have collectively agreed upon for our overall code base . Below are the guidelines we use, along with examples to illustrate proper usage.

### Naming Conventions

- **PascalCase**: For component and class names.  
- **camelCase**: For state variables, functions, props, and event handlers.  
- **kebab-case**: For CSS classes.  
- **snake_case**: For database attributes, method names, and field names.  
- **UPPERCASE**: For constants.  

### Examples 

| Naming Convention | Usage                                   |
|--------------------|-----------------------------------------|
| **Component and class names**     | [Component and class names ](https://github.com/Irisvella/InventoryPilot/blob/main/WarehousePilot_app/backend/auth_app/views.py)            |
| **camelCase**      | [State variables, functions, props, and event handlers](https://github.com/Irisvella/InventoryPilot/blob/main/WarehousePilot_app/frontend/src/components/authentication/Login.jsx) |
| **snake_case**     | [For database attributes, method names, and field names](https://github.com/Irisvella/InventoryPilot/blob/main/WarehousePilot_app/backend/inventory/models.py).|
| **kebab-case**     | [CSS classes    ](https://github.com/Irisvella/InventoryPilot/blob/main/WarehousePilot_app/frontend/src/components/authentication/Login.jsx)


### Commit Message Convention
Our commit message structure is as follows:

- `purpose `: The title of the commit contains the issue we are worked on
- `# `: To make the commit refer to the the associated issue number worked on.  

# For the future iteration to come 
### Branch Naming Convention (Planned)

To keep our Git workflow organized and intuitive, we plan to adopt a structured branch naming convention. This will help team members quickly identify the purpose of each branch.

#### Components:
1. **Category**: Type of work being done. Categories include:  
   - `feature`: For adding, refactoring, or removing a feature including test for a specific feature  
   - `bugs`: For resolving bugs.    
   - `task`: For experimental and small fixes .

2. **issue Reference**: Include the issue or ticket number after the category (e.g., `issue-42`). If no reference exists, use `no-ref`.

3. **Title**: The title of the issue 
---

 Example Branch Name:
- **Feature:** `feature/issue-#150/Manufacturing-List-Staff-View `  
