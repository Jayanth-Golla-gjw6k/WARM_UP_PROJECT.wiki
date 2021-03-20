Welcome to the Team-5 WARM_UP_PROJECT wiki!

Steps:
1.	Download latest version of spark and install it using command prompt.
2.	Install Jupyter notebook.
3.	Download the txt file and save it in a folder where spark as installed.
4.	Launch the Jupyter Notebook and open new Python3 notebook.
5.	Import all the required libraries.
6.	Read the text file using inbuilt methods.

Project Explanation in Detail:

1)

 ![](https://github.com/Jayanth-Golla-gjw6k/WARM_UP_PROJECT/blob/main/01.jpg)
There will be no NLTK package internally in Jupyter Notebook, so we need to install it by using !pip install nltk command. This package is used for removing stop words.

2)
![](https://github.com/Jayanth-Golla-gjw6k/WARM_UP_PROJECT/blob/main/02.jpg)
 
In the above snippet, I imported the important packages which will be used in this one project. Those are  findspark,nltk, and pyspark. This can be imported by using the commands which will be shown above in snippet.

3)
 ![](https://github.com/Jayanth-Golla-gjw6k/WARM_UP_PROJECT/blob/main/03.jpg)

Using the above commands download the ‘stopwords’ from nltk package. Those are the stopwords present in inbuilt package of NLTK.

4) 
 ![](https://github.com/Jayanth-Golla-gjw6k/WARM_UP_PROJECT/blob/main/04.jpg)

Here, SparkSession is created by using  ‘SparkContext’ command and also storing the article in ‘nyc_dataset’ variable.

5)
 ![](https://github.com/Jayanth-Golla-gjw6k/WARM_UP_PROJECT/blob/main/05.jpg)

In the above snippet, I figured out the articles which were present in DataSet. By using startswith,split in-built functions of string. The total no.of Articles are 28.

6)
![](https://github.com/Jayanth-Golla-gjw6k/WARM_UP_PROJECT/blob/main/06.jpg)
 
Firstly, I removed the empty lines by using functions lambda and len. Then I am storing the data present in the dataset under ‘URLS’ in dictionary in a variable ‘articles_info’.

7)
![](https://github.com/Jayanth-Golla-gjw6k/WARM_UP_PROJECT/blob/main/07.jpg)
 
Printing the articles_info.

8)
 
![](https://github.com/Jayanth-Golla-gjw6k/WARM_UP_PROJECT/blob/main/08.jpg)
Our task is find the length of articles i.e( total number of words – stop words). 
So I am storing the each (article wise data) under each article by using above lines. For reference, I printed the article_wise_data for sports category.

9)
 ![](https://github.com/Jayanth-Golla-gjw6k/WARM_UP_PROJECT/blob/main/09.jpg)

In the above function, I am going to pass each article data separately and it returns the length i.e.., the total number of words after removing stop words. 

10) 
![](https://github.com/Jayanth-Golla-gjw6k/WARM_UP_PROJECT/blob/main/10.jpg)
 
In this, I am calculating the length of each article and printing it, by passing it to the ‘preprocising_article’ function where it returns length.

11)
 ![](https://github.com/Jayanth-Golla-gjw6k/WARM_UP_PROJECT/blob/main/11.jpg)

Our task is to find the article which contains more number of words(length). And ‘us’ is the longest news article posted with length of 1613818.


