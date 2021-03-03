I have been using Azure ML Studio classic for a long time and recently started using the Azure ML Studio designer from the Azure Portal machine learning services. In this document, I would like to show there are some significant differences in results using both mentioned platforms using the same data, algorithm, and the same process. 

What I have used, I have used one CSV file having 12 columns and 3491 rows, one of the columns is our target column. So we have 11 independent columns, all the rows having numeric data. We need to apply the regression algorithm to make the model. 

we have used Boosted decision trees with the following parameters:

![Boosted decision trees parameters used](http://cruzetechs.eu/wp-content/uploads/2021/03/BDT_parameters.png)


