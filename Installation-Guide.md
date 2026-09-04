# Installation Guide

## Requisites
* **C compiler**: For compiling the source
* **Python**: For tests and LLVMlite bindings
* **LLVMlite** (`pip install llvmlite`): For executing the `.ll` file if you don't have a LLVM executor. You can modify the `llvm/llvm.py` for calling your llvm compiler instead

## Good to haves
* **AutoPy**: Automatize compiling (for cl and gcc) and testing

## Compiling from source

1. Download the code

```bash
git clone https://github.com/Pacsfury/Gravel-Launcher
cd Gravel-Launcher
```

2. Compile

**With [AutoPy](https://github.com/Pacsfury/AutoPy)**
```bash
autopy cl
autopy gcc
# Decide which to execute depending on your C compiler
```

**Without AutoPy**
```bash
gcc -Wall src/*.c -o gravel
```
_Change the order to fit your compiler commands_

3. Test

To know if the compiler has been sucessfully compiled, test if generated outputs match the expected ones. You should run these commands when you implement or change something before sending a PR.

**With AutoPy**
```bash
autopy test
```

**Without AutoPy**
```bash
python -u tests/tests.py
```

## From releases (Windows only)

Download the Zip. Extract the Exe. The llvm/ folder has a binding for compiling .ll files without a llvm executor. 

To know if the compiler has been sucessfully compiled, test if generated outputs match the expected ones. You should run these commands when you implement or change something before sending a PR.

**With AutoPy**
```bash
autopy test
```

**Without AutoPy**
```bash
python -u tests/tests.py
