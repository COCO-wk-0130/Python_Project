# Python Coursework and Experiments

This is an archive of independent Python assignments and experiments, not a single package. Start in the folder that matches what you want to run.

| Folder | Contents |
| --- | --- |
| [Computer graphics](Com_graph/) | Color transfer, image-processing, and ranking exercises |
| [Advanced computer graphics](Advanced_Com_graph/) | Further color-transfer and image-processing assignments, plus numeric conversion exercises |
| [Neural network implementations](Neural_Network_Implement/) | Notebook experiments, including an XOR example |
| [Pattern recognition](Pattern%20Recognition/) | Classification and preprocessing exercises |

## Run an assignment

```shell
python -m venv .venv
# Activate .venv for your shell, then:
python -m pip install -r requirements.txt
```

In PowerShell, activate with `.\.venv\Scripts\Activate.ps1`; on macOS or Linux, use `source .venv/bin/activate`.

Open a Python file or notebook from its assignment directory so relative paths resolve correctly. Check the assignment’s own notes and input paths first: some expect bundled images or datasets and ask for input in the terminal. For notebooks, install Jupyter separately with `python -m pip install notebook`, then run `python -m notebook` in the assignment directory. The dependency file lists third-party imports found in the current source; versions are not pinned because the original environments weren’t recorded. Some files are incomplete.
