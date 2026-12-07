# Set Up the Environment

## Introduction

Install the tools you will use to build and enhance Vision CRM. Set up a database connection for the CRM schema and configure Codex to use SQLcl.

> Using an AI coding agent or large language model incurs additional costs and requires a separate commercial agreement with its provider.

Estimated Time: 15 minutes

### Objectives

- Install Visual Studio Code and the required extensions.
- Create a database connection for the CRM schema.
- Configure the SQLcl MCP server in Codex.

## Task 1: Install Visual Studio Code

1. Open the [Visual Studio Code download page](https://code.visualstudio.com/Download).

    ![Visual Studio Code download options by operating system](images/task-01-step-01-vscode-download-page.png)

2. Download the installer for your operating system.

    ![Visual Studio Code installers for Windows, macOS, and Linux](images/task-01-step-02-vscode-select-installer.png)

3. Run the installer and accept the default options.

    ![Default options in the Visual Studio Code installer](images/task-01-step-03-vscode-installer-options.png)

4. Open Visual Studio Code. Pin it to your taskbar or Dock for quick access.

    ![Visual Studio Code welcome screen](images/task-01-step-05-vscode-first-launch.png)

## Task 2: Install the Extensions and Configure SQLcl

1. In Visual Studio Code, select **View** > **Extensions**. Search for **Codex**.

    ![Extensions search in Visual Studio Code](images/task-02-step-01-vscode-open-extensions-view.png =40%x*)

    > The workshop uses Codex. You can use another coding agent, such as Claude Code.

2. Select **Install** for the Codex extension. Open the Command Palette with `Ctrl+Shift+P` on Windows or Linux, or `Cmd+Shift+P` on macOS. Select **Codex: Set API Key** and enter your API key.

    ![Install the Codex extension and enter an API key](images/task-02-step-02-codex-set-api-key.png)

3. In **Extensions**, search for **Oracle SQL Developer for VS Code** and select **Install**.

    ![Oracle SQL Developer for VS Code in the Extensions view](images/task-02-step-03-vscode-sql-developer-extension.png =40%x*)

4. In the **SQL Developer** extension, create and save a database connection for the CRM schema associated with your APEX workspace.

    ![New database connection in the SQL Developer extension](images/task-02-step-04-sql-developer-new-connection.png)

5. In **Extensions**, search for **Python** and select **Install**.

    ![Python extension in the Extensions view](images/task-02-step-05-vscode-python-extension.png)

    > Codex may use Python for tasks such as offline syntax validation.

6. Download and extract [Oracle SQLcl](https://www.oracle.com/database/sqldeveloper/technologies/sqlcl/download/).

    ![Oracle SQLcl download page](images/task-02-step-06-sqlcl-download.png)

    > SQLcl requires Java. Check that a Java Runtime Environment (JRE) or Java Development Kit (JDK) is available on your system's `PATH`.

7. In Codex, open **Codex Settings**.

    ![Codex Settings in Visual Studio Code](images/task-02-step-07-codex-settings.png)

8. Select **MCP servers** > **Add server**.

    ![Add an MCP server in Codex Settings](images/task-02-step-08-add-mcp-server.png)

9. On **Connect to a custom MCP**, enter the SQLcl server settings.

    - Enter `sqlcl` in **Name**.
    - In **Command to launch**, enter the full path to the SQLcl executable in `sqlcl/bin/`.
    - Under **Arguments**, add `-mcp`.

    Select **Save**.

    ![SQLcl server settings and the Save button](images/task-02-step-09-sqlcl-mcp-settings.png)

## Acknowledgements

- **Author** - Apoorva Srinivas, Principal Product Manager
- **Last Updated By/Date** - Apoorva Srinivas, Principal Product Manager, April 2026
