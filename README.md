<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Weather App</title>
  <style>
    body { font-family: Arial, sans-serif; text-align: center; background: #e0f7fa; padding-top: 50px; }
    .card { background: white; padding: 30px; border-radius: 15px; display: inline-block; box-shadow: 0 4px 10px rgba(0,0,0,0.1); max-width: 350px; }
    input { padding: 10px; font-size: 16px; border: 1px solid #ccc; border-radius: 5px; width: 65%; }
    button { padding: 10px 15px; font-size: 16px; background: #00796b; color: white; border: none; border-radius: 5px; cursor: pointer; }
    button:hover { background: #004d40; }
    h2 { color: #004d40; }
  </style>
</head>
<body>
  <div class="card">
    <h2>🌤️ Live Weather App</h2>
    <input type="text" id="city" placeholder="Enter city name">
    <button onclick="checkWeather()">Check</button>
    <p id="result" style="font-size: 18px; margin-top: 20px;"></p>
  </div>

  <script>
    async function checkWeather() {
      const city = document.getElementById("city").value.trim();
      const result = document.getElementById("result");

      if (!city) {
        result.innerText = "Please enter a city name!";
        return;
      }

      result.innerText = "Fetching live weather...";

      try {
        // Step 1: Convert the city name into latitude and longitude
        const geoRes = await fetch(`https://open-meteo.com{encodeURIComponent(city)}&count=1`);
        const geoData = await geoRes.json();

        if (!geoData.results || geoData.results.length === 0) {
          result.innerText = `❌ Could not find "${city}". Try another city.`;
          return;
        }

        const { latitude, longitude, name, country } = geoData.results[0];

        // Step 2: Fetch real-time weather for those coordinates
        const weatherRes = await fetch(`https://open-meteo.com{latitude}&longitude=${longitude}&current_weather=true`);
        const weatherData = await weatherRes.json();
        const temp = weatherData.current_weather.temperature;
        const wind = weatherData.current_weather.windspeed;

        result.innerText = `🌡️ ${name}, ${country}: ${temp}°C (Wind: ${wind} km/h)`;
      } catch (error) {
        result.innerText = "⚠️ Error fetching weather. Check your internet connection.";
      }
    }
  </script>
</body>
</html>

