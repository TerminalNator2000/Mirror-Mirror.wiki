
![image](https://github.com/user-attachments/assets/d173628e-d0d1-4bf3-9595-e89f380148ff)



# Mirror Mirror - GUI Guide

## Overview

The **Mirror Mirror** tool now comes with a user-friendly graphical user interface (GUI), allowing users to generate reverse shell payloads without using the command line. This GUI was created using Python's **Tkinter** library, providing a simple and intuitive way to customize payload parameters and quickly generate shellcode. The GUI version of Mirror Mirror aims to make payload generation accessible to those who prefer a graphical experience.

## Features of the GUI

The GUI offers the following features to simplify reverse shell payload generation:

- **IP Address Input**: Enter the listening IP address for the reverse shell.
- **Port Input**: Specify the port to which the shell should connect.
- **Language Selection**: Choose the target language for the generated shellcode (Python, C, CSharp, PowerShell).
- **Variable Name**: Define the name of the variable to hold the shellcode.
- **Shell Type**: Choose the shell type (`cmd` or `PowerShell`) to specify the kind of reverse shell you want.
- **Save Option**: Check a box to save the generated shellcode to a binary file.
- **Output File Path**: Browse and specify the output file location for the saved shellcode.
- **Generate Button**: Click to generate the shellcode with the given settings.

## How to Use the GUI

### Step-by-Step Instructions

1. **Launch the GUI**: Run the `mirrormirror_gui.py` script using Python to open the graphical interface. Ensure you have all necessary dependencies installed (e.g., Tkinter).

   ```sh
   python mirrormirror_gui.py
   ```

2. **Enter IP Address**: In the **IP Address** field, enter the IP address of your listening server. This IP should be accessible for the reverse shell connection.

3. **Specify Port**: Enter the desired **Port** number that your listening server will be using. This is where the generated reverse shell will connect.

4. **Choose Language**: Use the **Language** dropdown menu to select the programming language in which you want the shellcode to be generated. Available options include Python, C, C#, and PowerShell.

5. **Set Variable Name**: Enter the name for the variable that will contain the generated shellcode. By default, this is set to `buf`.

6. **Select Shell Type**: Use the **Shell Type** dropdown to specify the type of shell you want (`cmd` or `PowerShell`). This determines the kind of command line environment the reverse shell will provide.

7. **Save to File (Optional)**: If you want to save the generated shellcode to a file, check the **Save to File** option. This will activate the file-saving functionality.

8. **Specify Output File**: If saving the shellcode, click the **Browse** button to specify where to save the output file. You can enter a custom path or use the file browser to navigate to your desired location.

9. **Generate Shellcode**: Once all fields are filled, click the **Generate Shellcode** button. The script will execute and either provide a success message (displaying the generated shellcode) or an error message if any issue arises.

### Example Usage

Imagine you need to generate a Python reverse shell for an IP address `192.168.1.10` and port `4444`:

- Enter **192.168.1.10** in the IP Address field.
- Enter **4444** in the Port field.
- Select **Python** from the Language dropdown.
- Keep **buf** as the variable name.
- Choose **cmd** as the shell type.
- Check **Save to File** and use the **Browse** button to select an output location (`payload.bin`).
- Click **Generate Shellcode**.

If everything is correct, you will see a message indicating that the shellcode has been successfully generated and saved.

## Requirements

To use the GUI version of Mirror Mirror, make sure you have the following installed:

- **Python 3.6+**: Required for running the tool.
- **Tkinter**: Comes pre-installed with most Python distributions. It is used for creating the GUI.
- **Keystone Engine**: This is required for the shellcode assembly process. Install it using:
  ```sh
  pip install keystone-engine
  ```
- **Mirror Mirror Script**: Ensure that `mirrormirror.py` is in the same directory as the GUI script or adjust the script path accordingly.

## Troubleshooting

1. **IP Address or Port Missing**: If you forget to enter either an IP Address or Port, the tool will show an error prompt (`Input Error`). These fields are mandatory for generating a reverse shell.

2. **Command Execution Issues**: If the script fails while running, ensure that:
   - Python is added to your system's PATH.
   - The `mirrormirror.py` file is in the correct directory.
   - You have sufficient permissions to execute scripts.

3. **Output Not Saved**: If the **Save to File** option is checked but no file is generated, check that the specified path is valid and that you have permission to write to the directory.

## Future Improvements

While the current version of the GUI is functional, there are several improvements that can be made:

- **Enhanced Validation**: Adding more comprehensive checks for valid IP addresses and ports.
- **Progress Bar**: Adding a progress bar to indicate the shellcode generation process.
- **Custom Themes**: Making the GUI look more attractive by including modern themes or styling.
- **Additional Language Support**: Expanding the list of supported languages.

## Contribution

We are always open to community contributions! If you have ideas for improving the GUI or extending its functionality, please refer to our contribution guidelines on the main wiki page. Some areas where contributions would be appreciated include:

- Implementing modern GUI design elements for better user experience.
- Adding additional language support for shellcode generation.
- Testing on different platforms (Windows, macOS, Linux) to improve compatibility.

## Contact

For any questions, feedback, or support regarding the Mirror Mirror GUI, please contact us:

- **Project Owner**: Mark Nations (Markus)
- **Email**: mnations058@gmail.com

