# Example DSL Code Walkthrough

This guide provides a detailed walkthrough of the example DSL sepcification. 

> **Note**: You can find the DSL files for the main workflow and subworkflows under the folder `exp_engine/library-experiments`.

---

We’ll go through each part of the DSL code in detail.
## 1. Package and Workflow Definition

### Package Definition:
This sets the package or namespace as Example, which groups all workflows, tasks, and configurations in this file.


```plaintext
package Example;
```

### Workflow Definition:
This defines the main workflow named Example_main, which contains the tasks and configurations.

```plaintext
workflow Example_main { ... }
```

## 2. Task Definitions
Defining Tasks: Here, Task1, Task2, Task3, and Task4 are defined as the tasks of this workflow.
```plaintext
define task Task1;
define task Task2;
define task Task3;
define task Task4;
```



## 3. Task Connections
Setting up Task Order:
```
START -> Task1 -> Task2 -> Task3 -> Task4 -> END;
```
This line specifies the sequence of tasks from START to END, meaning that the workflow will execute Task1 to Task4 in order.

## 4. Task Configuration
Each task is linked to its implementation file, which contains the task logic.

```
configure task Task1 {
  implementation "Example/Task1";
}
```
- It is important to note that you must provide the implementation files (for example, in Python) along with the corresponding DSL files in `.xxp` format. These should be placed in the `exp_engine/library-tasks` directory.
- For example, Task1 should have a corresponding files under Example/Task1.

### Subworkflows:
Next, let’s see how to configure a subworkflow within the main workflow. A task can also serve as a subworkflow. 

In this example, `Task4` is configured as a subworkflow that contains two tasks: Task 5 and Task 6, and you can find the DSL specification for this subworkflow in the `Task4_main.xxp` file located in the `library-experiments` directory.

```
configure task Task4 {
  subworkflow "Task4_main";
}
```
`Task4_main.xxp`
```

workflow Task4_main{
  define task Task5;
  define task Task6;

  // Task CONNECTIONS
  START -> Task5 -> Task6 -> END;

  configure task Task5 {
    implementation "Example/Task5";
  }

  configure task Task6 {
    implementation "Example/Task6";
  }

}
```


## 5. Data Definition and Connections
Define Input Data:
```
define input data InputData;

InputData --> Task1.InputData;

configure data InputData {
  path "/data-subset/**";
}
```

Next, you can define the data. In this example, `Task1` receives `InputData` as its input. You need to establish the connection and configure the data by specifying the path to the input data files. Please ensure that you upload the input data files or datasets into the `library-datasets` directory.


## 6. Metrics
Define metrics to evaluate workflow performance. These metrics will be used to assess the workflow’s results. Define metrics within the task that generates them.

```
`Task6.xxp`
```
```
task Task6 {

      define metric example_accuracy {
        semanticType accuracy;
        kind single-value;
        type double;
    }

    implementation "Example/Task6/task.py";
}
```


## 7. Workflow Variants (Fully determined workflows)
Variants allow for alternative task implementations within the same workflow structure.

```
workflow FDW1 from Example_main {
  configure task Task2 {
    implementation "Example/Task2_v1";
  }
}

workflow FDW2 from Example_main {
  configure task Task2 {
    implementation "Example/Task2_v2";
  }
}

```

Let's discuss an important concept: **workflow variants**. A task can be implemented in different ways, resulting in multiple workflow variants based on the base workflow. In this example, `Task2` has two variants: `Task2_v1` and `Task2_v2`, each with a distinct implementation.

## 8. Experiment Specification

Next, let's discuss the experiment specification. You create spaces to provide different configurations for each workflow variant. For example, `S1` is for `Task2_v1`, which includes two parameters as variability points. Each parametric variability point can be defined as a set of enum or range values. The strategy specified here is `gridsearch`, meaning the experimentation engine will run through all possible configurations within the space.

Similarly, there is another space, `S2`, which operates on the second variant of `Task2`. In this way, you can create spaces for different tasks and their parametric variants.

```
experiment EXP {
  control {
    S1 -> S2;
  }

space S1 of Task2_v1 {
    strategy gridsearch;
    param param1_vp = enum(2,4);
    param param2_vp = enum(20,40);
    configure task Task2 {
      param param1 = param1_vp;
      param param2 = param2_vp;
    }
  }

   space S2 of Task2_v2 {
    strategy gridsearch;
    param param1_vp = enum(5, 7);
    param param2_vp = range(30, 34, 2);
    configure task Task2 {
      param param1 = param1_vp;
      param param2 = param2_vp;
    }
  }
  ```


## Conclusion

Now that we have completed the code walkthrough, you should have a solid understanding of how the DSL code is structured and functions. You are encouraged to take this knowledge and apply it to the upcoming exercise. Good luck, and have fun experimenting with ExpEngine!

