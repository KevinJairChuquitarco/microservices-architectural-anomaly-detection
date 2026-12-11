# Microservices Architectural Anomaly Detection Using Supervised Machine Learning

## Project Overview

This project investigates the use of supervised Machine Learning (ML) models to identify architectural anomalies in microservices-based systems through software metrics.

The main objective is to evaluate and compare different classification algorithms to determine their ability to distinguish between normal architectural observations and different types of artificially generated anomalies.

The research follows an experimental and comparative approach. It focuses on analyzing architectural metrics, preparing the dataset, generating controlled anomaly categories, training classification models, and evaluating their performance using multiple statistical metrics.

An additional research objective is to analyze the potential contribution of architectural anomaly detection to the security quality attribute of microservices-based systems. However, the experiments do not directly identify real-world vulnerabilities or demonstrate the security of production systems.

## Research Objectives

The project has the following objectives:

- Analyze software architectural metrics that characterize microservices-based systems.
- Prepare and transform architectural data for supervised Machine Learning.
- Generate controlled synthetic anomaly categories to support classification experiments.
- Train and evaluate different supervised Machine Learning algorithms.
- Compare binary and multiclass classification performance.
- Analyze the potential relationship between architectural anomalies and software security.

## Dataset Description

### Data Source

The experiments use the **Microservice Metrics Dataset**, published by Yang et al. (2024) in the study:

> Yang et al. (2024). *A Feature Dataset of Microservices-Based Systems*. https://doi.org/10.1007/978-981-97-5760-2_6

The dataset contains architectural metrics collected from microservices-based systems and provides information that can be used to characterize their structural and dependency-related properties.

### Dataset Characteristics

| Characteristic | Description |
|---|---|
| Total observations | 1,181 |
| Number of systems | 57 |
| Distinct service names | 278 |
| System releases | 103 |
| Original architectural metrics | 21 |
| Derived features | 6 |
| Total features used | 27 |

The original dataset does not provide verified anomaly labels for each observation. Therefore, controlled synthetic anomalies were generated for the experimental classification scenarios.

### Architectural Metrics

The dataset includes 21 original architectural metrics:

| No. | Metric | Description |
|---:|---|---|
| 1 | `codeSize` | Code size |
| 2 | `entityNum` | Number of entities |
| 3 | `entityAttributeNum` | Number of entity attributes |
| 4 | `aveEntityAttribute` | Average number of attributes per entity |
| 5 | `controllerNum` | Number of controllers |
| 6 | `interfaceNum` | Number of interfaces |
| 7 | `abstractClassNum` | Number of abstract classes |
| 8 | `serviceClassNum` | Number of service classes |
| 9 | `dtoObjectNum` | Number of DTO objects |
| 10 | `APINum` | Number of APIs |
| 11 | `APIVersionNum` | Number of API versions |
| 12 | `maxParaNum` | Maximum number of parameters |
| 13 | `DBNum` | Number of databases |
| 14 | `serviceImplCallNum` | Number of service implementation calls |
| 15 | `maxServiceCall` | Maximum number of service calls |
| 16 | `serviceCallCate` | Service call categories |
| 17 | `serviceCallPer` | Service call proportion |
| 18 | `maxServiceCalled` | Maximum number of services called |
| 19 | `serviceCalledCate` | Categories of services called |
| 20 | `serviceCalledPer` | Proportion of services called |
| 21 | `microserviceNum` | Number of microservices |

### Derived Features

Six additional features were calculated to enrich the architectural representation of the dataset:

| Feature | Description |
|---|---|
| `api_density` | API density |
| `controller_density` | Controller density |
| `service_class_density` | Service class density |
| `entity_density` | Entity density |
| `database_density` | Database density |
| `call_density` | Service call density |

These derived features complement the original metrics by providing additional information about the distribution and relationships of architectural components.

## Synthetic Anomaly Categories

Since the original dataset does not contain verified anomaly labels, controlled synthetic categories were created to conduct supervised classification experiments.

The experimental dataset considers five categories:

| Category | Description |
|---|---|
| `Normal` | Original observations without synthetic perturbations. |
| `Magnitude` | Modifications in the magnitude of architectural metrics. |
| `Dependency` | Changes involving service dependencies and communication relationships. |
| `Structural` | Structural modifications affecting microservices and their components. |
| `Multivariate` | Simultaneous modifications across different architectural dimensions. |

These categories represent controlled experimental conditions. They should not be interpreted as verified architectural defects, actual security vulnerabilities, or anomalies observed in production environments.

## Data Preprocessing

The dataset was prepared through the following operations:

1. Conversion of relevant variables into numeric values.
2. Identification of missing and infinite values.
3. Missing-value imputation using the median.
4. Removal of zero-variance features.
5. Application of Yeo-Johnson transformations and RobustScaler for models sensitive to feature scales.
6. Use of imputation without scaling for tree-based models.

Preprocessing transformations were fitted using the training data and subsequently applied to the test data to prevent data leakage.

## Experimental Scenarios

Two classification scenarios were implemented.

### Binary Classification

The binary scenario groups observations into two classes:

- `Normal`
- `Anomaly`

The purpose is to evaluate whether the models can distinguish original observations from observations containing synthetic architectural perturbations.

### Multiclass Classification

The multiclass scenario considers five categories:

- `Normal`
- `Magnitude`
- `Dependency`
- `Structural`
- `Multivariate`

This scenario evaluates the ability of the models to distinguish between different types of controlled architectural anomalies.

## Machine Learning Models

Five supervised Machine Learning algorithms were evaluated:

| Algorithm | Description |
|---|---|
| Logistic Regression | A linear classification algorithm used as a baseline model. |
| Decision Tree | A tree-based algorithm that learns classification rules from feature values. |
| Random Forest | An ensemble learning algorithm based on multiple decision trees. |
| Support Vector Machine (SVM) | A classification algorithm that identifies decision boundaries between classes. |
| K-Nearest Neighbors (KNN) | An instance-based algorithm that classifies observations according to their nearest neighbors. |

All models were evaluated under the binary and multiclass classification scenarios.

## Evaluation Metrics

Model performance was assessed using the following metrics:

| Metric | Purpose |
|---|---|
| Accuracy | Measures the proportion of correctly classified observations. |
| Precision | Measures the proportion of positive predictions that are correct. |
| Recall | Measures the proportion of actual positive observations correctly identified. |
| F1-Score | Represents the harmonic mean of precision and recall. |
| Balanced Accuracy | Evaluates classification performance while accounting for class imbalance. |
| Matthews Correlation Coefficient (MCC) | Measures the quality of binary or multiclass classifications considering all confusion matrix categories. |

For multiclass classification, macro-averaged Precision, Recall, and F1-Score are used to evaluate performance across classes.

## Experimental Results

The experimental results show that model performance varies depending on the classification scenario and evaluation metric.

### Binary Classification

The Decision Tree achieved the most balanced overall performance, obtaining:

- Accuracy: 93.79%
- Precision: 68.42%
- Recall: 72.22%
- F1-Score: 70.27%
- Balanced Accuracy: 84.22%
- MCC: 66.83%

Random Forest achieved the highest accuracy (94.07%) and precision (100.00%), but its recall was 41.67%. This indicates that accuracy alone is not sufficient to assess anomaly classification performance.

### Multiclass Classification

The Decision Tree achieved the highest Macro-F1 (63.40%), while Logistic Regression obtained the highest Macro-Recall and Balanced Accuracy (72.77%).

Random Forest achieved the highest accuracy (92.94%), although its macro-averaged recall was 44.44%.

These results highlight the importance of considering multiple evaluation metrics, particularly when working with imbalanced datasets.

## Technologies

The experimental implementation uses the following technologies:

- **Python** – Main programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical computing.
- **Scikit-learn** – Machine Learning algorithms, preprocessing, and evaluation.

## Project Scope and Limitations

This project is an experimental study focused on the classification of controlled synthetic architectural anomalies using software metrics.

The following limitations must be considered:

- The original dataset does not contain verified anomaly labels.
- The anomaly categories were synthetically generated for experimental purposes.
- The classification results depend on the dataset, feature representation, anomaly-generation procedure, and experimental configuration.
- The experiments do not establish that the models can identify actual vulnerabilities in production microservices.
- The results should not be interpreted as a direct security assessment or proof of system security.

The findings provide an experimental basis for investigating how architectural metrics and supervised Machine Learning can contribute to the analysis of microservices-based systems.

## Future Work

Future research may explore:

- Evaluating the models using larger datasets and independently verified anomaly labels.
- Investigating additional architectural metrics and feature engineering techniques.
- Applying cross-validation and system-level data separation to strengthen experimental evaluation.
- Exploring explainable Machine Learning techniques to improve the interpretability of classification results.
- Integrating architectural anomaly analysis into DevSecOps workflows.
- Developing an application capable of scanning microservices-based systems to identify potential architectural weaknesses and security vulnerabilities, combining static and dynamic analysis with Machine Learning techniques.

## Citation

If you use the original dataset, please refer to its published source:

Yang et al. (2024). *A Feature Dataset of Microservices-Based Systems*. https://doi.org/10.1007/978-981-97-5760-2_6

## License

Specify the license under which this repository is distributed before reusing or redistributing its contents.
