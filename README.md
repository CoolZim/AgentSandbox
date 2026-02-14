# AgentSandbox
First attempt at getting the computer to complete unit tests.

## 🛠️ Prerequisites & Local Environment Setup

To participate in this demo, ensure your workstation is configured with the following enterprise-grade toolchain. We avoid "Magic" installers to ensure full transparency of the build process.

### 1. Core Runtimes
* **.NET 10 SDK**: The backend engine.
    * [Download .NET 10](https://dotnet.microsoft.com/download)
* **Node.js (v22.x LTS or higher)**: The frontend runtime.
    * [Download Node.js](https://nodejs.org/)
* **Angular CLI (v21.x)**: Global install via terminal:
    ```bash
    npm install -g @angular/cli
    ```

### 2. Version Control & Management
* **Git**: Core version control.
    * [Download Git](https://git-scm.com/)
* **GitHub CLI (`gh`)**: For managing Agile stories and PRs from the terminal.
    * [Download GitHub CLI](https://cli.github.com/)

### 3. Containerization (No Docker Desktop)
We utilize **Docker-CE** and **docker-compose** directly to mimic a production Linux environment.
* **Windows Users**: Install [WSL 2](https://learn.microsoft.com/en-us/windows/wsl/install) and then install [Docker Engine via Ubuntu](https://docs.docker.com/engine/install/ubuntu/).
* **Linux Users**: Follow the standard [Docker Engine installation](https://docs.docker.com/engine/install/).
* **Verification**:
    ```bash
    docker compose version
    ```

### 4. Recommended IDE & Extensions
* **Visual Studio Code**
* **Gemini Code Assist**: For AI-driven "Agentic" development.
* **C# Dev Kit**: Official Microsoft extension for .NET 10 support.
* **Angular Language Service**: For intelligent frontend tooling.

### 5. Gemini Code Assist Integration
* Install Gemini Code Assist in VS Code by Google Cloud.
* Click the Gemini icon (sparkle) in the Activity Bar.
* Login to Google using your Google account.
* Bottom status bar, click Gemini Code Assist: <project name> or No Project
* Select the active Google Cloud project from the list.
* Status bar should display Gemini Code Assist: Active.

---
