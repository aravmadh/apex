# Generate Vision CRM with APEXlang Skills

## Introduction

Prepare the CRM requirements and schema metadata, then use Codex with the Oracle APEX and Oracle Database skills to generate Vision CRM. Review the APEXlang source before deploying it in **Lab 4**.

Estimated Time: 25 minutes

### Objectives

- Set up the project folder and prepare the CRM inputs.
- Install the Oracle APEX and Oracle Database skills.
- Generate and validate the Vision CRM APEXlang source.

## Task 1: Prepare the CRM_APP Project Folder

1. Create a local folder named `CRM_APP`.

2. Open `CRM_APP` in Visual Studio Code.

3. Create an empty `applications/` folder in `CRM_APP` for the generated APEXlang source.

4. Create an empty `patterns/` folder in `CRM_APP`.

    > You will use this folder in **Lab 6, Task 2** to store APEXlang design examples.

5. Open the [Vision CRM functional requirements](files/crm-functional-requirements.md). Save the file as `crm-functional-requirements.md` in `CRM_APP`.

## Task 2: Export CRM Schema Metadata

1. Sign in to your APEX workspace. Select **SQL Workshop** > **Utilities** > **Describe Tables**.

    ![Describe Tables in SQL Workshop](images/task-02-step-01-describe-table.png)

2. Enter `CRM_` in **Filter by name**. Move the CRM tables and views to the right pane.

    ![Filter for CRM tables and views](images/task-02-step-02-filter-crm.png)

3. Select **Markdown**. Turn on **Include Constraints** and **Include Comments**, then select **Describe**.

    ![Generate Markdown descriptions for the selected CRM objects](images/task-02-step-03-click-describe.png)

4. Select **Download**. Save the file as `crm_schema_metadata.md` in `CRM_APP`.

    ![Download the CRM schema metadata](images/task-02-step-04-click-download.png)

## Task 3: Install the Oracle APEX and Oracle Database Skills

1. In Visual Studio Code, open the **SQL Developer** extension. Right-click the connection for the CRM schema and select **Open SQLcl**.

    ![Open SQLcl from the saved database connection](images/task-03-step-01-open-sqlcl.png)

2. Verify that SQLcl connects to the schema where you loaded the sample data in **Lab 2**.

    ![SQLcl terminal connected to the CRM schema](images/task-03-step-02-sqlcl-started.png)

3. In SQLcl, run the following command to install or update the [Oracle APEX and Oracle Database skills](https://github.com/oracle/skills).

    ```
    <copy>
    skills sync -skill-name apex,db
    </copy>
    ```

    ![Install the Oracle APEX and Oracle Database skills in SQLcl](images/task-03-step-03-skill-sync.png)

4. Record the saved SQLcl connection name, the APEX workspace name, and the parsing schema for **Task 4**.

    > Use the APEXlang skills for the Oracle APEX release shown in your workspace.

## Task 4: Generate Vision CRM with Codex

1. Open **Codex** in the `CRM_APP` project. Verify that `crm-functional-requirements.md` and `crm_schema_metadata.md` are in the project folder.

2. Replace `YOUR_CONNECTION_NAME`, `YOUR_WORKSPACE`, and `YOUR_SCHEMA` with the values from **Task 3**. In Codex, submit the following prompt.

    ```
    <copy>
    
    Create the Vision CRM Oracle APEX application from crm-functional-requirements.md and crm_schema_metadata.md. Use the saved SQLcl connection <YOUR_CONNECTION_NAME> to verify tables, columns, constraints, status values, and any SQL-PL/SQL blocks. Write the source to applications/vision-crm/.

    </copy>
    ```

3. In `applications/vision-crm/`, review `application.apx`, `pages/`, and `shared-components/`. Open `deployments/default.json` and verify the workspace and parsing schema.

4. Check the validation result. If the compiler reports errors, share them with Codex. Review the corrections and validate the source again.

5. Keep the `CRM_APP` project open for **Lab 4**.

## Acknowledgements

- **Author(s)** - Shailu Srivastava, Product Manager
- **Last Updated By/Date** - Shailu Srivastava, Product Manager, April 2026
