
# 1. Install Requirements

# 1.1. Python

We want to install Python from the official and NOT FROM MICROSOFT Store:

- [Python](https://www.python.org/)

# 1.2. Text Editor (IDE)

We'll be using a simple text editor. It's an educational decision, my own opinion and only temporary. You can switch to wichever editor you prefer later on in the course.

- [Kate](https://kate-editor.org/)

# 2. Environment Setup

## 2.1. Project Setup

1. Open a new folder (de preference in your `~/projects/` directory) in Kate.
2. Create a new file titled 'HelloWorld.py' and paste the following line:

```python
print("Hello, World!")
```

3. Open a new terminal to run the code by `View` -> `Tool Views` -> Tick `Show Terminal`
4. Run the following command:

```sh
python HelloWorld.py
```

If everything works, then congradulations you have every install requirement!

## 2.2. Virtual Environment Setup

Let's create a virtual environment named `.venv` by running the `venv` module:

```sh
python -m venv .venv
```

that `-m` stands for "module" which is a python module.

You can activate it by running the right activation script for your shell:

```sh
.\.venv\Scripts\Activate.ps1
```

If Windows or Powershell complains about "execution policy" then you should enable it with:

```sh
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

You can now install dependencies into your virtual environment:

```sh
pip install numpy pandas matplotlib scikit-learn
```

## 2.3. Jupyter Notebook Setup

[IPython](https://ipython.org/) is a python package that adds many QoL (Quality-of-Life) improvements to your python REPL experience. It also enables Jupyter notebook integration with apps such as JupyterLab by exposing your `venv` as a kernel.

Install in your environment by running:

```sh
pip install ipykernel
```

[Jupyter Notebook](https://jupyter.org/) is a document format to for computations heavily used in machine learning and data science. Most of the time, it's displayed in a web interface, and JupyterLab is the official implementation, although VSCode, PyCharm, and other IDEs do have their own implementations.

JupyterLab is a web app written in Python and therefore needs its own `venv`. It treats each `venv` as a **kernel**:

<div aligh="center">
	<img src="assets/excalidraw/JupyterArch.svg">
</div>

JupyterLab, the official implementation of the jupyter kernel protocole, is a python application and therefore requires its own virtual environment as well. Running JupyterLab on an environment would automatically help it detect the current environment as an available kernel but what if I want to use another virtual environment as a kernel? Then I would need to *register* that other environment as an available kernel. From the environment you wish to register, run:

```sh
python -m ipykernel install --user --name mlkit --display-name "Python (mlkit)"
```

you can check what kernels are visible to Jupyter by running:

```sh
python -m jupyter kernelspec list
```

to make sure your environment was correctly installed as a kernel.