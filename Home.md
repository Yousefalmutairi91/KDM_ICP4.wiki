Welcome to the KDM_ICP4 wiki!


## a. Description about the ICP

Build spark session via python language and performs 3 transformations and actions on the data.csv file.


## b. Objective 

The object of this project is how to use Spark sessions and use their functions to analyze the data.


## c. Design/ implementation (include screenshots with explanations)
(1) In this screenshot, I used the filter function for "One year" word and counted to see how many times this word has been mentioned.

![](https://github.com/Yousefalmutairi91/KDM_ICP4/blob/main/screenshots/Screen_Shot1.png?raw=true)

(2) I used the filter function as well to identify the "Female" from the "Gender" column, and "Electronic check" from the "PaymentMethod" column. Then, I utilized intersect function to find out the female customers who paid via Electronic check.

![](https://github.com/Yousefalmutairi91/KDM_ICP4/blob/main/screenshots/Screen_Shot2.png?raw=true)


(3) I utilized ReduceByKey to get the column [20] which is Churn and see how many customers say [Yes] and [No].

![](https://github.com/Yousefalmutairi91/KDM_ICP4/blob/main/screenshots/Screen_Shot3.png?raw=true)


(4) I applied the Count function to bring out the total number of customers. In addition, I counted the customers by gender and by type of contract.

![](https://github.com/Yousefalmutairi91/KDM_ICP4/blob/main/screenshots/Screen_Shot4.png?raw=true)



(5) * Action #2: I have collected all the CustomerID and MonthelyCharges columns. 
    * Action #3: I utilized the "Take" function to print out the top 3 rows CustomerID and TotalCharges.

![](https://github.com/Yousefalmutairi91/KDM_ICP4/blob/main/screenshots/Screen_Shot5.png?raw=true)


## d. Video link

[Video link](https://drive.google.com/file/d/1shZV_c8JJ6T7vqWdvdJJhCxk7FFQCPUU/view?usp=sharing)


## e. Conclusion

_**i. What you have learned from the ICP?**_
I learned to create a Spark session in python language and implement Actions & Tranformations functions to analyze the data.

_**ii. What challenges you have faced?**_
fixing the code mistakes.