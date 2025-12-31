# AI Tutor

## Requirements

- python 3.10 or later

#### Install Python using MiniConda

1. Create a new environment using the following command:

in wsl python3 -m venv .venv

2. Activate the environment:
   source .venv/bin/activate

### Install the required packages

```bash
$ pip install -r requirements.txt
```

### Setup the environment variables

```bash
$ cp .env.example .env
```
### RUN THE APP

```bash
$ python main.py
```


Set your environment variables in the `.env` file. Like `OPENAI_API_KEY` value.
