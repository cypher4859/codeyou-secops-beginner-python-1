# 🧩 **Week 1 – Getting Started with Python for Cybersecurity**

**Goal:**
Learn how to run your first Python script, understand basic syntax, and write your first simple security-related program.

---

## 🧠 **Learning Objectives**

By the end of this week, you will:

* Understand what Python is and why it’s used in cybersecurity.
* Know how to run a Python script on your system.
* Use `print()` to display messages and system information.
* Add comments and formatting for clarity.
* Begin thinking like a security analyst using code.

---

## ⚙️ **Setup**

Make sure you have:

* Python 3.11 or later installed.
  *(Check by running `python3 --version` or `python --version` in your terminal.)*
* VS Code or any text editor.
* A folder named `week1_intro` for your scripts.

---

## 🧩 **Walkthrough Activity**

### **Part 1: Hello, Python**

1. Open your terminal and type:

   ```bash
   python3
   ```

   You’ll enter the **interactive Python shell** (notice the `>>>` prompt).
   Type:

   ```python
   print("Hello, Analyst!")
   ```

   ✅ You should see the text appear below.
   Type `exit()` or press `Ctrl+D` to leave the shell.

2. Now create your first file:

   * In VS Code, create a file named `hello.py`.
   * Add this code:

     ```python
     # This is my first Python script
     print("Hello, Analyst!")
     print("Welcome to Python for Cybersecurity!")
     ```
   * Save and run it with:

     ```bash
     python3 hello.py
     ```

   ✅ You’ve just run your first script!

---

### **Part 2: Comments and Variables**

Add comments and variables to make your code more descriptive.

1. Update your script:

   ```python
   # Week 1 - Python Basics
   # Author: <Your Name>
   # Purpose: Print some basic info about the system

   analyst_name = "Jordan"
   organization = "EvilCorp Cyber Defense"
   print("Analyst:", analyst_name)
   print("Organization:", organization)
   ```
2. Run it again and verify the output.

🧩 *Discussion prompt:*
Why are comments useful for scripts that might later be used by other analysts or SOC teams?

---

### **Part 3: Basic System Profiling**

Now let’s make it slightly more *cybersecurity-relevant*.
Python can gather basic system info that’s useful during incident response or inventory scripts.

1. Add the following to the bottom of your script:

   ```python
   import platform
   import os

   print("\n--- System Information ---")
   print("Hostname:", platform.node())
   print("Operating System:", platform.system(), platform.release())
   print("Current User:", os.getlogin())
   ```
2. Run your script again.

✅ You should now see details like hostname, OS, and current user printed in your terminal.

---

### **Part 4: User Input**

Let’s make it interactive — this builds the foundation for collecting analyst or system data later.

1. Extend your script:

   ```python
   analyst_name = input("Enter your name: ")
   system_role = input("Enter this system's role (e.g., web server, workstation): ")

   print(f"\nSecurity Report for {analyst_name}")
   print("-------------------------------")
   print("System Role:", system_role)
   print("Hostname:", platform.node())
   print("Operating System:", platform.system(), platform.release())
   print("Current User:", os.getlogin())
   ```
2. Run the script and enter your info when prompted.

---

## 🔍 **Challenge: “Mini System Profiler”**

Create a new file called `system_profile.py` that:

1. Asks the user for:

   * Analyst name
   * Department
2. Prints:

   * A title: “System Profile Report”
   * The analyst’s name and department
   * The hostname, OS, and current user (from `platform` and `os`)
3. Prints a completion message:
   `"Report generated successfully!"`

💡 *Hint:* Combine `input()`, variables, and `print()` just like in the walkthrough.

---

## 🧩 **Optional Extension**

* Use `datetime` to print the current date and time at the start of the report:

  ```python
  from datetime import datetime
  print("Report Generated:", datetime.now())
  ```
* Try changing the script banner to a more professional style:

  ```python
  print("="*40)
  print(" EvilCorp Cyber Defense - System Profile ")
  print("="*40)
  ```

---

## ✅ **Submission**

Upload your `system_profile.py` file to your course workspace or GitHub classroom repo.
Make sure the script runs without errors and prints all required information.

---

## 🧠 **Reflection Question**

> How might gathering system information like this be useful in a real SOC or incident response investigation?

---
