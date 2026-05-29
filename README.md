# Python Keylogger

A simple Python script that captures keyboard events and logs them to a timestamped file while displaying keystrokes in real time.

## Features

- Captures keyboard input using the `keyboard` library
- Creates a timestamped log file automatically
- Displays captured keys in the console
- Handles special keys such as:
  - `Space`
  - `Enter`
  - Modifier and function keys
- Graceful shutdown with `Ctrl + C`

## Requirements

- Python 3.x
- keyboard

Install the dependency:

```bash
pip install keyboard
```

## Usage

Run the script:

```bash
python Keylogger.py
```

When started, the script will:

1. Create a log file named with the current date and time.
2. Monitor keyboard events.
3. Write captured keys to the log file.
4. Display captured keys in the terminal.

Stop the program using:

```text
CTRL + C
```

## Example Output

```text
Starting Keylogger...
Press CTRL + C to stop.

hello world
```

Example log file:

```text
2026-05-29_12-30-45.log
```

## Project Structure

```text
.
├── Keylogger.py
├── README.md
└── YYYY-MM-DD_HH-MM-SS.log
```

## Notes

- Administrative privileges may be required on some operating systems for global keyboard event capture.
- The generated log file is stored in the same directory as the script.

## Disclaimer

This project is intended for educational purposes, personal automation experiments, accessibility research, and authorized system monitoring only.

Always obtain appropriate consent before monitoring keyboard input on any system. Unauthorized monitoring of user activity may violate laws, regulations, or organizational policies.

## Author

**Harsh Web Cyber**
