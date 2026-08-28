# Pet Image Classification Using CNN Models

This project uses pretrained Convolutional Neural Network (CNN) models to classify images of pets and other objects. The program identifies whether an image contains a dog and, for dog images, attempts to identify the dog's breed.

The project was completed as part of the Udacity **AI Programming with Python** project.

## Project Objectives

The project has two main objectives:

1. Identify which images contain dogs and which do not.
2. Classify the breed of dogs in the images.

## CNN Models

Three pretrained CNN architectures were tested:

* ResNet
* AlexNet
* VGG

The program allows the model architecture, image directory, and dog name file to be provided through command-line arguments.

Example:

```bash
python check_images.py --dir pet_images/ --arch vgg --dogfile dognames.txt
```

## Project Structure

```text
.
├── adjust_results4_isadog.py
├── calculates_results_stats.py
├── check_images.py
├── check_images.txt
├── classify_images.py
├── classifier.py
├── dognames.txt
├── get_input_args.py
├── get_pet_labels.py
├── print_results.py
├── run_models_batch.sh
├── run_models_batch_uploaded.sh
├── test_classifier.py
├── pet_images/
└── uploaded_images/
```

## Results

The program was tested using 40 pet images with all three CNN architectures.

| CNN Model Architecture | Not-a-Dog Correct | Dogs Correct | Breeds Correct | Match Labels |
| ---------------------- | ----------------: | -----------: | -------------: | -----------: |
| ResNet                 |             90.0% |       100.0% |          90.0% |        82.5% |
| AlexNet                |            100.0% |       100.0% |          80.0% |        75.0% |
| VGG                    |            100.0% |       100.0% |          93.3% |        87.5% |

### Best Model

VGG achieved the best overall performance.

It correctly identified:

* 100.0% of dog images as dogs
* 100.0% of non-dog images as non-dogs
* 93.3% of dog breeds

VGG also achieved the highest matching-label accuracy at 87.5%.

Based on these results, **VGG was the best-performing CNN architecture for this project**.

## Uploaded Image Test

The program was also tested on four uploaded images:

* `Dog_01.jpg`
* `Dog_02.jpg`
* `Cat_01.jpg`
* `Car_01.jpg`

All three CNN architectures classified both dog images as `golden retriever` and correctly classified the cat and car as non-dogs.

The horizontal flip from `Dog_01.jpg` to `Dog_02.jpg` did not change the predicted breed for any of the three models.

## Running the Project

To run the program with a specific model:

```bash
python check_images.py --dir pet_images/ --arch vgg --dogfile dognames.txt
```

Supported CNN architectures:

```text
resnet
alexnet
vgg
```

To run all three models on the provided pet image dataset:

```bash
sh run_models_batch.sh
```

To run all three models on the uploaded images:

```bash
sh run_models_batch_uploaded.sh
```

## Technologies Used

* Python
* PyTorch
* Torchvision
* Argparse
* Pretrained CNN models
* Git and GitHub

## Author

**Ahmad Habil bin Ahmad Zubir**

Student project completed as part of the Udacity AI Programming with Python program.
