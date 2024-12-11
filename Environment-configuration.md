This page outlines the environment setup required for Jaci-Arch and Market-simulator to function properly. 

**Prerequisites**:

* **Operating System**: 
    * Linux (Ubuntu 20.04 or later recommended)
    * macOS (Catalina or later recommended)
    * Windows (Windows 10 or later recommended)
* **Java**: 
    * Java Development Kit (JDK) 17 or later
    * Ensure you have the JDK installed and added to your system's PATH environment variable.
* **Node.js**: 
    * Node.js version 16 or later
    * Ensure you have Node.js installed and added to your system's PATH environment variable.

**Installation Steps**:

1. **Clone the Repository**:
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```
    Replace `<repository-url>` with the actual URL of the Jaci-Arch/Market-simulator repository, and `<repository-directory>` with the desired directory name for the repository.

2. **Install Dependencies**:
    ```bash
    npm install
    ```
    This command will install all the required npm packages for Jaci-Arch and Market-simulator.

3. **Run the Application**:
    ```bash
    npm start
    ```
    This command will start the Jaci-Arch and Market-simulator application on your local machine.

**Environment Variables**:

* **JACI_ARCH_HOST**: 
    * Set this variable to the hostname or IP address of the Jaci-Arch server.
    * Default value: `localhost`
* **MARKET_SIMULATOR_HOST**: 
    * Set this variable to the hostname or IP address of the Market-simulator server.
    * Default value: `localhost`

**Additional Notes**:

* Ensure you have the necessary permissions to run the application on your local machine.
* Consult the respective documentation for Jaci-Arch and Market-simulator for further details on their functionality and configuration options.