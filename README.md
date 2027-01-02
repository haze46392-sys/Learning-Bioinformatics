# Learning Bioinformatics

This is a journal of my slow Bioinformatics journey. 

The journey began when I went asking about the anlaysis of my RNA sequencing data to the collaborator.
Turns out I could do some of the analysis we were waiting for, by myself, so they sent me the DEG Excel sheet and I did GSEA, pathway analysis and enrichment network on Cytoscape. It felt really good. My mentor at that time told me you might have a knack for this, may be he was overexaggerating because we got the analysis we were waiting for, And better, we could do different comparisions and use different cut offs to study what is the data trying to tell us.

I took a Bioinformatics course but between graduating and running for hectic flow cytometry experiments, my mind was honestly just focusing on getting through the course.
After the course was done, I also did some studying and learning R after my work, it was tough.
But that was circa 2022.

Yesterday, I was completing a single cell RNA seq on R course, that had an assignment to use a publicly available data and analyse it, and I realized I was using a compiled filtered matrix of 6 samples, diseased and control together and I was making a UMAP.
Then I realized I need to assign metadata info, and need to do a diseased versus control analysis.
But I was analysing it all togethter in a UMAP. I felt the pain my Macbook air felt running all that. 
A friend then told me R is not what I shoukd be learning when I can learn Python. So, ma days are now filled with
browsing through resources to learn Python with the goal to analyze single cell RNA seq data.

It started on Novemeber 28 when I started Udemy course.

I am glad I have been committed this time.

* Learning Python
    * for loops
    * while loops

  for loops
---
Ok I understood today that for loops can be used for something definite
eg


```python
i=0
numbers = [2,3,5,6,7,8,9]
for i in numbers:
   if i%2==0:
       print ('numbers has even numbers.')
       i=i+1
          break
   else:
      print('numbers does not have even numbers.')
	  
```


   I just typed this command line out of my memory and lets see if it works on code editor.
   error 1= line 4, i%2=0 is wrong, lets try correcting line 4, and putting i%2==0
   error 2= indentation before break is incorrect

```python
i=0
numbers = [2,3,5,6,7,8,9]
for i in numbers:
   if i%2==0:
       print ('numbers has even numbers.')
       i=i+1
       break
   else:
      print('numbers does not have even numbers.')
```


#The second box of code worked and output is numbers has even numbers.

#Well after spending about an hour everyday on quiz, some practice questions and getting frustrated for four days I think things are on the go.


* Learning git
* Learning markdown


---
12.27.26 Day 1 of real progress
The following examples are taken from pynative.com. 
I practiced the examples on the for loops and while loops section down some simple examples 

One funny example is this, where I typed the code and I got the output 4 times.
#code example 4


```python
numbers = [3,7,11,15]
target = 9
for n in numbers:
	if n == target:
		print(target, "found")
		break
	else:
		print(target, "not found")
```


12.28.26 Day 2 to follow up real progress

Defining a function:

```python
dna = 'tgatagatgcgattg'
def has_stop_codon(dna):
  stop_codon=('tga','tag','taa')
  for i in range(0,len(dna),3):
    codon=dna[i:i+3].lower()
    if codon in stop_codon:
      return True
    else:
      return False
print(has_stop_codon(dna))
		
```
I fixed the def function for defining the stop codon with help of Google gemini. 
I also learnt today the with open function.
i.e. 
```python
with open ('filename', 'r') as myfile:
	myfile.seek(0)
	myfile.read())
```
myfile is the variable name given to the file that you open. you can also add your filepath directly inside the parentheses.
If you just write myfile.read() it will read the file and then close with no output.
so, .seek(0) function will locate the beginning of the the file and then actually read.
however in google colab I had to use the wrap it in the print parentheses i.e.
```python
print(myfile.read())
```





