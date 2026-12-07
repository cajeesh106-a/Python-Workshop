# Ollama Installation and Palindrome Program on Windows

This guide explains how to install Ollama on Windows, run the Llama 3.2 model, ask it for a Python palindrome program, and understand the code shown in the screenshot.

## 1. Prerequisites

- Windows 10 or Windows 11
- An internet connection to download Ollama and the model
- Enough free disk space for the model (the download size can vary by model version)

## 2. Install Ollama on Windows

1. Open a web browser.
2. Visit the official Ollama download page: https://ollama.com/download
3. Choose **Download for Windows**.
4. When `OllamaSetup.exe` has downloaded, open the installer.
5. Follow the installation prompts to complete the installation.
6. Start Ollama if it does not start automatically.

Only download Ollama from its official website.

## 3. Open PowerShell and check the installation

1. Open the Windows Start menu.
2. Search for **PowerShell** and open **Windows PowerShell**.
3. Enter this command and press **Enter**:

```powershell
ollama --version
```

PowerShell should display the installed Ollama version. If it says that `ollama` is not recognized, close PowerShell, open a new PowerShell window, and try again. If the problem continues, check that Ollama installed successfully.

## 4. Download and run the Llama 3.2 model

In PowerShell, enter:

```powershell
ollama run llama3.2
```

- On the first run, Ollama downloads the model. Wait for the download to finish.
- When the model is ready, the Ollama chat prompt appears as `>>>`.
- You can now type a prompt and press **Enter**.

For example:

```text
python program to find palindrome
```

## 5. Python palindrome code

Ollama provides this Python example:

```python
class Palindrome:
    def __init__(self, num):
        self.num = num

    def is_palindrome(self):
        return str(self.num) == str(self.num)[::-1]


# Test the class
num = 12321
pal = Palindrome(num)

if pal.is_palindrome():
    print(num, "is a palindrome")
else:
    print(num, "is not a palindrome")
```

## 6. Run the Python program

The screenshot shows the code inside the Ollama chat. To execute it as a Python program:

1. Open a code editor, such as Notepad or Visual Studio Code.
2. Copy the Python code above into a new file.
3. Save the file as `palindrome.py`.
4. Open PowerShell in the folder where you saved the file.
5. Run:

```powershell
python palindrome.py
```

Expected output:

```text
12321 is a palindrome
```

If the `python` command is not recognized, install Python from https://www.python.org/downloads/ and make sure the installer option to add Python to PATH is selected. Then reopen PowerShell.

## 7. How the program works

- `__init__(self, num)` stores the number in the object.
- `is_palindrome()` converts the number to a string and compares it with the reversed string.
- `[::-1]` reverses the string.
- The `if` statement prints whether the number is a palindrome.

## 8. Useful Ollama commands

| Command | Purpose |
| --- | --- |
| `ollama --version` | Check the installed Ollama version |
| `ollama list` | List models downloaded on your computer |
| `ollama run llama3.2` | Run the Llama 3.2 model |
| `/bye` | Exit the Ollama chat session |

## 9. Exit Ollama

At the Ollama `>>>` prompt, type:

```text
/bye
```

This exits the chat session and returns you to PowerShell.
