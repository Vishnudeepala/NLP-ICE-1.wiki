# Welcome to the NLP-ICE-1 wiki!
### Intially, we will grab a web page content and  we will start analyzing the text to see what the page is about. We will use the urllib module to crawl the web page:

![](https://github.com/Vishnudeepala/NLP-ICE-1/blob/main/ICE-1.PNG)

### You can see from of printed output, output contains a lot of HTML tags that which need to be cleaned. 

![](https://github.com/Vishnudeepala/NLP-ICE-1/blob/main/ICE-2.PNG)



### Here we can use BeautifulSoup to clean the grabbed text like this:

![](https://github.com/Vishnudeepala/NLP-ICE-1/blob/main/ICE-3.JPG)

### we can also see the excepted output also as follows 

![](https://github.com/Vishnudeepala/NLP-ICE-1/blob/main/ICE-4.JPG)

### let’s convert that text into tokens by splitting the text like this:

![](https://github.com/Vishnudeepala/NLP-ICE-1/blob/main/ICE-5.JPG)

### we can see the result for following command
![](https://github.com/Vishnudeepala/NLP-ICE-1/blob/main/ICE-6.JPG)
### The text is much better now. Let’s calculate the frequency distribution of those tokens using Python NLTK. There is a function in NLTK called FreqDist() does the job:

![](https://github.com/Vishnudeepala/NLP-ICE-1/blob/main/ICE-7.JPG)

### If you search the output, you’ll find that the most frequent token is SpaceX. You can plot a graph for those tokens using plot function like this:

![]( https://github.com/Vishnudeepala/NLP-ICE-1/blob/main/ICE-8.JPG)

### From the graph, you can analysis that this article is talking about SpaceX. 
![](https://github.com/Vishnudeepala/NLP-ICE-1/blob/main/ICE-9.JPG)

### For this article we have done a graph frequently repeated words also.
![](https://github.com/Vishnudeepala/NLP-ICE-1/blob/main/ICE-10.JPG)