### ICP 10: Sentimental Analysis
## Tasks to be completed:
# Task1
# Sentimental Analysis
Sentiment analysis is a natural language processing technique used to determine whether data is positive, negative, or neutral. Sentiment analysis is often performed on textual data to help businesses monitor brand and product sentiment in customer feedback, and understand customer needs.

Running the source code


## Task2
# a.change the train/test ratio and compare your findings with the original train/test split (70/30). Explain why you are observing these changes (if any).

Changing the ratio and analyzing the results

the ratio train 80% and test 20%. Also, the model is fitting more closely to data which is reflected in val_accuracy

<img src="https://user-images.githubusercontent.com/46681107/114641337-93499580-9c97-11eb-8b0a-18e1ef9dc60c.png" alt="alttext" width="700" height="350">
<img src="https://user-images.githubusercontent.com/46681107/114641063-fa1a7f00-9c96-11eb-8143-f2d0a77b73b2.png" alt="alttext" width"700" height="350">
<img src="https://user-images.githubusercontent.com/46681107/114641502-da378b00-9c97-11eb-9ea6-f50d9f9f7410.png" alt="alttext" width="700" height="350">


<img src="https://user-images.githubusercontent.com/46681107/114641742-487c4d80-9c98-11eb-9c91-fa611e598d87.png" alt="alttext" width="700" height="350">

## b.Change the number of layers in the model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.

If we add more layers then the accuracy is very less comparatively
<img src="https://user-images.githubusercontent.com/46681107/114641861-75c8fb80-9c98-11eb-8073-c1ab80f24d59.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/46681107/114641974-a6a93080-9c98-11eb-8fae-0aecf7753d37.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/46681107/114642050-d1938480-9c98-11eb-8ecf-084b4f81d7e8.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/46681107/114642143-fdaf0580-9c98-11eb-95e6-e764529348c8.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/46681107/114650477-ee838400-9ca7-11eb-9bed-b46b82442db9.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/46681107/114650670-4326ff00-9ca8-11eb-8b92-9439522a02b8.png" alt="alttext" width="700" height="350">

# c.Change the dropout ratio in the model and compare results with the original configuration (drop out =0.5). Explain any observed changes.

Dropout ratio of 0.8 resulted in good accuracy and there is no much difference in accuracy if we decrease the dropout ratio to 0.2

<img src="https://user-images.githubusercontent.com/46681107/114651545-cbf26a80-9ca9-11eb-9b29-08ed12f15497.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/46681107/114651705-15db5080-9caa-11eb-8f8c-77a40ee3b7d5.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/46681107/114651722-1a076e00-9caa-11eb-930d-595b5fb4ba32.png" alt="alttext" width="700" height="350">


<img src="https://user-images.githubusercontent.com/46681107/114651732-1f64b880-9caa-11eb-90e1-9ba003157388.png" alt="alttext" width="700" height="350">

# c.Change the dropout ratio in the model and compare results with the original configuration (drop out =0.5). Explain any observed changes.

Dropout ratio of 0.8 resulted in good accuracy and there is no much difference in accuracy if we decrease the dropout ratio to 0.2

<img src="https://user-images.githubusercontent.com/46681107/114652703-0a892480-9cac-11eb-9c93-8b0661a7402b.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/46681107/114652713-0f4dd880-9cac-11eb-90ab-25d88a354e1d.png" alt="alttext" width="700" height="350">

<img src="https://user-images.githubusercontent.com/46681107/114652722-14128c80-9cac-11eb-9297-b5d0da573c95.png" alt="alttext" width="700" height="350">

### d.Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model. *