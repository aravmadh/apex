# Enhance Vision CRM with APEXlang Skills

## Introduction

Open the APEXlang source you generated in **Lab 3** and imported in **Lab 4**. Use Oracle APEX design examples to refine the Leads page, then use Codex to add features to Vision CRM.

Estimated Time: 15 minutes

### Objectives

- Use APEXlang design examples to update the Leads report.
- Move create buttons and add validations to the lead form.
- Add a lead map and a CRM chat assistant.

### Downloads

If you need a starting application, download the [Vision CRM SQL export](https://c4u02.objectstorage.us-ashburn-1.oci.customer-oci.com/p/9DEArLjsgbKXuJgQtSG95E8hMXRFtxgHR8jiHbqz4HgyVYXVnSo0SC_s-zq5CJA3/n/c4u02/b/hosted-files/o/crm_phase1.sql). Import `crm_phase1.sql` into your workspace using **App Builder**, then follow **Task 1** to export the APEXlang source.

## Task 1: Open the Vision CRM Source

Complete **Lab 3, Task 3** to install the skills before you edit the application.

1. Open the `CRM_APP` project folder in Visual Studio Code.

    > If you imported `crm_phase1.sql`, create `CRM_APP` before opening it.

2. If you imported `crm_phase1.sql`, export Vision CRM in APEXlang format.

    - Create an `applications/` folder in `CRM_APP` if needed.
    - In the **SQL Developer** extension, expand the CRM schema connection, then expand **APEX**.
    - Right-click **Vision CRM** and select **Export**.

        ![Export Vision CRM from the SQL Developer extension](images/task-01-step-01-apexlang-export-app.png)

    - In the export dialog, select **Browse** and choose `CRM_APP/applications/`. Select **Apply**.

        ![Choose the applications folder as the export destination](images/task-01-step-03-export-to-apps.png)

3. In **Explorer**, open the Vision CRM folder under `applications/`. Verify that it contains `application.apx` and `pages/`.

4. Open `deployments/default.json` and verify that it points to the Vision CRM application in your APEX workspace.

## Task 2: Use Patterns to Guide the Application’s Design

The [Oracle APEX UX Pattern Catalog](https://github.com/oracle/apex/tree/26.2/sample-apps/ux-pattern-catalog) shows common layouts and explains when to use them. Page patterns describe complete layouts, such as dashboards. Component primitives show individual building blocks, such as a Content Row in a report.

For more examples, see [Oracle APEX Faceted Search Patterns](https://github.com/oracle/apex/tree/26.2/sample-apps/faceted-search-pattern/apexlang) and [Oracle APEX Forms Patterns](https://github.com/oracle/apex/tree/26.2/sample-apps/forms-patterns/apexlang).

1. Download the [UX Pattern Catalog APEXlang source ZIP](https://raw.githubusercontent.com/oracle/apex/26.2/sample-apps/ux-pattern-catalog/apexlang/ux-pattern-catalog.zip).

2. Open the `patterns/` folder you created in **Lab 3, Task 1**. If you started with the Vision CRM SQL export, create `patterns/` in `CRM_APP`.

3. Extract the ZIP into `CRM_APP/patterns/ux-pattern-catalog/`. Keep the folder structure from the ZIP so Codex can read the catalog source. Verify that the extracted folder contains `application.apx` and `pages/`.

    > You can also install the catalog from the APEX App Gallery and export it in APEXlang format. Place that export, or an APEXlang export of your organization’s design patterns, in `CRM_APP/patterns/`.

4. In Codex, submit the following prompt.

    ```
    <copy>
    Review the APEXlang examples in patterns/. Find a Content Row example for the Vision CRM Leads page. Give me the source file path and explain how the example presents the title, secondary text, avatar, and value.
    </copy>
    ```

5. Review the example and keep its file path for **Task 4**. When adapting the APEX 26.2 examples, use the components and properties supported by your workspace version.

## Task 3: Import the Updated Application

Follow this task after each enhancement to view the changes in your APEX workspace.

1. In Visual Studio Code, open an `.apx` file in the Vision CRM `pages/` folder.

    ![Vision CRM page source in Visual Studio Code](images/task-03-step-01-select-page.png)

2. Verify that SQL Developer is connected to the CRM schema and that the deployment settings point to the Vision CRM application.

3. Select **Import Application**, the green arrow in the editor toolbar.

    ![Import Application button and successful import status](images/task-03-step-02-vscode-import-application.png)

4. Verify that the import succeeds. In **App Builder**, open **Vision CRM** and select **Run Application**.

## Task 4: Change the Leads Report to Content Row

1. In Codex, set **Intelligence** to **Medium**.

    ![Medium intelligence setting in Codex](images/task-04-step-01-codex-intelligence-setting.png)

2. In Codex, submit the following prompt.

    ```
    <copy>
    Use the Content Row example from patterns/ that we selected in Task 2. Convert the Classic Report on the Vision CRM Leads page to Content Row. Use the existing query, filters, navigation, and authorization.

    Show the lead name and lead type code, add an avatar, and display the lead value as a badge on the right. Validate the updated APEXlang source.
    </copy>
    ```

    ![Content Row change for the Leads report in Codex](images/task-04-step-02-apexlang-leads-content-report.png)

3. Follow **Task 3** to import the application. Open **Leads** and verify that each row shows the lead name, type code, avatar, and value.

    ![Leads report with a Content Row layout](images/task-04-step-03-view-leads-content-report.png)

## Task 5: Move the Create Buttons

1. In Codex, submit the following prompt.

    ```
    <copy>
    Move the create buttons across Vision CRM, including New Lead and New Opportunity, to the right side of the breadcrumb bar. Use a prominent button style for these actions.
    </copy>
    ```

    ![Changes to the create buttons in the APEXlang source](images/task-05-step-01-apexlang-bulk-edit-buttons.png)

2. Follow **Task 3** to import the application. Open **Leads** and **Opportunities**. Verify that the create buttons appear on the right side of the breadcrumb bar.

    ![Create button on the right side of the breadcrumb bar](images/task-05-step-02-view-bulk-edit-buttons.png)

## Task 6: Validate Lead Values

1. In Codex, submit the following prompt.

    ```
    <copy>
    Add validations to the Vision CRM lead form. Require the budget and expected value fields to accept values of zero or greater.
    </copy>
    ```

    ![Codex prompt to validate budget and expected value](images/task-06-step-01-apexlang-budget-validation.png)

2. Follow **Task 3** to import the application. Open **Leads** and select a lead.

    ![Select a lead from the Leads page](images/task-06-step-04-select-lead-to-edit.png)

3. On **Lead Detail**, select the edit icon to open **Lead Form**.

    ![Edit icon on the Lead Detail page](images/task-06-step-05-lead-detail-edit-button.png)

4. Enter a negative number in **Expected Value** and select **Apply Changes**. Verify that the form displays a validation message.

    ![Validation message for a negative expected value](images/task-06-step-06-view-budget-validation.png)

5. Restore the original **Expected Value** and test the budget field the same way.

## Task 7: Visualize Leads on a Map

1. In Codex, submit the following prompt.

    ```
    <copy>
    Add a map page to Vision CRM that shows leads by location. Label its navigation entry Lead Map.
    </copy>
    ```

    ![Codex prompt to add the lead map](images/task-07-step-01-apex-map-visualize-leads.png)

2. Follow **Task 3** to import the application. Open **Lead Map** and select a marker to view the lead details.

    ![Lead Location Map with a lead details popup](images/task-07-step-02-view-map-visualize-leads.png)

## Task 8: Build a CRM Chat Assistant

Use the Generative AI service you configured in **Lab 5**.

1. In Codex, submit the following prompt.

    ```
    <copy>
    Add a chat assistant to the Vision CRM Executive Dashboard to answer questions about leads and opportunities. Name it CRM Dashboard Assistant and label its button AI Assistant.
    </copy>
    ```

    ![Codex prompt to add an AI assistant to the Executive Dashboard](images/task-08-step-01-apexlang-crm-chat-assistant.png)

2. In Codex, submit the following prompt to add lead search.

    ```
    <copy>
    Add an on-demand tool to CRM Dashboard Assistant that searches leads by owner, branch, and stage.
    </copy>
    ```

    ![Add the lead search tool to the CRM chat assistant](images/task-08-step-02-add-search-tool.png)

3. In Codex, submit the following prompt to add lead conversion.

    ```
    <copy>
    Add an on-demand tool to CRM Dashboard Assistant that converts a lead to an opportunity.
    </copy>
    ```

    ![Add the lead conversion tool to the CRM chat assistant](images/task-08-step-03-lead-convert-tool.png)

4. Follow **Task 3** to import the application. Open the dashboard where you added the assistant and select **AI Assistant**.

    ![AI Assistant button on a Vision CRM dashboard](images/task-08-step-04-view-chat-assistant.png)

    > To review the tools in **App Builder**, open **Shared Components**. Under **Generative AI**, select **AI Agents** and open **CRM Dashboard Assistant**.

5. Submit the following prompt in the chat assistant to find leads for the sample owner.

    ```
    <copy>
    Show me recent leads owned by nyc.sales.1
    </copy>
    ```

    ![Chat assistant response listing recent leads for the sample owner](images/task-08-step-05-query-recent-leads.png)

6. Submit the following prompt to review lead `L-331`.

    ```
    <copy>
    Analyze lead L-331
    </copy>
    ```

    ![Chat assistant response with details for lead L-331](images/task-08-step-06-query-analyze-lead.png)

7. In the same conversation, submit the following prompt to convert the lead. Verify that the assistant confirms the conversion.

    ```
    <copy>
    Convert this lead to an opportunity
    </copy>
    ```

    ![Chat assistant response confirming conversion to an opportunity](images/task-08-step-07-query-convert-lead.png)

## Acknowledgements

- **Author** - Apoorva Srinivas, Principal Product Manager
- **Last Updated By/Date** - Apoorva Srinivas, Principal Product Manager, April 2026
