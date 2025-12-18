# Python Banking System
This is a project I built to practice Object-Oriented Programming (OOP) and basic Data Persistence in Python.
It’s a simple command-line app that acts like a real bank, letting you create accounts, deposit money, and withdraw funds.

# How it Works

The program is split into three parts to keep the code organized:
 1.accounts.py: Handles the core "Account" logic (like checking if you have enough money before a withdrawal).
 2.bankmanager.py: This is the "brain" of the app. It manages all the accounts and makes sure they get saved to your computer.
 3.main.py: This is what you actually run. it shows the menu and takes your inputs.

I used the json module so that when you close the program, your accounts don't disappear. They get saved to a file called accounts.json.

# Note on Production Use
For a real-world, secure banking system, customer data would never be stored in a flat JSON file and committed to GitHub. A robust SQL database (like PostgreSQL or SQLite) and cloud hosting would be used. This project uses JSON solely to demonstrate foundational skills.

Happy Coding!

Created by: Shanmukh

Date: December 2025
