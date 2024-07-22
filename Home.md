Welcome to the open-meteo-weather-project wiki!

# Scope of the project
* Connecting to a weather api (open-meteo) and getting weather data for the entered location
* Parse the weather data through an LLM model based on the inputs (weather, wind speed, relative humidity) and give a response on what to wear 
* Cache most used weather location requests into a mySQL databse to reduce calls made to LLM
* Build a minimal front-end interface that takes the location and shows the results 
## Progress: 
* Integrated weather api to get the weather calls 
* Working on a privacy enabled open-LLM model to parse the data 
### To-do
* Building a mySQL database to store LLM data 
* Build a frontend interface that is responsive and minimal