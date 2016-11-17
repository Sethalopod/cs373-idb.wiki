The following are the user stories that we proposed for this project. Many of the features were implemented before we wrote these user stories, but in theory these stories would guide our development throughout the project. 

_"As a user, I want to use your website on the go, including in the kitchen."_  
Estimation: 2  
Actual: 2  
This story motivated us to make the website mobile compatible. People live on the go, so we wanted our website to be able to keep up with the modern lifestyle. With mobile support users can start planning their meals or researching their food no matter where they are.  

_"As a curious person, I want to be able to run your unit tests."_  
Estimation: 3  
Actual: 3  
This user story was very straightforward. We needed to create unit tests and make them runnable on our webiste. As a result we added a button at the bottom of our about page to allow anyone to run the tests.  

_"As a developer, I want to use your resources in my own website."_  
Estimation: 3  
Actual: 3  
Our code is accessible in a public code repo through GitHub (hint - you're on it right now!), which satisfies this user story. We link to our repo from the website so any curious minds can explore the code we wrote. 

_"As a user, I want to see pictures of the finished recipes."_  
Estimation: 1/2  
Actual: 1/2  
To complete this story we incorporated the images from our source APIs into our website. By the time this story appeared we had already scraped the API, so it was a simple thing to implement. 

_"As a user, I want to be able to learn more about ingredients in a recipe."_  
Estimation: 5  
Actual: 5  
This story involved linking our pillars together, which involved tweaking our database and creating a new model. After doing this we were able to find the ingredients in a recipe through simply querying our database. Once this was in place we added a list of ingredients to the recipe detail page. The ingredients listed on the page then linked to detailed information about each ingredient so that users can find extra info on what they're putting in their meal.  

_"As a user, I want to see the specific amount of each ingredient I need for a recipe."_  
Estimation: 1  
Actual: 2  
After adding the list of ingredients to each recipe page we had the framework to achieve this story, so it didn't require too much time. We just needed to add the quantity of each ingredient to the list.

_"As a user, I want to learn about the website."_  
Estimation: 3  
Actual: 3  
To achieve this story we built the about page on our website. Getting it up and running (and beautiful) took some time, but the end result was worth it. The stats for issues and commits are pulled from GitHub's API, so we don't ever have to worry about updating them (yay saving time). We include links to the resources and tools we used as well as our code repo so that users can see all pieces that we fit together to create the website.  

_"As a user, I want to quickly find recipes and be able to sort them."_  
Estimation: 2  
Actual: 2  
This user wants a search function, so we gave it to them double whammy style! We included a site-wide search on the splash page so that users can find a variety of content quickly. In addition to this we added search bars for each pillar so that users can get a larger list of results if they know what category they want to serch in (recipes, cuisines, and ingredients). We also added sorting to the tables so that users can easily sift through our content. A nice feature of our sort is that it sorts all of the entries in a category, not just the entries listed on the active page.   

_"As a user, I want to see detailed instructions about the recipe including time to completion."_  
Estimation: 2  
Actual: 2  
This was achieved by creating a recipe detail page that gives extra information about a specific recipe. We populated those pages with info from our source APIs.  

_"As a user, I want to see a variety of recipes and cuisines."_  
Estimation: 8  
Actual: 10  
This story represents the core purporse of our website, so it took the longest time to implement. We had to scrape our source APIs to get the data then built a database to store everything. At the same time we designed and coded up the front end.  

_"As a user, I want to be able to search the database from the splash page."_  
Estimation: 2  
Actual: 2  
For this we implemented the site-wide search that we have on our splash page. 