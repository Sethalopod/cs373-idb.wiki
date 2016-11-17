The following are the user stories that we proposed for this project. Many of the features were implemented before we wrote these user stories, but in theory theses stories would guide our development throughout the project. 

_"As a user, I want to use your website on the go, including in the kitchen."_  
This story motivated us to make the website mobile compatible. People live on the go, so we wanted our website to be able to keep up with the modern lifestyle. With mobile support users can start planning their meals or researching their food no matter where they are.        

_"As a curious person, I want to be able to run your unit tests."_  
This user story was very straightforward. We needed to create unit tests and make them runnable on our webiste. As a result we added a button at the bottom of out about page to allow anyone to run the tests.  

_"As a developer, I want to use your resources in my own website."_  
Our code is accessible in a public code repo through GitHub (hint - you're on it right now!), which satisfies this user story. We link to our repo from the website so any curious minds can explore the code we wrote. 

_"As a user, I want to see pictures of the finished recipes."_  
To complete this story we incorporated the images from our source APIs into our website. By the time this story appeared we had already scraped the API, so it was a simple thing to implement. 

_"As a user, I want to be able to learn more about ingredients in a recipe."_  
**Estimation**: 5
This story involved linking our pillars together, which involved tweaking our database and creating a new model. After doing this we were able to find the ingredients in a recipe through simply querying our database. Once this was in place we added a list of ingredients to the recipe detail page. The ingredients listed on the page then linked to detailed information about each ingredient so that users can find extra info on what they're putting in their meal.  

_"As a user, I want to see the specific amount of each ingredient I need for a recipe."_  
**Estimation**: 1  
After adding the list of ingredients to each recipe page we had the framework to achieve this story, so it didn't require too much time. We just needed to add the quantity of each ingredient to the list.

_"As a user, I want to learn about the website."_  
**Estimation**: 3  

**How achieved**: created the about page, linking to various sources and listing important info  

_"As a user, I want to quickly find recipes and be able to sort them."_  
**Estimation**: 2  
**How achieved**: added sorting to the results. added search to each pillar's page    

_"As a user, I want to see detailed instructions about the recipe including time to completion."_  
**Estimation**: 2  
**How achieved**: populated our recipe detail pages with info from the source API.  

_"As a user, I want to see a variety of recipes and cuisines."_  
**Estimation**: 8  
**How achieved**: scraped APIs with information about recipes, cuisines, and ingredients. built a database out of this info that we use to populate our web pages  

_"As a user, I want to be able to search the database from the splash page."_  
**Estimation**: 2  
**How achieved**: implemented a search for the entire database and added it to the splash page