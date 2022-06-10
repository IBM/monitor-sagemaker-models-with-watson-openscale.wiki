Welcome to the pandemic-management-system-on-AWS wiki!

# Short Title

Build models on SageMaker & generate scoring endpoints on Cloud Pak for Data

# Long Title

Build machine learning models on SageMaker, Run them in Cloud Pak for Data to generate SageMaker endpoints which are monitored by Watson Open Scale

# Author

[Sharath Kumar RK](https://developer.ibm.com/profiles/sharrkum)

# URLs

### Github repo

https://github.com/IBM/monitor-sagemaker-models-with-watson-openscale

# DEMO

[![](http://img.youtube.com/vi/1PEh5TLr7m0/0.jpg)](https://youtu.be/1PEh5TLr7m0)

# Summary

In this Code Pattern, we will demonstrate how to build predictive models in SageMaker and port the notebooks into IBM Cloud Pak for Data. We will run the SageMaker notebooks in Watson Studio canvas and generate predictions.

# Description

This Code Pattern covers how to do data processing, analysis, feature engineering, and generate datasets using code-based approaches that are ready to be ingested for Machine Learning. We ingest the processed data & build multiple models in SageMaker covering two use-cases and move those models into IBM Cloud Pak for Data to generate predictions, and deployments & set up the monitoring of scoring endpoints. This will be beneficial for Data Scientists, Developers, ML Engineers & more to see the end-to-end process of building, deploying & monitoring AI-based models across different cloud platforms. 

The intent of this workshop is to educate users about the features of IBM Cloud Pak for Data running on AWS.

After completing this Code Pattern, you will understand how to :

* Pre-process & analysis of data
* Merge data to create consolidated files
* Generate use-cases from the consolidated files for building predictive models
* Build multiple predictive models using SageMaker and generate predictions
* Download the models from SageMaker and Import them into Watson Studio
* Run the notebooks in Watson Studio and generate predictions
* Write the predicted results to an S3 bucket
* Monitor SageMaker models in Watson Open Scale

## Architecture Diagram

![](https://github.com/IBM/pandemic-management-system-on-AWS/blob/main/images/arch-flow.png)

### Flow

1. Upload raw data from source to S3 bucket
2. Pre-process & analyze the data 
3. Merge the data files to create a consolidated date
4. Ingest the data from S3 bucket into SageMaker
5. Build multiple predictive models in SageMaker
6. Download the SageMaker models and import them into Watson Studio
7. Run the models in Watson Studio 
8. Write the results back to the S3 bucket
9. Generate visualizations using the embedded dashboard

# Instructions

Find the detailed steps in the [README](https://github.com/IBM/pandemic-management-system-on-AWS/blob/main/README.md) file.

1. Upload the raw data into S3 Buckets
2. Build multiple notebooks in SageMaker
3. Create projects in Watson Studio
4. Download the SageMaker notebooks and import them into IBM Watson Studio
5. Upload the SageMaker notebooks into the Watson Studio project
6. Run the notebooks in Watson Studio to generate predictions and endpoints
7. Setup Watson Open Scale for monitoring SageMaker endpoints
8. Monitor SageMaker endpoints using Watson Open Scale

# Components and services

* [IBM Cloud Pak for Data](https://www.ibm.com/in-en/products/cloud-pak-for-data): Predict outcomes faster using a platform built with data fabric architecture. Collect, organize and analyze data, no matter where it resides.

* [Amazon SageMaker](https://aws.amazon.com/sagemaker/): Build, train, and deploy machine learning (ML) models for any use case with fully managed infrastructure, tools, and workflows. 

* [Amazon S3](https://aws.amazon.com/s3/): Amazon Simple Storage Service (Amazon S3) is an object storage service offering industry-leading scalability, data availability, security, and performance.

* [IBM Watson Studio](https://www.ibm.com/cloud/watson-studio): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

* [IBM Watson Open Scale](https://www.ibm.com/docs/en/cloud-paks/cp-data/4.0?topic=services-watson-openscale): Use IBM Watson OpenScale to analyze your AI with trust and transparency and understand how your AI models make decisions. Detect and mitigate bias and drift.

## Featured technologies

* [Artificial Intelligence](https://developer.ibm.com/technologies/artificial-intelligence/): Any system which can mimic cognitive functions that humans associate with the human mind, such as learning and problem-solving.
* [Data Science](https://developer.ibm.com/code/technologies/data-science/): Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.
* [Analytics](https://developer.ibm.com/code/technologies/analytics/): Analytics delivers the value of data for the enterprise.
* [Python](https://www.python.org/): Python is a programming language that lets you work more quickly and integrate your systems more effectively.