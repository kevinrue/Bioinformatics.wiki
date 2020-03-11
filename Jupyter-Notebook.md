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

On the remote server, launch the dashboard.

```
jupyter-notebook --no-browser --port=8888
```

Key options:

| Name | Description |
| ---- | ----------- |
| `--no-browser` | Don't open the notebook in a browser after startup. |
| `--port=<Int>` | The port the notebook server will listen on. |

From your local machine, open another SSH session on the remote server, that forward the port that the jupyter notebook listens on.
For instance, configure your `~/.ssh/config`.

```
Host *
     LocalForward 8989 localhost:8888
```
