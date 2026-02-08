# user-management-spec
# User Interface Specification: User Management Screen

## 1. Overview
This document specifies the requirements, UI components, and behavior for the **User Management Screen**. This interface allows administrators to view, filter, add, and edit system users.

## 2. Layout Structure
The screen is divided into two main panels:
1.  **Left Panel (User List):** A grid displaying existing users.
2.  **Right Panel (User Editor):** A form for creating new users or editing selected ones.

## 3. Component Specifications

### 3.1. Header / Global Controls
* **"+ New User" Button:**
    * **Type:** Button (Primary Action).
    * **Action:** Clears the form in the Right Panel to allow entry of a new user.
    * **State:** Always enabled.
* **"Hide Disabled User" Checkbox:**
    * **Type:** Checkbox.
    * **Default State:** Unchecked.
    * **Action:** When checked, the User List filters out rows where the `Enabled` status is false.

### 3.2. Left Panel: User List Grid
A data table displaying user summaries.

* **Columns:**
    1.  **ID:** Unique identifier (integer).
    2.  **User Name:** System login name (string).
    3.  **Email:** User's email address (string).
    4.  **Enabled:** Account status (boolean).
* **Features:**
    * **Sorting:** Clicking column headers sorts the list ascending/descending.
    * **Filtering:** Each column header contains a filter icon for text-based filtering.
    * **Selection:** Clicking a row highlights it and populates the **Right Panel** with that user's data.

### 3.3. Right Panel: User Editor Form
This form handles data entry and editing.

* **Header:** Displays "New User" (creation mode) or "Edit User: [Name]" (edit mode).
* **Form Fields:**
    1.  **Username:** Text Input. Mandatory. Must be unique.
    2.  **Display Name:** Text Input.
    3.  **Phone:** Text Input. Numeric validation required.
    4.  **Email:** Text Input. Standard email format validation required.
    5.  **User Roles:** Multi-select Dropdown. Options: *Guest, Admin, SuperAdmin*.
    6.  **Enabled:** Checkbox. Toggles account active status.
* **Footer Actions:**
    * **"Save User" Button:** Validates inputs and commits data to the backend. On success, refreshes the list and clears the form.

## 4. Page Behavior & States

### 4.1. Initial State (Page Load)
* The **User List** loads the first page of users.
* The **Right Panel** is in "New User" mode (all fields empty).
* The **"Hide Disabled User"** checkbox is unchecked.

### 4.2. Form Validation
Before saving:
* **Required Fields:** Username, Email, and at least one Role.
* **Format:** Email must be valid; Phone must be numeric.
* **Error Handling:** Invalid fields show inline error messages.
