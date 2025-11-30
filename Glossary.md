# Glossary

## Dose
In the context of radiation therapy, **dose** refers to the amount of radiation administered to a specific area of the body. It is crucial for balancing effective treatment while minimizing harm to healthy tissues.

## Deep Learning
**Deep learning** is a subset of **machine learning** that involves neural networks with many layers. These models can automatically learn to represent data by processing large amounts of labeled data and are particularly effective for complex tasks like image recognition, natural language processing, and medical data analysis.

## DVH (Dose-Volume Histogram)
A **Dose-Volume Histogram (DVH)** is a graphical representation used in radiation therapy to show the distribution of radiation dose within a target area and surrounding tissues. It helps clinicians assess the effectiveness of treatment plans by visualizing dose conformity and sparing healthy tissue.

## Epochs
In **machine learning** and **deep learning**, an **epoch** refers to one complete cycle through the entire training dataset. Each epoch updates the model’s weights to minimize error, and multiple epochs are required to train a model effectively.

## GPU (Graphics Processing Unit)
A **Graphics Processing Unit (GPU)** is a specialized hardware designed to accelerate the rendering of images and video. In the context of deep learning, GPUs are used to speed up the training of models, particularly those involving large datasets, as they can process many operations simultaneously, making them ideal for parallel computations.

## Hallucinations
In machine learning and particularly in language and vision models, **hallucinations** refer to instances where the model generates outputs that are incorrect, nonsensical, or not based on any real data. In the context of VLMs like LLaVA, hallucinations can significantly hinder the model’s performance, leading to unreliable predictions.

## LLaVA (Language-vision-Language Agents)
**LLaVA** is a type of **Vision-Language Model** that combines both visual understanding and natural language processing. This type of model attempts to leverage a multi-modal approach to improve contextual understanding. LLaVA was explored as part of our early attempts to incorporate vision and language, but its high level of hallucinations led us to explore other methods.

## OAR (Organ At Risk)
**Organ at Risk** (OAR) refers to a healthy organ or tissue that is sensitive to radiation and is located near the target treatment area (such as a tumor). Protecting OARs is critical during radiation therapy planning to minimize potential damage and side effects.

## PTV (Planning Target Volume)
**Planning Target Volume** (PTV) is a geometrical concept used in radiation therapy to ensure that the prescribed dose is actually delivered to the Clinical Target Volume (CTV), accounting for potential variations such as patient movement, organ motion, and setup uncertainties.

## State of the Art Techniques
**State of the art (SOTA) techniques** refer to the most advanced and highly effective methods currently available in a particular field. In machine learning and deep learning, SOTA techniques are the latest methods and algorithms that push the boundaries of what is possible, offering the highest performance on standard benchmarks.

## VLM (Vision-Language Models)
**Vision-Language Models (VLMs)** are a class of machine learning models designed to process both visual and textual information. These models can perform tasks such as image captioning, visual question answering, and even generating descriptions of images based on input text. They integrate information from both modalities to enhance performance on tasks that involve both image and text.

**WSI (Whole Slide Image):**  
Digital image of an entire microscope slide, typically very large (gigapixels).

**Plaque:**  
Biological deposit or lesion detected in tissue samples (context-dependent: atherosclerotic plaque, amyloid plaque, etc.).

**Segmentation:**  
Process of partitioning an image into regions of interest, typically using AI models.

**ROI (Region of Interest):**  
Specific area of an image selected for analysis or annotation.

**Mask:**  
Binary or grayscale image representing segmented regions (white = plaque, black = background).

**Labeling:**  
Manual annotation of regions with user-provided names/categories.

**ImageJ:**  
Open-source image processing program widely used in scientific research.


_This content was generated with the assistance of OpenAI’s ChatGPT (April 3, 2025). The information was verified using our derived knowledge from subject relevant literature; ChatGPT was used primarily to streamline the content and avoid overcrowding the text with citations._