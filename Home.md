
![image](https://github.com/user-attachments/assets/a2579b62-cfe5-43e2-ad44-7ad57cde8c83)



# Mirror Mirror Application Wiki Content

## Home Page (Overview)
**Mirror Mirror Application**

Welcome to the **Mirror Mirror Application Wiki**! This application provides a sophisticated reverse shell utility with a user-friendly interface for setting up and managing reverse connections, generating payloads, and receiving guidance based on dynamic network analysis.

### Key Features:
- Database-driven "Next Best Actions" suggestions.
- Customizable reverse shell generation.
- Dynamic shell type selection: Bash or PowerShell.
- Integrated command suggestions and payload generation for effective penetration testing.

### Navigation Links:
- [Installation Guide](#installation-guide)
- [Usage Instructions](#usage-instructions)
- [Database Structure](#database-structure)
- [Troubleshooting](#troubleshooting)
- [Contribution Guide](#contribution-guide)

## Installation Guide
### Installation Guide for Mirror Mirror
This guide will walk you through installing the Mirror Mirror application on your system.

#### Requirements:
- **Python 3.x**
- **Tkinter**: GUI toolkit for Python (usually included with Python distributions).
- **SQLite3**: For managing the integrated database (`mirror_mirror.db`).

#### Steps:
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/TerminalNator2000/mirror-mirror-app.git
   cd mirror-mirror-app
   ```

2. **Install Dependencies**:
   If any dependencies are missing, you can install them using:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Application**:
   To start the GUI:
   ```bash
   python mirror_mirror_gui.py
   ```

4. **Database Setup**:
   Ensure that the SQLite database (`mirror_mirror.db`) is correctly populated with the necessary tables and data. If you need to recreate the database, use the provided SQL script (`create_mirror_mirror_db.sql`).

## Usage Instructions
### Running and Using Mirror Mirror
1. **Launching the Application**:
   - After running `python mirror_mirror_gui.py`, a GUI window will launch.

2. **User Interface Components**:
   - **IP Address to Connect To**: Input the target IP.
   - **Port to Connect To**: Input the target port.
   - **Send From Port & Listen On Port**: Configure your ports for interaction.
   - **Shell Type**: Use the dropdown to select between **Bash** and **PowerShell**.
   - **Generate Reverse Shell**: Initiate the connection.

3. **Sending Commands**:
   - Once the connection is established, you can send commands via the input box provided in the interface.
   - The output will be displayed in the logs and the shell output box.

4. **Next Best Actions**:
   - If the connection fails, the application will provide a recommended course of action using suggestions from the SQLite database.

## Database Structure
### Tables in `mirror_mirror.db`
The database has two main tables to drive the suggestions and operations:

1. **`next_best_actions`**:
   - **Columns**: `status`, `action`
   - Provides suggestions for connection statuses (e.g., successful connection, failed connection, invalid IP format).

2. **`rwuc_suggestions`**:
   - **Columns**: `port_type`, `service_name`, `command_suggestion`
   - Stores command suggestions for specific ports and services to help the user perform targeted actions.

### Example Entries
- **Port 53 (DNS)**: `Use: dig @target_ip or nslookup target_ip to check DNS service. You may also run nmap -sU -p 53 for UDP scan or nmap -sT -p 53 for TCP scan.`

## Troubleshooting
### Common Issues
1. **WinError 10053**
   - **Description**: `[WinError 10053] An established connection was aborted by the software in your host machine`.
   - **Solution**: This is usually caused by firewall or antivirus software. Make sure to allow the application through your firewall and ensure the target ports are open.

2. **No Active Shell Connection**
   - **Description**: Error when trying to send a shell command without a successful connection.
   - **Solution**: Double-check the IP and port settings. Review the log messages for more details, and follow the **Next Best Actions** suggested by the app.

3. **Timeouts or Connection Failures**
   - **Description**: Issues when connecting to the target.
   - **Solution**: Ensure the target server is reachable, and adjust timeout values in the code if necessary.

## Contribution Guide
### How to Contribute
Contributions are welcome! Here’s how you can get started:

1. **Fork the Repository** on GitHub.
2. **Create a Branch** for your feature:
   ```bash
   git checkout -b feature/YourFeatureName
   ```
3. **Commit Your Changes**:
   ```bash
   git commit -m "Add YourFeatureName"
   ```
4. **Push to Your Branch**:
   ```bash
   git push origin feature/YourFeatureName
   ```
5. **Open a Pull Request**: Navigate to your fork on GitHub and create a pull request.

#### Contribution Guidelines:
- Please ensure that any new features are documented and tested.
- Follow the existing code style and conventions for consistency.
- When contributing, mention any issues related to your changes in your pull request.

## Features Explained
### Detailed Features of Mirror Mirror
1. **Reverse Shell Generation**:
   - Fully customizable reverse shell generation.
   - Define IP, ports, and connection details via the GUI.

2. **Shell Type Selection**:
   - Choose between Bash and PowerShell depending on the environment of the target machine.
   - Switch shell types easily using the dropdown menu in the GUI.

3. **Automated Payload Suggestions**:
   - Payload suggestions are generated dynamically based on the user’s configuration.
   - Provides **Recommended Way to Use Commands (RWUC)** suggestions for ports and services to assist with post-exploitation tasks.

## Advanced Usage Scenarios
### Leveraging Mirror Mirror for Penetration Testing
- **Penetration Testing**: Mirror Mirror can be used to test your own systems for vulnerabilities, aiding in identifying weak points in your network configuration.
- **Bug Bounty Programs**: By utilizing the dynamic payload and RWUC suggestions, Mirror Mirror assists in gathering actionable data for bug bounty targets.
- **Integration with Existing Toolsets**: Use the output from **Nmap** or other scanning tools, and let Mirror Mirror suggest potential next actions based on open ports and identified services.

### Examples of Advanced Usage
- **Using Port 443 (HTTPS)**: After identifying an open port 443, Mirror Mirror can suggest commands like `openssl s_client -connect target_ip:443` to verify SSL certificates and check vulnerabilities.
- **Enumerating FTP Services**: On discovering an open FTP port (21), the application might suggest using `nmap -sV -p 21` for version detection, providing you with more specific vectors of attack.

Feel free to contact us at [mnations058@gmail.com](mailto:mnations058@gmail.com) for any questions or support regarding this project.




