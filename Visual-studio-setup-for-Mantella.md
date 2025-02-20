# Using Visual Studio for Mantella

In addition to Visual Studio Code, you can alternatively use Visual Studio 2022 for Mantella Python development.
Visual Studio allows you to edit, run and debug Mantella from within the IDE.

## Requirements
* Visual Studio 2022
* Python 3.11
* Git for Windows
* Mantella source code, cloned or downloaded
* Create the Python virtual environment using these instructions:

[https://github.com/art-from-the-machine/Mantella#contribute](https://github.com/art-from-the-machine/Mantella#contribute)

## Installation
Install Visual Studio 2022, if not already installed.
In the Visual Studio Installer, make sure that the Python Workload is enabled:
#
![image](https://github.com/user-attachments/assets/b0b928ae-7633-427c-b539-e06c243f6ed5)
#
* Start Visual Studio
* Choose 'Create a new project'
* Select 'From Existing Python code'
#
![image](https://github.com/user-attachments/assets/a04b2cdb-e2bd-4c0e-bb2d-f71ea041312f)
#
* Fill in the project info. Location should be the directory containing the main Mantella folder.
#
![image](https://github.com/user-attachments/assets/86e70156-0696-4f71-80b4-10e6e9314b8a)
#
Next, choose the directory where 'main.py' is located:
#
![image](https://github.com/user-attachments/assets/eaf1e754-6379-4555-b907-0c9bcf9434b0)
#
Click 'Next', verifying that 'main.py' is detected:
#
![image](https://github.com/user-attachments/assets/e4fb3a93-a639-42ae-82b9-a05bfd1bbd47)
#
Next, verify that 'Detect Virtual Environments' is enabled:
#
![image](https://github.com/user-attachments/assets/62ffff41-4ad6-4cc4-ae05-eb121c466496)
#
Click 'Finish' to exit the wizard.

The result should be like this:
#
![image](https://github.com/user-attachments/assets/67dae3a5-458a-4c62-92fd-0cd2e0e4b3cd)
#
You should now be able to run Mantella by selecting 'Start' in Visual Studio. Expect errors from Mantella until configuration is completed.





