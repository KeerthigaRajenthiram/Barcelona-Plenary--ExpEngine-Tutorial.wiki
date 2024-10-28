![Alt text](http://extremexp.eu/wp-content/uploads/2023/04/logo-crop.png)


In this tutorial, we will guide you step by step through the process of writing experiment specifications using our custom **Domain-Specific Language (DSL)**. You will also learn how to run these specifications on the **Experimentation Engine**. The tutorial is designed to provide you with a comprehensive understanding of how to define experiments using the DSL and leverage the Experimentation Engine to execute them efficiently.

By the end of this tutorial, you will be able to:
- Write clear and effective experiment specifications.
- Understand key elements and syntax of the DSL.
- Run and monitor experiments on the Experimentation Engine.

Let's get started!


## Step 1: Set Up Your Development Environment

### Use an IDE

To effectively manage your project files and run or debug your code, we recommend using an Integrated Development Environment (IDE). Choose your preferred IDE to get started.

To configure and prepare **ExpEngine**, follow these steps:

1. **Install Python:**
   - Ensure Python is installed on your system. verify that Python is correctly installed by checking the version:
     ```bash
     python --version  # or python3 --version
     
     ```
2. **Create a virtual environment:**
   - Set up a Python virtual environment for the ExpEngine to manage dependencies.
     ```bash
     python -m venv env
     source env/bin/activate  # On Windows use `env\Scripts\activate`
     python3 -m pip install --upgrade pip setuptools wheel python-dotenv
     ```
## Step 2: Install ExpEngine
Install the latest version published to PyPI via
```
pip install eexp_engine
cd exp_engine
pip install -r requirements.txt
```



## Step 2: Running a  Test Example
Create a new file called ```example.py ``` and copy the code below. 

```
from eexp_engine import runner
import eexp_config

exp_name = 'IDEKO_main'
runner.run(__file__, exp_name, eexp_config)

```




     