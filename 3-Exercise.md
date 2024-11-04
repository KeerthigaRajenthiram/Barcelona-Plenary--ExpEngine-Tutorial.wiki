# DSL Tutorial: Creating a Custom Experiment Specification using DSL

In this tutorial, you'll learn to create a custom workflow in DSL by identifying key components and replacing placeholders with values tailored to your specific project. We'll guide you through defining workflows, configuring tasks, and writing experiment specifications with exercises at each step.


Step 1: Identifying the tasks and putting in the relevant folders. 


## Step 1: Drafting a Basic Workflow
Create a new file called ```Experiment.xxp ``` in the **library-experiments** directory.

Using the template below, start defining a new experiment by replacing placeholders with your values. For now, focus on creating task definitions, connections, and configurations.

```
package <package_name>;

workflow <Your_Workflow_Name> {
  define task <Task1_Name>;
  define task <Task2_Name>; // Define additional tasks as needed

  // Task CONNECTIONS
  START -> <Task1_Name> -> <Task2_Name> -> END;

  // Task CONFIGURATIONS 
  configure task <Task1_Name> {
    implementation "<Your_Implementation_Path>";
  }

  configure task <Task2_Name> {
    implementation "<Your_Implementation_Path>";
  }
}
```

## Step 2: Configuring Tasks

Configure each task by specifying the path to its implementation files.
```
// Task CONFIGURATIONS 
  configure task <Task1_Name> {
    implementation "<Your_Implementation_Path>";
  }

  configure task <Task2_Name> {
    implementation "<Your_Implementation_Path>";
  }
```

> **Note:**  
The implementation files for each task should be uploaded to the **library-tasks** directory.


 ## Step 3: Adding Data Definitions and Connections
In this step, add input data definitions and establish data connections. Use the template below to define input data and link it to specific tasks.

```
// DATA
define input data <Data_Name>;

// DATA CONNECTIONS
<Data_Name> --> <Task1_Name>.<Data_Input>;

configure data <Data_Name> {
    path "<Your_Data_Path>";
}
```

## Step 4: Defining Metrics
Define metrics to evaluate the workflow.

```
// METRICS
define metric <Metric1>;
define metric <Metric2>;
```


## Step 5: Creating Workflow Variants (Fully Determined Workflow)
Create task variants in your main workflow by modifying the task's implementation.
```
// METRICS
workflow <Variant1_Name> from <Main_Workflow_Name> {
  configure task <Variant_Task> {
    implementation "<Your_Implementation_Path>";
  }
}

workflow <Variant2_Name> from <Main_Workflow_Name> {
  configure task <Variant_Task> {
    implementation "<Your_Implementation_Path>";
  }
}

```

## Step 6: Specifying Experiment Control
Define the intent of your experiment, choose a tuning strategy (grid search or random search), and set potential values for the variability points with in a task. 

```
experiment <EXPERIMENT_NAME> {
  intent <Your_Intent>;
  control {
    <Control_Space>;
  }

  space <Control_Space> of <Task_Vairant_Name> {
    strategy <Strategy_Type>;
    param <Variability_Point1> = enum(<Value1>, <Value2>);
    param <Variability_Point2> = enum(<Value1>, <Value2>);
    
    configure task <Task_Name> {
      param <Parameter1> = <Variability_Point1>;
      param <Parameter2> = <Variability_Point2>;
    }
  }
}
```
##  Final Step: Assembling Your Experiment Specification
Combine all the steps and fill in the placeholders to complete your custom DSL workflow. Do not forget to upload the impementation files. Test the experiment specification to ensure it runs correctly.

Edit the exp_name as **Experiment** in the ```example.py```

```
from eexp_engine import runner
import eexp_config

exp_name = 'Experiment'
runner.run(__file__, exp_name, eexp_config)

```


Congratulations! You’ve successfully built and executed a custom experiment specification using ExtremeXP DSL!