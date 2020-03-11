# Installation

## Using conda

Optionally, create and activate a new environment.

```bash
conda create --clone base --name jupyter
conda activate jupyter
```

Install the `jupyter` package.

```bash
conda install -c anaconda jupyter
```

# Usage

## Minimal

Launch the dashboard.

```bash
jupyter notebook
```

## On a remote server

```
jupyter-notebook --no-browser --port=8989
```

Key options:

| Name | Description |
| ---- | ----------- |
| `--no-browser` | Don't open the notebook in a browser after startup. |
| `--port=<Int>` | The port the notebook server will listen on. |