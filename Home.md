Below is comprehensive documentation for all current features of the script, including how to use them, what each mode does, and what options are available.

---

## Table of Contents

1. Overview
2. Input Source Types
3. Modes of Operation
4. Replacing / Inverting / Matching
5. File Extension Filtering
6. Multiline String Input
7. Regex Requirements and Error Handling
8. Automatic Text Widget Resizing
9. Permissions and Exceptions
10. Summary of Main Functions

---

## 1. Overview

This script provides a Tkinter-based GUI tool for performing various regex operations on:

- A **directory** of files,  
- A **single file**, or  
- A **multiline string** (in a text box).  

### Key Features

1. **Flexible Input Source** – Choose between directory, single file, or a direct multiline string.  
2. **Regex Operations** – Match, invert match, or replace text.  
3. **File Extension Filter** – Restrict file processing to specific extensions when using directory mode.  
4. **Multi-encoding Support** – Tries common encodings (UTF-8, UTF-16, CP1252, ISO-8859-1) to read files.  
5. **Automatic Warnings** – Prompts before modifying files on disk.  
6. **Robust Error Handling** – Informs users when encountering unreadable files, invalid regex patterns, permission errors, etc.

---

## 2. Input Source Types

Upon launching the GUI, you will see three radio buttons under “**Input Source**.”  

1. **Directory**  
   - Processes **all files** in the selected directory (optionally filtered by file extension).  
   - A “Browse” button allows selecting the directory.  
   - If “File Extension Filter” is specified (e.g., `.txt`), only those files matching the extension will be processed.

2. **Single File**  
   - Processes exactly **one file**.  
   - A “Browse” button opens a file chooser dialog.

3. **Multiline String**  
   - Displays a text box into which you can **paste** or **type** your text.  
   - No files are read or written; all operations happen **in memory** on that text.  

### Switching Input Sources
When you select a different input source, the UI dynamically updates to show or hide the relevant controls (e.g., the extension filter appears only for “Directory,” the multiline text box appears only for “Multiline String,” etc.).

---

## 3. Modes of Operation

Below the “Regex pattern” input, you will find three radio buttons for the **Mode**:

1. **Just Match**  
   - Finds all occurrences of the regex within the file/string, logs them, and makes **no modifications** to the text.  
   - The “Replacement pattern” field is disabled in this mode.

2. **Invert Match**  
   - Everything that **does not match** the regex is treated as “the match,” while actual regex matches remain untouched.  
   - If a replacement pattern is provided, the script **replaces** the non-matching segments with it; if left blank, those non-matching segments are removed (resulting in only the original matched text left over).

3. **Replace**  
   - Standard mode where the **matched** text (according to your regex) is replaced by the user-supplied “Replacement pattern.”  
   - If you leave the replacement field empty, matches are simply removed.

---

## 4. Replacing / Inverting / Matching

### Matching
- In “**Just Match**” mode, the script:
  - Logs **where** matches are found (for files, logs their paths; for strings, displays the matched text fragments).
  - Does **not** alter the file or string contents.

### Inverting
- In “**Invert Match**” mode, the script:
  - Splits the text by the regex pattern.
  - Leaves the **matched segments** unchanged.
  - Removes or replaces the **non-matched** segments according to the “Replacement pattern.”  

### Replacing
- In “**Replace**” mode, the script:
  - Uses `re.sub()` to replace any text that **matches** the regex with the given replacement string (or removes it if blank).

---

## 5. File Extension Filtering

**(Applies only if you’ve chosen “Directory” as your input source.)**

- A field labeled “File Extension Filter (optional)” lets you specify an extension, such as `txt` or `.txt`.  
- Internally, if you type just `txt`, the script will automatically prepend a dot (`.txt`).  
- If this filter is provided:
  - **Only** files ending with that extension (case-insensitive) will be processed.  
  - If left blank, **all files** will be processed.

---

## 6. Multiline String Input

When “**Multiline String**” is selected:

- The “Path” and “Extension Filter” inputs are hidden.  
- Instead, a **Text** widget is displayed.  
- You can **type** or **paste** multiple lines of text in that widget.

### Processing Behavior
- No files are **read** or **written**.  
- In “match,” the script logs found matches.  
- In “invert” or “replace,” the script logs the **updated** text (if it changes).  
- This is an entirely in-memory operation.

---

## 7. Regex Requirements and Error Handling

- The “Regex pattern” field cannot be empty.  
- The script compiles the pattern with `re.compile(...)`.  
- If compilation fails (e.g., invalid syntax), the GUI logs an **error** message instead of proceeding.  
- During the operation, if the regex usage fails (e.g., `re.error`), the file or input text is skipped, and a **warning** is logged.

### Examples of Invalid Patterns:
- Unbalanced brackets: `[(abc`  
- Unescaped special characters: `(?<mygroup>abc`  

In such cases, the script will not crash but will skip processing the affected text/file and log the error.

---

## 8. Automatic Text Widget Resizing

When using “Multiline String”:

- The text widget starts with a **height of 1** (single line).  
- As you type or paste content, it **dynamically resizes** up to a maximum of 20 lines (by default).  
- This ensures it remains comfortably visible without overtaking the entire window.

---

## 9. Permissions and Exceptions

- The script attempts to open files with various encodings (`utf-8`, `utf-16`, etc.).  
- If a file **cannot** be opened with any of those encodings, it is **skipped**.  
- If the script **cannot write** to a file due to permissions or other I/O errors, it logs a message and continues to the next file.  
- All major operations are wrapped in `try/except` blocks to prevent the application from crashing unexpectedly.

### Common Skips or Error Scenarios

1. **Unreadable files**:  
   - The file is not in any of the supported encodings.  
   - The user does not have permission to read the file.

2. **Write permissions**:  
   - If a file cannot be opened for writing, the operation is skipped, and the script logs it.

3. **Invalid directory** or **file path**:  
   - If the user chooses an invalid path or none at all, the script warns or shows an error message.

---

## 10. Summary of Main Functions

1. **`try_open_text_file(filepath)`**  
   - Attempts reading a file using multiple encodings.  
   - Returns `(content, encoding)` if successful or `(None, None)` otherwise.

2. **`regex_replace_and_store(content, compiled_pattern, mode, replace_pattern)`**  
   - Performs the core logic of:
     - Finding matches (in “match” mode),  
     - Inverting matches (in “invert” mode), or  
     - Replacing matches (in “replace” mode).

3. **`process_files(file_paths, match_pattern, mode, replace_pattern, output_widget)`**  
   - Handles **file-based** operations:  
     - Compiles the regex, iterates through file paths, reads each file, applies the regex logic, writes changes if needed, and logs output to the GUI.

4. **`process_multiline_string(text_input, match_pattern, mode, replace_pattern, output_widget)`**  
   - Same logic as `process_files` but for an **in-memory** string.  
   - Logs matches or the updated string to the GUI.

5. **`gather_file_paths(input_type, path, extension_filter)`**  
   - Collects all files in a directory if `input_type == 'directory'`, optionally filtering by extension.  
   - For a single file, returns just `[path]`.  
   - If an error occurs or path is invalid, returns `[]`.

---

### Final Notes

- The **script** is designed to be easy to use, with minimal advanced knowledge of Python or regex required—though basic knowledge of regex syntax is assumed.  
- For advanced usage (like capturing groups, lookaheads, etc.), simply place your **valid regex** in the “Regex pattern” field.  
- **Always** ensure you have backups or version control if you plan to do large-scale modifications in “Invert” or “Replace” mode, as changes can be permanent.  

Enjoy exploring your text files and data with these powerful regex operations!