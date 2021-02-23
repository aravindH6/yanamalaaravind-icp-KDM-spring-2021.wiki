TF-IDF = Term Frequency (TF) * Inverse Document Frequency (IDF)
TF-IDF is a statistical measure that evaluates how relevant a word is to a document in a collection of documents. This is done by multiplying two metrics: how many times a word appears in a document, and the inverse document frequency of the word across a set of documents. The term frequency of a word in a document. There are several ways of calculating this frequency, with the simplest being a raw count of instances a word appears in a document. Then, there are ways to adjust the frequency, by length of a document, or by the raw frequency of the most frequent word in a document.The inverse document frequency of the word across a set of documents. This means, how common or rare a word is in the entire document set. The closer it is to 0, the more common a word is. This metric can be calculated by taking the total number of documents, dividing it by the number of documents that contain a word, and calculating the logarithm.

TF (Term Frequency) – In the context of term and document, TF is defined as the number of times a term appears in a document. Term and Document are independent variables and TF is dependent on these. Let us denote TF as a function of term (t) and document (d) : TF(t,d).

DF (Document Frequency) – In the context of term and all the documents in corpus, DF is defined as the number of documents that contain the term. Term and Document Corpus are independent variables and DF is dependent on these. Let us denote DF as a function of term (t) and document corpus (D) : DF(t,D).

Create 5 separate text files containing text data (blogs,news articles etc)and perform the following Tasks: 
a).Find out the top10 TF-IDF words for the above input.
a.)Find out the top10 TF-IDF words for the above input.
<img src="https://user-images.githubusercontent.com/46681107/108804479-60522200-75c3-11eb-82f7-71697a349319.png" alt="alt text" width="700" height="350">

b.Find out the top10 TF-IDF words for the lemmatized input
<img src="https://user-images.githubusercontent.com/46681107/108804518-824ba480-75c3-11eb-95b1-5c17e670bb69.png" alt="alt text" width="700" height="350">

c.Find out the top10TF-IDF words for the n-gram based input.
<img src="https://user-images.githubusercontent.com/46681107/108804580-ac9d6200-75c3-11eb-852f-b1f8a7419011.png" alt="alt text" width="700" height="350">

2.Write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words
a.Try without NLP
<img src="https://user-images.githubusercontent.com/46681107/108804620-cccd2100-75c3-11eb-84f7-0997720ee093.png" alt="alt text" width="700" height="350">

b.Try with Lemmatization
<img src="https://user-images.githubusercontent.com/46681107/108804676-f5551b00-75c3-11eb-8d37-38e6db0439af.png" alt="alt text" width="700" height="350">

c.Try with NGrams
<img src="https://user-images.githubusercontent.com/46681107/108804735-16b60700-75c4-11eb-8068-9c5290c56e5e.png" alt="alt text" width="700" height="350">


1)Summarize what you learned in this Lesson
 I learned briefly about Information Retrieval, Vector Space Model, Term Frequency, Document Frequency,word2vec,Global vectors for word Represention.

2)Did you successfully complete your ICP? 
yes
<img src="https://user-images.githubusercontent.com/46681107/108803045-51398880-755f-11eb-8b34-47a853ea3303.png" alt="alt text" width="700" height="350">
3)Github link 
https://github.com/aravindH6/yanamalaaravind-icp-KDM-spring-2021/tree/main/ICP%205

4)Documentation / wiki Report Link
https://github.com/aravindH6/yanamalaaravind-icp-KDM-spring-2021/blob/main/ICP%205/Result/aravind(ICP5).docx
https://github.com/aravindH6/yanamalaaravind-icp-KDM-spring-2021/wiki/icp5

5)Video Link of your ICP execution (YouTube or another video platform)
https://youtu.be/ljb_OXlfOrU

6)Difficulty Level of the Lesson (Tutorial/ICP/Assignment)
easy