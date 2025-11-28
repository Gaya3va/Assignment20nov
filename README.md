# Assignment20nov
Q11 - Basic Callback Demonstration

This question demonstrates how callbacks work in JavaScript using a simple user input simulation.

Functions Included
1. displayMessage(name)

Accepts a name as a parameter.

Logs a greeting message in the format:

Hello, <name>!
2. getUserInput(callback)

Simulates fetching a username using setTimeout.

After 1 second, it retrieves the hardcoded username "Alice".

Calls the provided callback (displayMessage) with the username.

How It Works

getUserInput delays execution for 1000 ms.

Once the delay is over, it invokes the callback.

The callback prints the greeting.

Example Usage
