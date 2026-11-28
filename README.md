# nhl-stenden-admission-assignment
jupitor notebook python bug fixing excersice for stenden 

# NHL Stenden — Admission Programming Exercises

Completed debugging exercises for admission to the Master Computer Vision & Data Science at NHL Stenden.

## Applicant

Muhammad Ahsan Awan

## Notebook

[Open the completed notebook](debugging-solved.ipynb)

The notebook contains four exercises:

1. Correcting fruit lookup using an ordered collection.
2. Correcting coordinate swapping in a NumPy array.
3. Converting CSV values to numbers for plotting.
4. Correcting GAN batch-size handling and preview timing.

Each exercise includes an explanation of the problem and its correction.

## Saved outputs

The notebook includes executed outputs, including the final GAN results after 100 epochs on the full MNIST training dataset.

## Running the notebook

Use Python 3.12 with JupyterLab and the required packages:

    python -m pip install jupyterlab numpy matplotlib torch torchvision pillow
    python -m jupyterlab

Open debugging-solved.ipynb and run the cells from top to bottom.

The final cell runs a short batch-size check followed by full GAN training. Full training can take considerable time on a CPU.
