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
```javascript 
const axios = require('axios');

// Function to fetch temperature data for a given city
async function fetchTemperature(city) {
    try {
        const apiKey = '2d3ef0a0445d65b9d2352fd6b90401d2'; 
        const apiUrl = `http://api.openweathermap.org/data/2.5/weather?q=${city}&units=metric&appid=${apiKey}`;
        
        // Make a GET request to the OpenWeatherMap API
        const response = await axios.get(apiUrl);
        
        // Extract temperature from the API response
        const temperature = response.data.main.temp;
        
        return temperature;
    } catch (error) {
        throw new Error('Failed to fetch temperature data');
    }
}

module.exports = { fetchTemperature };
`````
```javascript 
// weatherController.js
const { fetchTemperature } = require('../../weatherService');



async function getWeather(req, res) {
  const { city } = req.params;

  try {
    const temperature = await fetchTemperature(city);
    res.status(200).json({ city, temperature });
  } catch (error) {
    console.error('Error fetching temperature:', error);
    res.status(500).json({ error: 'Failed to fetch temperature data' });
  }
}

module.exports = { getWeather };
 `````
