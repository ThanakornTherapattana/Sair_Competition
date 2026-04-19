# Equational Theory Implication Solver

This project uses large language models to solve **equational implication problems over magmas**.

The notebook evaluates whether:

* **Equation 1 implies Equation 2**
* across **all magmas**

It uses:

* **Agent 1** → solves implication problems
* **Agent 2** → improves the solving prompt (cheatsheet optimization)

---

# Project Structure

```bash
project/
│── main.ipynb
│── cheatsheet.txt
│── README.md
│── normal_cache.pkl
│── hard1_cache.pkl
│── hard2_cache.pkl
│── hard3_cache.pkl
```

---

# Required Libraries

Install dependencies before running:

```bash
pip install openai python-dotenv datasets
```

Optional (recommended):

```bash
pip install notebook jupyter
```

---

# API Configuration

Create a `.env` file in the project folder:

```env
API_KEY=your_api_key_here
```

---

# API Provider Setup

Inside the notebook:

```python
client = OpenAI(
    api_key=os.environ.get("API_KEY"),
    base_url="https://api.deepseek.com"
)
```

If using another provider, change:

```python
base_url=
```

Examples:

## OpenAI official

```python
base_url="https://api.openai.com/v1"
```

## DeepSeek

```python
base_url="https://api.deepseek.com"
```

---

# Dataset Loading

The notebook automatically downloads:

`SAIRfoundation/equational-theories-selected-problems`

from Hugging Face.

First run:

* downloads dataset
* saves local cache as `.pkl`

Later runs:

* loads cache directly for faster execution ⚡

---

# Cheatsheet File

`cheatsheet.txt` contains solving heuristics used by Agent 1.

It is loaded automatically:

```python
with open('cheatsheet.txt', 'r', encoding='utf-8') as f:
    cheatsheet = f.read()
```

You can manually edit this file to test different prompting strategies.

---

# How the Program Works

## Agent 1

Agent 1 receives:

* equation1
* equation2
* cheatsheet

and outputs:

```text
VERDICT: TRUE/FALSE
REASONING: ...
PROOF: ...
COUNTEREXAMPLE: ...
```

---

## Agent 2

Agent 2 analyzes previous failures and rewrites the cheatsheet.

It uses:

* previous logs
* previous answers
* current cheatsheet

to generate improved prompt instructions.

---

# Running the Notebook

Run cells in order.

Main solving loop:

```python
for loop in range(itteration):
```

This will:

* randomly choose a dataset
* solve a problem
* compare prediction with expected answer
* save logs

---

# Changing Iteration Count

Edit:

```python
itteration = 10
```

Example:

```python
itteration = 100
```

More iterations = better evaluation but slower runtime.

---

# Output Logs

Each run stores:

* equation pair
* output
* expected answer
* result
* full model response

Logs are stored in:

```python
log_list
```

---

# Updating Cheatsheet Automatically

After enough logs:

```python
cheatsheet = cheatsheet_generator(a2_prompt)
```

This overwrites:

```bash
cheatsheet.txt
```

with improved prompt instructions.

---

# Supported Models

Current notebook uses:

## Agent 1

```python
model="deepseek-chat"
```

## Agent 2

```python
model="deepseek-reasoner"
```

You may replace with other compatible chat models.

---

# Important Notes

* First dataset download may take time
* API cost depends on iteration count
* Cached datasets reduce repeated loading time
* Prompt quality strongly affects accuracy

---

# Recommended Workflow

1. Run baseline notebook
2. Collect logs
3. Generate improved cheatsheet
4. Re-run evaluation
5. Compare accuracy 📈

---

# Troubleshooting

## Missing API key

Check:

```python
print(os.environ.get("API_KEY"))
```

---

## Dataset loading error

Delete cache files and rerun:

```bash
*_cache.pkl
```

---

## Wrong verdict extraction

Ensure model output starts exactly with:

```text
VERDICT:
```

---

# Future Improvements

* Async batch solving
* Multi-agent voting
* Parallel API calls
* Automatic benchmark reporting

---
