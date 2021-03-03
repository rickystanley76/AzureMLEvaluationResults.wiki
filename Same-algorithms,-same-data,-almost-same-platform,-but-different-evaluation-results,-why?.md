I have been using Azure ML Studio classic for a long time and recently started using the Azure ML Studio designer from the Azure Portal machine learning services. In this document, I would like to show there are some significant differences in results using both mentioned platforms using the same data, algorithm, and the same process. 

What I have used, I have used one CSV file having 12 columns and 3491 rows, one of the columns is our target column. So we have 11 independent columns, all the rows having numeric data. We need to apply the regression algorithm to make the model. 

we have used **Boosted decision trees** with the following parameters:

![Boosted decision trees parameters used](http://cruzetechs.eu/wp-content/uploads/2021/03/BDT_parameters.png)

## Azure ML Studio(Classic)

Microsoft has released the drag and drop machine learning builder in 2015. Since then many organizations used it to do machine learning modeling building and use the model as web services. I have used it myself in different organizations professionally. We have created a model with the experiment  as follows:

![Azure ML Studio Classic experiment]( http://cruzetechs.eu/wp-content/uploads/2021/03/AzureML_studio_Classic.png)


### And it gives us the following results: 

![Evaluation results of the ML Studio Classic](http://cruzetechs.eu/wp-content/uploads/2021/03/AzureML_studio_Classic_evaluation_results.png)


## Azure ML Studio (Designer)

According to Microsoft "Azure Machine Learning is a separate and modernized service that delivers a complete data science platform". which can be accessed using Azure portal and it very nice, flexible, modern, scalable, modular pipelines to automate workflow and also capable of doing AutoML.
Here is the designer pipeline for our model development:

![Azure ML Studio designer experiment](http://cruzetechs.eu/wp-content/uploads/2021/03/AzureML_studio.png)

And the evaluation result of the experiment: 

![Evaluation result of the Designer Studui](http://cruzetechs.eu/wp-content/uploads/2021/03/AzureML_studio_evaluation_results.png)



My findings, in that case, there are differences between RMSE and R2(Coefficient of determination) which are the most important metric for regression analysis. Although it was mentioned that both of them are not the same still I haven't found any documentation about the same algorithm using different methodology under the hood. That is why I have raised this question. 
 

