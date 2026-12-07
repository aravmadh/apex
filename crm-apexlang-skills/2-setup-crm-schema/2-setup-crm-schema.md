# Set Up the CRM Schema and Sample Data

## Introduction

Create the CRM schema and load its sample data in SQL Workshop. You will use this schema to generate the Vision CRM application in **Lab 3**.

Estimated Time: 15 minutes

### Objectives

- Download the CRM schema and sample data scripts.
- Run both scripts in SQL Workshop and check the results.

## Task 1: Download the CRM Schema Scripts

1. Download both SQL scripts to your local machine.

    - [`01_crm_ddl.sql`](https://c4u02.objectstorage.us-ashburn-1.oci.customer-oci.com/p/9DEArLjsgbKXuJgQtSG95E8hMXRFtxgHR8jiHbqz4HgyVYXVnSo0SC_s-zq5CJA3/n/c4u02/b/hosted-files/o/01_crm_ddl.sql)
    - [`02_crm_sample_data.sql`](https://c4u02.objectstorage.us-ashburn-1.oci.customer-oci.com/p/9DEArLjsgbKXuJgQtSG95E8hMXRFtxgHR8jiHbqz4HgyVYXVnSo0SC_s-zq5CJA3/n/c4u02/b/hosted-files/o/02_crm_sample_data.sql)

## Task 2: Run the CRM Schema Scripts

1. In your APEX workspace, select **SQL Workshop** > **SQL Scripts**.

    ![SQL Scripts page in SQL Workshop](images/task-02-step-01-sql-scripts.png)

2. Select **Upload**.

    ![Upload a file on the SQL Scripts page](images/task-02-step-02-click-upload.png)

3. Select `01_crm_ddl.sql` and then select **Upload**. Repeat for `02_crm_sample_data.sql`.

    ![Upload Script dialog in SQL Workshop](images/task-02-step-03-upload-script.png)

4. On **SQL Scripts**, select the **Run** icon for `01_crm_ddl.sql`.

    ![Run the schema script before the sample data script](images/task-02-step-05-apex-sql-scripts-run.png)

5. On the confirmation page, select **Run**.

    ![Confirm the run of the CRM schema script](images/task-02-step-06-run-script.png)

6. Check the **Results** for the schema script. Return to **SQL Scripts** and run `02_crm_sample_data.sql` the same way. Review its results to verify that the sample data loaded.

    ![Results for the completed CRM schema script](images/task-02-step-07-script-results.png)

## Acknowledgements

- **Author** - Apoorva Srinivas, Principal Product Manager
- **Last Updated By/Date** - Apoorva Srinivas, Principal Product Manager, April 2026
