## API Description:
 The OpenWeatherMap API is used in this project to fetch live weather data for various cities. Since the "RentItOut" platform aims to allow users to rent out everyday items that might be affected by weather conditions (such as sports equipment or garden tools), retrieving real-time weather data helps to determine how weather conditions impact the usage of these items. For example, certain equipment may be used less during bad weather; outdoor items might see reduced usage during rainy or cold weather.
________________________________________
**How the API Works:**

**Main Functionality:**
The OpenWeatherMap API is used via a GET request to fetch weather data for a specific city. The fetchTemperature(city) function is used to retrieve the current temperature for the specified city.
Process:
•	The city name is sent through the URL to the API endpoint (e.g., /weather/:city).
•	The application makes a request to the OpenWeatherMap API using a unique API key (appid).
•	The temperature is extracted from the API response and sent to the client (the user).
________________________________________
**Interacting with the API:**
•	Inputs: The name of the city.
•	Outputs: The current temperature of the specified city.
•	If an error occurs during the API call or if an invalid response is returned, an error message is sent to the user.
