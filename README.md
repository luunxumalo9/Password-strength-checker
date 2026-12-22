# Password Strength Checker 

## Project Overview

A beginner Python cybersecurity project that evaluates password strength based on different security criteria.

## Features

- Checks password length.
- Identifies uppercase letters.
- Checks for lowercase letters.
- Checks for numbers.
- Checks for special characters.
- Assigns a password strength score.
- Provides recommendations to improve weak passwords.
- Handles empty password input. 
- Rejects common passwords.
- Penalizes repeated characters.

## Technologies Used

- Python 3.
- Kali Linux.
- Nano text editor.

## Project Structure

- password_checker.py – Main Python program.

## Limitations
My checker only counts character types and length, so it can be wrong in two cases:
- A long passphrase like "mangotreebluewindowsky" scores Weak, even though length makes it hard to guess.
- "Abcdefghijk1!" scores Strong, even though it is just an alphabet run and easy to guess.

To judge these better, the checker would need to estimate how hard a password is to guess (for example, by detecting patterns and dictionary words) instead of just counting character types.

## What I Learned

- Python functions and conditional statements.
- Password validation.
- Input handling.
- Debugging Python errors.
- Running Python scripts in Kali Linux.

