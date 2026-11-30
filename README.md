# Daily-Weather-Brief
A weather automation that checks the live weather in several cities every morning and sends a clean summary to Telegram.

The Problem: Teams that depend on the weather (logistics, dispatch, field operations) often check it city by city every morning, then pass it on by message. It takes time, and it is easy to skip on a busy day. That is usually the day a delay catches everyone off guard.

✅ The Solution: This workflow runs by itself every day at 6:00 AM. It collects the weather for a list of cities and sends one message to Telegram before the workday starts.

Demo cities: Lagos, Abuja, Uyo, Port Harcourt, Enugu, Asaba (Nigeria)

⚙️ How It Works

1	Tools (Set variable (with Schedule): Starts the scenario at 6:00 AM and stores the city list in one place
2	Flow Control (Iterator): Splits the list and passes the cities on one at a time
3	OpenWeatherMap (Get current weather): Gets live temperature, sky condition, humidity and wind for each city
4	Tools (Text aggregator): Joins the six results into one formatted message
5	Telegram Bot (Send a text message): Delivers the final brief to Telegram


APIs used
OpenWeatherMap API: weather data, called through Make's built-in module
Telegram Bot API: message delivery, called through Make's built-in module

No Webhook is needed, because the scenario starts on a schedule instead of waiting for outside data.

💼 Who Is This For?
Logistics and freight coordinators
Dispatch and field operations teams
Remote team managers who want to know conditions where their people are
Event planners, travel agents, construction and agriculture teams

