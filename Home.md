# Jira Cloud Plugin: Manage Version Permission

## Overview
This Jira Cloud plugin introduces a new project-level permission called "Manage Version". Users with this permission can create and edit Jira versions without requiring full Jira Project Administrator rights. This allows for more flexible version management by project contributors, while maintaining overall project security and control.

## Features
### 1. New Project Permission: "Manage Version"
The plugin adds a dedicated permission to the project's permission scheme, called "Manage Version". Users assigned this permission can manage project versions, including creating and editing versions, without needing to be a Project Administrator.
<img width="1097" alt="Screenshot 2024-09-03 at 9 29 36 AM" src="https://github.com/user-attachments/assets/615e1bc5-3c30-4389-83ce-644a08ae67df">

### 2. View Project Versions
Users can view a list of all project-specific versions in the project’s version management section. Each version is displayed along with key details such as the name, start date, release date, and status.
**Version Details:** Clicking on a version’s name opens a detailed page, where users can view more details about the version's properties.
<img width="1399" alt="Screenshot 2024-09-04 at 6 24 06 PM" src="https://github.com/user-attachments/assets/6fc1291b-376d-4ad6-925b-8641e6275706">

### 3. Filter Versions
A search and filter functionality is provided to help users quickly find specific versions. Versions can be filtered based on name, and status to make it easier to manage large lists of versions. The plugin also supports sorting on table columns in the version list view. Users can sort by any of the available columns such as version name, start date, or release date. Sorting can be done in ascending or descending order by clicking the column headers.
<img width="589" alt="Screenshot 2024-09-03 at 9 21 20 AM" src="https://github.com/user-attachments/assets/bcbf4279-4dd7-43fc-91aa-28229036e89c">

### 4. Create or Edit Versions
Users with the "Manage Version" permission can:
**Create New Versions:** Define new versions by specifying the version name, start date, release date, and optional description.
**Edit Existing Versions:** Modify details of an existing version, such as changing the name, updating dates, or changing the status.
<img width="559" alt="Screenshot 2024-09-03 at 9 22 32 AM" src="https://github.com/user-attachments/assets/27c6a951-a8aa-4634-bfc6-9fd34a3fe729">

<img width="601" alt="Screenshot 2024-09-03 at 9 22 58 AM 2" src="https://github.com/user-attachments/assets/01d06733-e561-40c9-923a-44ca0cf3b31a">

### 5. Validation for Key Fields
To ensure data accuracy and consistency, the following validations are enforced:
**Name:** A unique name is required for each version.
**Start Date:** Cannot be later than the release date.
**Release Date:** Must be a valid date, and if specified, cannot precede the start date.
<img width="420" alt="Screenshot 2024-09-03 at 9 24 24 AM" src="https://github.com/user-attachments/assets/0996dcca-83bd-4d4b-ac0e-818d82ba825c">

<img width="393" alt="Screenshot 2024-09-03 at 9 25 05 AM" src="https://github.com/user-attachments/assets/ae071c70-3b34-47e7-9ba8-eccdc4fc1d69">

<img width="383" alt="Screenshot 2024-09-03 at 9 26 04 AM" src="https://github.com/user-attachments/assets/33d1746c-891c-404e-b6cd-298463ddafa7">

## Limitation
### Delete Version: Users with the "Manage Version" permission cannot delete versions. Only users with full Project Administrator rights are allowed to delete versions. This ensures that version deletions, which are often more critical and irreversible, remain in the hands of trusted administrators.

### Use Case
In scenarios where multiple teams are working on the same project, such as with Jira Align programs mapped to a single project, there are often multiple Scrum Masters or Product Owners who need to manage versions. Instead of granting Project Administrator rights to all these users, you can assign them the "Manage Version" permission. This approach allows them to create and edit versions as needed without giving them full control over project settings. This helps maintain security while enabling collaborative version management across teams.

## Usage
Assigning the Permission: Administrators can assign the "Manage Version" permission to specific users or groups through the project’s permission scheme.
Managing Versions: Users with the "Manage Version" permission can navigate to the version management section of a Jira project and perform version-related actions, including filtering, creating, and editing versions.

## Conclusion
This plugin enables more efficient and flexible version management in Jira projects by delegating version control responsibilities to non-administrators. The "Manage Version" permission allows teams to better control and update project versions without needing full project administrative rights, while ensuring that only project administrators can perform sensitive actions like deleting versions.

