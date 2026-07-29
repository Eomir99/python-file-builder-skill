# Python File Builder skill for Odysseus

This skill is designed for smaller local models such as Qwen 3.5 9B. It gives the model a strict workflow for creating real Python files instead of only displaying code.

## Files

- `SKILL.md` — the skill imported by Odysseus
- `TEST_PROMPT.md` — a simple prompt for testing the skill

## Recommended setup

The Odysseus agent must have permission to use file-writing and shell or Python execution tools. A skill can guide the model, but it cannot create files if the selected chat or agent has no file tools.

## Import

1. Upload the `python-file-builder` folder to a GitHub repository.
2. In Odysseus, open Brain and use the skill import option.
3. Paste the GitHub URL for the folder or its `SKILL.md`.
4. Make sure the skill is published or enabled.
5. Start a tool-enabled agent chat with Qwen 3.5 9B.
6. Explicitly select or mention `python-file-builder` for the first test.

## Expected behavior

Qwen should:

1. Create the requested project folder and `.py` file.
2. Write complete code into the file.
3. Run a Python syntax check.
4. Correct any errors.
5. Tell you the file path and command to run it.

If Qwen only prints code, verify that the chat is in Agent mode and that file-write and shell/Python tools are enabled.
