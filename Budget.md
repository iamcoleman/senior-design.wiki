## Money spent from September 2020 to December 2020

We have not had to spend any money yet as all development has been done locally and we are utilizing the free tier of certain APIs (mainly [Twitter's Developer API](https://developer.twitter.com/en/solutions/academic-research/products-for-researchers#standard-api)).

## Future Budget

There are a couple areas in our project where some future costs can arise.

Eventually we will need to deploy our full project to some cloud provider. We will likely have the following machines hosted:
- A virtual machine for hosting the website and Node.js server
- A virtual machine for hosting the sentiment analysis engine
- A database for caching common searches and storing interesting metrics

Cloud providers usually provide a free tier of their service for users to test out. We will utilize these free tiers as long as we can; however, we believe our application will eventually outgrow the resource limits placed on these free tier machines - especially the sentiment analysis engine. Once we upgrade to the more costly machines, we expect our monthly cost to fall between the $20 per month to $30 per month range.

Certain social media APIs also have monthly fees associated with them. Much like the cloud providers, Twitter provides a free tier of their API that is available to students and researchers. We have been using their free API to build out our application, but unfortunately this free tier has some pretty strict limits (only 7 day Tweet history, limited requests per minute and per month, etc.). Just like with the cloud providers, we believe our application will eventually outgrow these limits. The next tier up in the Twitter API can cost anywhere from a few dollars a month to $250 a month based on what endpoints and how frequently you use the API. For now, we will estimate that the cost of the premium Twitter API will cost an additional $25 a month.

#### Our estimated future budget is approximately $45-$55 per month.