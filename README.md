# Interactive slides in Google Colab

The 66 interactive statistics slides from [Interactive slides for statistics](https://www.yatawara.com/coursebooks/interactive-slides/) can run inside Google Colab notebooks, in three ways.

Every one of the 66 slides also has its own notebook: click **Open in Colab** on the slide's page in the book, or see [Use the slides in Google Colab](https://www.yatawara.com/coursebooks/interactive-slides/colab.html).

| Notebook | What it does | Open |
| --- | --- | --- |
| 1. Show ready-made slides | One line of Python puts any of the 66 slides, working, in a cell | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anjana-yatawara/interactive-slides-colab/blob/main/notebooks/1-show-ready-made-slides.ipynb) |
| 2. Run a slide's code in a cell | Three slides rewritten as plain HTML and JavaScript, pasted under `%%html` | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anjana-yatawara/interactive-slides-colab/blob/main/notebooks/2-run-slide-code-in-a-cell.ipynb) |
| 3. Python sliders | The same ideas with `ipywidgets` and Colab forms, for students who edit Python | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anjana-yatawara/interactive-slides-colab/blob/main/notebooks/3-python-sliders.ipynb) |
| 4. The same in R | Notebooks 1 and 2 in Colab's R runtime | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anjana-yatawara/interactive-slides-colab/blob/main/notebooks/4-same-in-r.ipynb) |

## Which way to choose

- **To show a slide in a lesson,** use notebook 1. Nothing to install, and every slider responds instantly.
- **To change a slide,** use notebook 2. The code is plain JavaScript that also runs in Jupyter, VS Code, an LMS page or a standalone `.html` file ([widgets](widgets)).
- **When students should edit the code,** use notebook 3. It needs a connected runtime, and each slider move waits for Python.

To present, open a notebook and choose **View > Start slideshow from beginning**: each cell becomes a slide, and code cells still run.
