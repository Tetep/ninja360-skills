# GMB Ninja360 Optimizer - Local Project

1. Folder created at: {DESKTOP_PATH}
2. Files included: SKILL.md, evals/evals.json, samples/media_metadata.csv, README.md
3. To package: compress the folder into GMB_Ninja360_Optimizer.zip
4. Use the zip to upload to Claude Skill Builder (Upload → select zip)
5. Run the test prompts from evals/evals.json inside the Skill Builder test runner.

Packaging and final steps:
- Compress the folder `{DESKTOP_PATH}` into `{DESKTOP_PATH}/GMB_Ninja360_Optimizer.zip`.
- Verify the zip contains the exact files and folder structure:
  - SKILL.md
  - evals/evals.json
  - samples/media_metadata.csv
  - README.md
- Create a short verification text file `{DESKTOP_PATH}/_verify.txt` listing the created files and their sizes in bytes.

Verification output (write to _verify.txt):
- One line per file: relative_path, size_in_bytes

Final instructions for the agent:
- If you have permission to write to the local filesystem, create the files exactly as specified and save them under `{DESKTOP_PATH}`.
- If you cannot write to the local filesystem, return the full contents of each file in a single JSON object with keys equal to the target file paths and values equal to the file contents, so I can copy them locally and create the files myself.
- After creating the files, print a short confirmation message listing the created files and the path where they were saved.

Do not perform any network uploads or send any files externally. Only create and save files locally to `{DESKTOP_PATH}` or return the file contents as JSON if local write is not permitted.
