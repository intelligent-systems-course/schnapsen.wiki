# Getting Started

This guide provides a detailed, step-by-step explanation of how to use the Schnapsen platform. Please ensure your Python version is at least **3.10** before proceeding. We recommend using **Conda** to manage a virtual environment for this project (see instructions below). 

> **Note:** The platform has not yet been tested with Python 3.13.

---

## 1. Cloning the Repository

The first step is to clone the repository. You can do this either by following the instructions below or by referring to GitHub’s official [Cloning a Repository guide](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).

### Steps to Clone:
1. Navigate to the main page of the repository on GitHub.
2. Locate and click the **<> Code** button above the file list.
3. Select **Download ZIP** to save the repository to your computer.
4. Decompress (extract) the downloaded ZIP file.
5. Open the extracted folder in an **Integrated Development Environment (IDE)** such as **VSCode** or **PyCharm**.

---

## 2. Setting Up an Environment

Next, you need to create a virtual environment for the project. Virtual environments help isolate dependencies to avoid conflicts with other projects. We recommend using **Conda** to manage environments.

### To set up the environment:
1. Open the terminal in your IDE and navigate to the folder where the repository was extracted.
2. Create a new Conda environment with Python 3.10 by running the following command:

   ```bash
   conda create --name project_is python=3.10
3. Once the environment is created, activate it using:
   ```sh
   conda activate project_is
   ```
##  3. Getting the platform
With the environment activated, install the Schnapsen package along with its dependencies in editable mode. To do this, run the following command in the terminal:
```sh
pip install -e .
```
## Troubleshooting
If you encounter issues related to getting started with the Schnapsen platform or are receiving errors, please refer to the [Common Errors and Solutions for Starting Schnapsen Platform ](https://github.com/intelligent-systems-course/schnapsen/wiki/ModuleNotFoundError) page for assistance.