# Deploy and Run Vision CRM

## Introduction

Validate and import the APEXlang source you generated in **Lab 3**. Assign application roles, then run Vision CRM to verify that you can open its pages and view the sample data.

Estimated Time: 20 minutes

### Objectives

- Prepare the APEX workspace for deployment.
- Validate and import the Vision CRM APEXlang source.
- Assign application roles and run Vision CRM.

## Task 1: Prepare the APEX Workspace

1. Sign in to your APEX workspace. Select **SQL Workshop** > **RESTful Services**.

    > If your schema is already registered, continue to step 4.

2. Select **Register Schema with ORDS**.

    ![Register the CRM schema with ORDS](images/task-01-step-02-register-schema.png)

3. Select **Save Schema Attributes**. Verify that the schema is registered.

    ![Save the schema attributes](images/task-01-step-03-save-schema.png)

    ![Registered schema in RESTful Services](images/task-01-step-04-saved-schema.png)

4. Open SQLcl with your CRM schema connection. Set the working directory to `CRM_APP` for the commands in **Task 2**.

## Task 2: Validate and Import the APEXlang Application

1. Open `applications/vision-crm/deployments/default.json`. Verify the workspace and parsing schema, then confirm that the first import targets a new application.

2. If Codex listed additional setup scripts in **Lab 3, Task 4**, review them and run the required scripts in the CRM schema. Follow the order Codex reported.

3. Replace `YOUR_WORKSPACE` with the name of your APEX workspace. In SQLcl, run the following command.

    ```
    <copy>
    apex validate -input applications/vision-crm -workspace YOUR_WORKSPACE
    </copy>
    ```

4. Verify that SQLcl reports **Validation successful**. If it reports errors, ask Codex to correct the affected APEXlang files. Review the changes and run the validation command again.

5. Replace `YOUR_WORKSPACE` and `YOUR_SCHEMA` with your APEX workspace and parsing schema. In SQLcl, run the following command to import Vision CRM.

    ```
    <copy>
    apex import -input applications/vision-crm -workspace YOUR_WORKSPACE -schema YOUR_SCHEMA
    </copy>
    ```

6. Record the application ID from the import result. Use this ID in `deployments/default.json` for subsequent imports of Vision CRM.

## Task 3: Assign Application Roles and Run Vision CRM

1. In **App Builder**, open **Vision CRM** and select **Shared Components**.

    ![Shared Components in the Vision CRM application](images/task-03-step-01-shared-components.png)

2. Select **Application Access Control**.

    ![Application Access Control in Shared Components](images/task-03-step-02-app-access.png)

3. Select **Add User Role Assignment**.

    ![Add a user role assignment in Application Access Control](images/task-03-step-03-add-access.png)

4. Enter the APEX username you will use for the workshop. Choose the application roles and select **Create Assignment**.

    ![Assign application roles to the workshop user](images/task-03-step-04-add-roles.png)

    > If the application maps APEX accounts to `CRM_USERS`, use an account with the CRM user mapping identified in **Lab 3, Task 4**.

5. Select **Run Application**. Sign in with the user you configured.

    ![Run Vision CRM from App Builder](images/task-03-step-05-run-app.png)

6. Open the CRM dashboard, **Leads**, and **Opportunities**. Verify that they show the sample data from **Lab 2**.

    ![CRM Home Dashboard showing sample sales data](images/task-03-step-06-crm-home-dashboard.png)

    ![Leads page showing sample leads](images/task-03-step-07-leads-page.png)

    ![Opportunities page showing sample opportunities](images/task-03-step-08-opportunities-page.png)

## Acknowledgements

- **Author(s)** - Shailu Srivastava, Product Manager
- **Last Updated By/Date** - Shailu Srivastava, Product Manager, April 2026
