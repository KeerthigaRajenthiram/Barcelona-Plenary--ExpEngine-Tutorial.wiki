![Alt text](http://extremexp.eu/wp-content/uploads/2023/04/logo-crop.png)

In this tutorial, we will guide you step by step through the process of writing experiment specifications using our custom **Domain-Specific Language (DSL)**. You will also learn how to run these specifications on the **Experimentation Engine**. The tutorial is designed to provide you with a comprehensive understanding of how to define experiments using the DSL and leverage the Experimentation Engine to execute them efficiently.

## Step 1: Set Up Your Development Environment

### 1. Clone the Repository

Start by cloning the repository to access all required files and examples. This will serve as your working project throughout the tutorial.

```
git clone https://github.com/KeerthigaRajenthiram/Barcelona-Plenary--ExpEngine-Tutorial.git
```



### 2.Use an IDE

To effectively manage your project files and run or debug your code, we recommend using an Integrated Development Environment (IDE). Choose your preferred IDE to get started.

1. **Install Python:**
   - Ensure Python is installed on your system. verify that Python is correctly installed by checking the version:
     ```bash
     python --version  # or python3 --version
     
     ```
2. **Install Java (for Proactive integration)​:**
   - Ensure Java 13.0.2 is installed on your system. Verify that you have the required version of Java installed:
     ```bash
     java --version
     
     ```
3. **Create a virtual environment:**
   - Set up a Python virtual environment for the ExpEngine to manage dependencies.
     ```bash
     python -m venv env
     source env/bin/activate  # On Windows use `env\Scripts\activate`
     python3 -m pip install --upgrade pip setuptools wheel python-dotenv
     ```

### 3.Install ExpEngine
Install the latest version published to PyPI via
```
pip install eexp_engine
```
### 4. User Configuration
1. Proactive (for experiment execution)

Add your Proactive credentials to the ```eexp_config.py``` file. Contact Activeeon if you do not have credentials.
```
PROACTIVE_USERNAME="###"
PROACTIVE_PASSWORD="###"
```
2. Postman (for data abstraction layer)

Add your access token for Postman. Contact CUNI to obtain your token. For this tutorial, we’ve provided a temporary token for you to use.
```
DATA_ABSTRACTION_BASE_URL = "https://api.expvis.smartarch.cz/api"
DATA_ABSTRACTION_ACCESS_TOKEN = '###'
```

## Step 2: Running a  Test Example
To verify that your setup is correct, run the ```example.py``` file provided in the repository:
1. Run the example script:
```
python example.py
```
2. Check the Output: If the setup is correct, the output should match the expected results below:

    - In the terminal: You should see the workflow execution in the terminal. 
   
![Description of image](https://raw.githubusercontent.com/KeerthigaRajenthiram/Barcelona-Plenary--ExpEngine-Tutorial/refs/heads/main/images/img_1.png)

   - On try.activeeon.com

   ![Description of image](https://raw.githubusercontent.com/KeerthigaRajenthiram/Barcelona-Plenary--ExpEngine-Tutorial/refs/heads/main/images/img_2.png)

    - On Postman
   
![Description of image](https://raw.githubusercontent.com/KeerthigaRajenthiram/Barcelona-Plenary--ExpEngine-Tutorial/refs/heads/main/images/img_3.png)



If you see the above results, your project files are configured correctly, and you're ready to move forward.
     