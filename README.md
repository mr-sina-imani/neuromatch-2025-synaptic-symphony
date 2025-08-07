# neuromatch-2025-synaptic-symphony
This repository contains code and presentation that our group created during Neuromatch Academy's compneuro course.

If you are not familiar with Neuromatch: The Neuromatch Academy is an international institution that holds courses on Computational Neuroscience, Deep Learning, and NeuroAI once a year.

### THE IBL EXPERIMENT AND DATASET 
In this project we utilized one of the public datasets published by the International Brain Laboratory. The data is available [here](https://www.internationalbrainlab.com/data) and is licensed under BY-CC. For an explanation of the dataset, the task involved, and some analyses, refer to [this paper](https://doi.org/10.7554/eLife.63711).

### LINK TO OUR NOTEBOOK AND PRESENTATION
You can find the notebook we worked on [here](https://colab.research.google.com/drive/10fgjWrCW-hWUpEcHlt8nVyPJouK-sb1m?usp=sharing) and the associated presentation for our work [here](https://docs.google.com/presentation/d/1cF6cvcIBYzhxBQ4SrBQXbUGgYc37KQOXBzkxTHgCQu0/edit?usp=sharing).

### EXPLANATION OF OUR WORK
We worked on top of an [existing notebook](https://colab.research.google.com/github/NeuromatchAcademy/course-content/blob/main/projects/neurons/IBL_BWM_Neuromatch_tutorial.ipynb) provided by Neuromatch. What we added can be found below the title **Our Group's Project**.
We investigated whether the mice's prior bias affected the neural activity of only a limited type of regions (like higher-order, cortical ones) or it was impactful on other areas as well.

#### BEHAVIORAL ANALYSIS 
We computed the overall accuracy of mice across different stimulus sides and contrasts, when the mice's prior was biased toward the left and the right. The accuracy curves strongly showcase the mice's ability in leveraging the prior to attain a higher performance. This is especially important in the case of zero-contrast trials, where the only cue available to the mice is their prior. 

#### SINGLE-NEURON ANALYSIS
We developed a special index to quantify the effect of prior on the activity of single neurons. For each region, we found neurons with a considerably high index, indicating that not only a specific region's neurons contribute to prior-related computations that take place in the brain.

#### REGION-BASED POPULATION ANALYSIS
We also computed an "average ensemble activity" of a number of regions in the vicinity of stimulus onset, when the mice's prior was biased toward the stimulus being on the right and when it was biased toward the left.
More specifically, we split the zero-contrast trials into two groups, based on the mice's prior bias in those trials (i.e., whether it was toward the left or the right). For each trial group, we then calculated the average firing rate of each neuron of a certain region, in a time window around the stimulus onset. 
This resulted in two many-dimensional trajectories of neural activity per region, each corresponding to one kind of prior (left or right).
We then reduced the dimensionality of those trajectories using PCA and plotted the results. It can be observed that the two trajectories for different regions are visually distinguishable, suggesting that the prior information is present across different areas of the brain.

