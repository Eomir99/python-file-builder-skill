---
name: python-file-builder
description: Create, edit, save, test, and repair complete Python .py files in the user's workspace. Use for Python programs, beginner coding tasks, games, scripts, and whenever the user asks the agent to make or fix a Python file.
version: 1.0.0
category: dev
tags: [python, coding, files, beginner, testing, windows]
platforms: [windows, linux, macos]
status: published
confidence: 0.95
source: taught
teacher_model: gpt-5.6-thinking
created: 2026-07-29T09:54:00Z
---

## When to Use

Use this skill whenever the user asks you to create, save, edit, debug, repair, or run a Python program or a .py file. It is especially important for beginner projects, small games, command-line tools, automation scripts, and tasks where the user expects an actual file rather than only code displayed in chat.

## Procedure

1. Identify the exact program the user requested and make a short internal checklist of its required features. Keep the scope simple and do not add a GUI, database, web framework, installer, virtual environment, or extra files unless the user asks for them.
2. Choose a clear project folder and filename. If the user did not specify them, use a short lowercase project folder and create the main program as main.py. Work only inside the chosen project folder.
3. Inspect the current folder before changing anything. Do not overwrite an existing file unless the user asked you to edit it. If a file already exists, read it before making changes.
4. Use the available file-writing tool to create the actual .py file. Do not stop after showing code in chat. Do not put Markdown code fences, commentary, or file labels inside the Python file.
5. If no file-writing tool is available, say clearly that you cannot directly create the file in the current chat. Then provide the complete contents of the file in one Python code block and give simple Windows instructions for saving it. Never claim that a file was created when it was not.
6. Write complete runnable Python 3 code. Prefer the Python standard library. Include all required imports, define a main function when appropriate, and normally finish with if __name__ == "__main__": main().
7. Keep beginner projects easy to understand. Use descriptive variable and function names, short functions, simple control flow, and a few useful comments. Avoid advanced patterns unless they solve a real requirement.
8. Make interactive programs resistant to bad input. Normalize text input with strip and lower when appropriate, explain valid choices, handle invalid input without crashing, and provide a clean way to quit.
9. After writing or editing the file, verify its syntax by running python -m py_compile on the file. On Windows, try py -m py_compile if python is unavailable. Read the complete error message, fix the file, and repeat the check until it succeeds.
10. Test important non-interactive logic without leaving the program waiting for keyboard input. Prefer calling functions directly or using small assertions. Do not start an endless interactive session during verification.
11. Confirm that the requested file exists after writing it. Check that its extension is .py, it is in the intended folder, it is not empty, and it contains no unfinished placeholders such as TODO, pass, or "add code here" unless the user explicitly requested a template.
12. Before finishing, compare the result with every item in the feature checklist. Fix missing features before reporting completion.
13. Report only verified results. Tell the user the exact file path, the command to run it, what was tested, and whether the test succeeded. Keep the explanation short and beginner-friendly.
14. When repairing a program, change only what is needed, preserve working behavior, rerun the syntax check, and explain the cause of the error in simple language.
15. For a rock-paper-scissors game, use random.choice for the computer, accept rock, paper, and scissors case-insensitively, reject invalid choices without crashing, determine wins and ties correctly, show the computer's choice, keep score if requested, and allow the user to play again or quit.

## Pitfalls

- Printing code in chat but failing to create the requested file.
- Claiming that a file was created, saved, run, or tested without tool evidence.
- Writing Markdown backticks or explanatory text into the .py file.
- Creating many files or installing packages for a simple beginner task.
- Overwriting an existing file without reading it first.
- Running an interactive program during testing and becoming stuck waiting for input.
- Ignoring a syntax error, truncated output, missing import, wrong indentation, or incomplete function.
- Using Linux-only commands or paths when the user is on Windows.
- Adding features the user did not request instead of completing the basic program.
- Reporting success before checking that the file exists and compiles.

## Verification

- The requested .py file exists in the intended project folder.
- The file contains complete Python code and no Markdown fences.
- python -m py_compile or py -m py_compile succeeds.
- Required imports are present and valid.
- Important program logic has been checked without an endless input loop.
- Invalid user input is handled safely when the program is interactive.
- Every requested feature is present.
- The final response gives the exact path and a working command to run the file.
- Any limitation, skipped test, or unavailable tool is stated honestly.
