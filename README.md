# TidyTuesday Cars In Qatar
TidyTuesday provided data regarding cars in Qatar in 2025. This dataset includes variables such as price, horsepower, make, model, and origin. I will be creating some visualizations with this data and explaining what it is describing. 

Source can be found here: https://github.com/rfordatascience/tidytuesday/tree/main/data/2025/2025-12-09

### Data cleaning
“Origin” variable was initially set as string. I added the country geographic role as it represents the country associated with the car brand. 
“Economy” variable was set to string. I changed to number(decimal) as it shows the fuel economy in liters per 100km.  
“Economy” variable was also set as a dimension. I changed it to a measure because it is quantitative. 
“Seating” variable was green, meaning it is categorized as a continuous variable. I changed it to a discrete variable as it counts the number of seats in the car. 

### Visualization 1
<img width="1354" height="823" alt="image" src="https://github.com/user-attachments/assets/8511005d-0002-473a-9e7d-d6be3604e0b4" />


This visualization shows a scatter plot of models based on price and horsepower, and filtered by origin. This graph notably highlights large outliers from Italy and the UK.


<img width="1347" height="821" alt="image" src="https://github.com/user-attachments/assets/bf5d69bb-8130-4adb-a5db-ddc791cd7e3a" />


This is the same graph but with the outliers removed. This shows the general condition of the market, with mostly European cars taking care of the high price and high horsepower demographic and largely Asian and American models competing for the low horsepower and low price targets. 


<img width="462" height="297" alt="image" src="https://github.com/user-attachments/assets/bc3c9f0c-abff-4d89-bdad-2793dac132da" />


The next table puts some numbers to these ideas. On average, Asian models tend towards the cheaper side, with European cars taking a more luxurious pricing strategy. 


<img width="1119" height="836" alt="image" src="https://github.com/user-attachments/assets/17e9c107-9275-455e-a315-44511482e931" />

This chart explores the number of petrol vs hybrid vs electric car models on the market. As can be seen, the petrol type is still the most common, with hybrid and electric cars having limited options. This becomes more obvious when applying a filter for car type. One notable observation is that there are no hybrid or electric hatchbacks in this data set. 

<img width="1354" height="832" alt="image" src="https://github.com/user-attachments/assets/aed84e31-45a0-4dfa-9d7c-f9d1bf08d1e7" />


<img width="1353" height="827" alt="image" src="https://github.com/user-attachments/assets/2ffaf6b0-5719-452c-bb1a-1f893dede7a0" />

This last graph shows the models by engine type and further classified by origin. We can see Japan, Germany, and China as the main producers of petrol car models. Japan is also the largest producer of hybrid car models. However, they have not made any electric car models. 
