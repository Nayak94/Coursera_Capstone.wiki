Welcome to the Coursera_Capstone wiki!

# Business Problem 

It will be fair to make a statement saying that *at present, mostly all the governments and fortune 100 companies have pledged to fight against climate change*. And the first task that pops-up is to reduce the greenhouse gas emission levels or the term we use in debates i.e. *"the carbon footprint"*. Currently I am residing in Québec, Canada so let's zoom over it a bit, in last week of June'21 Canada made few announcements(you can say updates as well) regarding their contribution in tackling climate change. Narrowing down a bit on transportation sector, Canada is setting a mandatory target for all new light-duty cars and passenger trucks sales to be zero-emission by 2035.This implies that we will be seeing a rise in demand and marketing of electric vehicles. This rise in demand calls for a solid infrastructure setup for maintaining these vehicles i.e. setting up EV charging stations. Charge Point, ABB, BP are some of the leading companies in setting up the network of charging stations.

*Understanding the placement of EV charging stations will be the prime focus of this project* and will be useful to answer some of the business critical questions like ***if a new startup wants to set up a charging station in a neighborhood, what are the chances that they wont end up setting up one in close proximity of other charging stations***. Another insight we can draw is how are these megacompanies deciding the placement of these station depending on the  housing, restaurants, prime city locations, etc. In doing so, *I'll be leveraging the foursquare location API to explore the places near the charging stations and finally clustering the location of charging stations using K-means clustering algorithm.* 

# Data

The Electric Circuit(lecircuitelectrique in french) is Canada’s first public charging network for electric vehicles (EVs). It offers both 240-volt and 400-volt charging stations. The stations are installed in the parking lots of the Circuit’s numerous partners across Québec and in Eastern Ontario. They provide a neatly structured csv and also an interactive map showing the locations of all public charging station across Québec. I'll be using the same data which can be found [here](https://lecircuitelectrique.com/en/find-a-station/). Below I am displaying the first five rows of the data. 

[[https://github.com/Nayak94/Coursera_Capstone/blob/1449ca684819f561ebaebd398ce5d9f4c6cf676a/EV.JPG]]

Since the data size of charging stations across whole Québec is quite large and also considering the limit on API calls being made to foursquare, we'll be restricting our dataset to just Montréal. As you can see from the image that the dataset is neatly structured, facilitating us with the required location coordinates of the charging stations, address, site name, etc. It still needs some cleaning like removing unwanted columns, taking care of NaN values before applying the algorithm. In order to explore the venues near a location using foursquare, you need the latitude and longitude which we have from our dataset and we'll be making the calls to the 'explore' URI of foursquare. 

