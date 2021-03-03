I have been using Azure ML Studio classic for a long time and recently started using the Azure ML Studio designer from the Azure Portal machine learning services. In this document, I would like to show there are some significant differences in results using both mentioned platforms using the same data, algorithm, and the same process. 

What I have used, I have used one CSV file having 12 columns and 3491 rows, one of the columns is our target column. So we have 11 independent columns, all the rows having numeric data. We need to apply the regression algorithm to make the model. 

we have used **Boosted decision trees** with the following parameters:

![Boosted decision trees parameters used](http://cruzetechs.eu/wp-content/uploads/2021/03/BDT_parameters.png)

## Azure ML Studio(Classic)

Microsoft has released the drag and drop machine learning builder in 2015. Since then many organizations used it to do machine learning modeling building and use the model as web services. I have used it myself in different organizations professionally. We have created a model with the experiment  as follows:
![Azure ML Studio Classic experiment]( http://cruzetechs.eu/wp-content/uploads/2021/03/AzureML_studio_Classic.png)




