# Reflecting-Machine
A machine that reflects on meanings of texts.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Does it make sense, machine?" \
  | uvx reflecting-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install reflecting-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
reflecting-machine -a multilogue.txt
```
Or:
```bash
reflecting-machine multilogue.txt > response.txt
```
Or:
```bash
reflecting-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import reflecting_machine
```
