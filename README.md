
# Python Machine Learning

A practical introduction to Machine Learning using Python. This repository contains code examples and learning resources based on Sebastian Raschka's *Python Machine Learning (1st Edition)*.

The project introduces fundamental machine learning concepts and demonstrates how to implement algorithms using Python and popular scientific computing libraries.

## About the Project

Machine Learning enables computers to learn patterns from data and make predictions without being explicitly programmed for every task.

This repository covers:
- Fundamentals of Machine Learning
- Classification and Regression
- Data Preprocessing
- Model Evaluation
- Feature Selection and Dimensionality Reduction
- Ensemble Learning
- Neural Networks
- Clustering
- Sentiment Analysis

**Note:** This repository contains examples from the first edition of the book, published in September 2015. For the second edition, visit the [Second Edition Repository](https://github.com/rasbt/python-machine-learning-book-2nd-edition).

## Technologies Used

- Python
- NumPy
- SciPy
- Pandas
- Matplotlib
- Scikit-learn
- Theano
- Jupyter Notebook

## Repository Structure

```text
python-machine-learning-book/
│
├── code/
│   ├── ch01/
│   ├── ch02/
│   ├── ch03/
│   ├── ch04/
│   ├── ch05/
│   ├── ch06/
│   ├── ch07/
│   ├── ch08/
│   ├── ch09/
│   ├── ch10/
│   ├── ch11/
│   ├── ch12/
│   ├── ch13/
│   └── bonus/
│
├── docs/
├── faq/
├── images/
│
├── .gitignore
├── LICENSE.txt
└── README.md
```

## Table of Contents

| Chapter | Topic |
|---|---|
| 01 | Introduction to Machine Learning |
| 02 | Training Machine Learning Algorithms for Classification |
| 03 | Machine Learning Classifiers Using Scikit-learn |
| 04 | Data Preprocessing |
| 05 | Dimensionality Reduction |
| 06 | Model Evaluation and Hyperparameter Optimization |
| 07 | Ensemble Learning |
| 08 | Sentiment Analysis |
| 09 | Machine Learning Web Applications |
| 10 | Regression Analysis |
| 11 | Clustering Analysis |
| 12 | Artificial Neural Networks for Image Recognition |
| 13 | Parallel Neural Network Training Using Theano |

## Chapter-wise Code Notebooks

Explore the Jupyter Notebook examples below.

1. [Chapter 1 – Machine Learning Basics](code/ch01/ch01.ipynb)
2. [Chapter 2 – Classification Algorithms](code/ch02/ch02.ipynb)
3. [Chapter 3 – Scikit-learn Classifiers](code/ch03/ch03.ipynb)
4. [Chapter 4 – Data Preprocessing](code/ch04/ch04.ipynb)
5. [Chapter 5 – Dimensionality Reduction](code/ch05/ch05.ipynb)
6. [Chapter 6 – Model Evaluation](code/ch06/ch06.ipynb)
7. [Chapter 7 – Ensemble Learning](code/ch07/ch07.ipynb)
8. [Chapter 8 – Sentiment Analysis](code/ch08/ch08.ipynb)
9. [Chapter 9 – Web Applications](code/ch09/ch09.ipynb)
10. [Chapter 10 – Regression Analysis](code/ch10/ch10.ipynb)
11. [Chapter 11 – Clustering](code/ch11/ch11.ipynb)
12. [Chapter 12 – Neural Networks](code/ch12/ch12.ipynb)
13. [Chapter 13 – Parallel Neural Network Training](code/ch13/ch13.ipynb)

## Installation and Setup

### 1. Install Python

Download and install Python from:

https://www.python.org/

### 2. Clone the Repository

```bash
git clone https://github.com/rasbt/python-machine-learning-book.git
```

### 3. Navigate to the Project Directory

```bash
cd python-machine-learning-book
```

### 4. Install Required Libraries

```bash
pip install numpy scipy pandas matplotlib scikit-learn jupyter
```

Some examples from the original book use older library versions and Theano. Modern Python environments may require compatibility adjustments.

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the required chapter notebook to explore the examples.

## Bonus Notebooks

Additional examples available in the repository include:

- Logistic Regression Implementation
- Pipeline and Grid Search
- Nested Cross-Validation
- Flask Web Application
- MNIST Handwritten Digit Recognition
- Scikit-learn Model Persistence Using JSON
- Multinomial Logistic Regression (Softmax Regression)

## Learning Resources

- [Algebra Basics](https://sebastianraschka.com/pdf/books/dlb/appendix_b_algebra.pdf)
- [Calculus and Differentiation Primer](https://sebastianraschka.com/pdf/books/dlb/appendix_d_calculus.pdf)
- [Introduction to NumPy](https://sebastianraschka.com/pdf/books/dlb/appendix_f_numpy-intro.pdf)
- [Machine Learning Slides](https://github.com/dmitriydligach/PyMLSlides)
- [Machine Learning FAQ](faq/)

## Equation Reference

Mathematical equations used throughout the book are available here:

[Equation Reference PDF](docs/equations/pymle-equations.pdf)

## Learning Outcomes

After exploring this repository, learners should be able to:

- Understand the fundamentals of Machine Learning.
- Implement basic classification and regression algorithms.
- Prepare and preprocess datasets.
- Train and evaluate machine learning models.
- Apply dimensionality reduction techniques.
- Understand ensemble learning methods.
- Perform clustering and unsupervised learning.
- Build basic neural network models.
- Apply machine learning techniques to practical problems.

## Important Note

These notebooks provide code examples accompanying the book. Some examples may require the original book's mathematical explanations and descriptive content for a complete understanding.

The repository represents an older edition, so certain code examples may need modifications to work with current Python libraries.

## Book Information

**Title:** Python Machine Learning  
**Author:** Sebastian Raschka  
**Publisher:** Packt Publishing  
**Edition:** First Edition  
**Publication Date:** September 23, 2015  
**ISBN-13:** 978-1783555130

## Citation

If you use this book or its code examples in academic work, please cite the original publication:

```bibtex
@Book{raschka2015python,
  author = {Raschka, Sebastian},
  title = {Python Machine Learning},
  publisher = {Packt Publishing},
  year = {2015},
  address = {Birmingham, UK},
  isbn = {1783555130}
}
```

## Author and Contact

**Sebastian Raschka**

- [GitHub](https://github.com/rasbt)
- [Personal Website](https://sebastianraschka.com/)
- [Google Groups Discussion Board](https://groups.google.com/forum/#!forum/python-machine-learning-reader-discussion-board)

## License

Please refer to the repository's [LICENSE.txt](LICENSE.txt) file for licensing information.

---

**Happy Learning and Happy Coding!**
