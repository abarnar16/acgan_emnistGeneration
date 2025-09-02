
### Project Context

The goal of this project is to use deep generative models to produce realistic handwritten letters. This is particularly useful for **data augmentation** in situations with limited or imbalanced handwritten datasets. The project explores several GAN architectures to find the most suitable model for this task.

---

### Dataset: EMNIST Letters

The project uses the EMNIST Letters dataset, which consists of **28x28 grayscale images** of handwritten uppercase English letters (A–Z). The dataset presents several challenges:
* Visual similarity between certain letters (e.g., 'O' vs 'Q', 'I' vs 'L').
* High variation in writing styles among samples.
* The need for class-specific generation, rather than random outputs.

---

### Methodology: Auxiliary Classifier GAN (ACGAN)

Generative Adversarial Networks (GANs) were chosen because they can synthesize **entirely new, realistic samples**, unlike basic augmentation techniques. The project specifically uses an **Auxiliary Classifier GAN (ACGAN)**, which is an enhanced version of the Conditional GAN (CGAN).

* **ACGAN** improves on CGAN by requiring the discriminator to not only distinguish between real and fake images but also to predict the class label of the generated image.
* This approach improves both the **realism and the label accuracy** of the generated images.

---

### Data Preprocessing and Feature Engineering

To ensure the best model performance, the raw dataset underwent several preprocessing steps:
* **Rotation**: Images were rotated 90 degrees clockwise and horizontally flipped to ensure the correct orientation.
* **Duplicate Removal**: 9,456 duplicate images, comprising 14.6% of the dataset, were removed to prevent model overfitting.
* **Invalid Class Removal**: Placeholder classes (-1, -2) were removed, leaving only the 26 meaningful alphabet classes for training.
* **Normalization**: Pixel values were scaled to the range [-1, 1] for stable model training.

---

### Results & Conclusion

The trained ACGAN model effectively learned the EMNIST data distribution, generating realistic and class-consistent outputs. The model was also able to maintain **stable training over 30,000 epochs** without mode collapse, demonstrating its robustness.

* **Easier Classes to Generate**: Letters with simple, distinct shapes like 'A', 'L', and 'T' were easier for the model to learn and generate.
* **Harder Classes to Generate**: Letters that are visually similar (e.g., 'O' vs 'Q') or have high variation in handwriting styles (e.g., 'X' and 'G') were more challenging, sometimes resulting in blurrier or less consistent outputs.

The findings confirm that the ACGAN is a suitable architecture for generating class-conditional handwritten letters and can serve as a valuable tool for data augmentation.
