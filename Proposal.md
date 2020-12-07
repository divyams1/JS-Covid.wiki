Welcome to the JS-Covid wiki!

# Background

COVID-19 is a disease that has disrupted the way all of us have lived; however, it has disproportionately impacted some groups more than others. This project would hope to visualize the impact of poverty and COVID19. Users would be able to view heat maps of COVID19 cases/ mortality by the total number or per capita and heat maps of median incomes/ people living under the poverty line and overlay and view the data side by side. 

# Functionality and MVP:

* Users would be able to see national COVID19 data or poverty/income data in graph form.
* Display the data on a national map of the United States that the user could interact with.
* Users would be able to select state or county on a dashboard to get more specific information for a region.
* Users would be able to overlay and view poverty/COVID19 data side by side.

# Bonus MVPs
* Integrate other risk factors for COVID, such as race or pre-existing conditions like diabetes or hypertension.


# Architecture and Technologies
* Income and poverty data would be provided by the US Census API ( https://www.census.gov/programs-surveys/saipe/data/api.html )
* COVID19 data would be provided by the COVID Tracking Project API ( https://covidtracking.com/data/api )
* The backend logic and API calls would be made with Javascript and the data visualization would be done with the D3 library.

# Wireframes 
![alt-text](https://gyazo.com/884eee5928e5cd6ee80637db61fbd81f)
The app would contain a central box that would display and render the data to the user. On top of the box, there would be three dropdowns that could allow a user to choose a specific state, display a COVID19 metric ( total number of cases, deaths, hospitalizations etc.) , or a metric of poverty. Under the central box, there would be a display that would contain a legend or key to read the heatmap that is rendered or legend for the graphs that are rendered.

# Timeline 
* Day 1 - Set up the Node modules, make demo calls to the APIs and see how data is sent. Begin to work with D3.
* Day 2 - Being to use D3 and work with rendering graphs and simple charts, and begin to create a way to represent a map graphically. 
* Day 3 - Start integrating the API data with the graphical data in order to make API calls and display charts or graphics to the user.
* Day 4 - Add controls and ways to filter data and ensure that the correct data is provided.


# Bonus Features 
* Integrate other risk factors for COVID, such as race or pre-existing conditions like diabetes or hypertension into the dashboard and ensure they are rendered correctly.

