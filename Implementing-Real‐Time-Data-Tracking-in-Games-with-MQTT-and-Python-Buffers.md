# Introduction
Have you ever poured hours into a game, only to lose all your progress when the power goes out?  Unfortunately, this was a frequent occurrence in the past. But fear not, intrepid gamer! With advancements like Python and MQTT, we can now create games that remember your every move, ensuring your victories (and defeats) are never lost. In this article, we'll explore how to use data buffers and MQTT to make sure your game remembers you, even if your dog accidentally pulls the plug! Buckle up, and let's dive into the world of persistent player data with Python!

## On MQTT
Before diving into data buffers, let's talk briefly about MQTT (Message Queuing Telemetry Transport). [MQTT](https://mqtt.org/) is a lightweight messaging protocol commonly used in internet of things (IoT) applications and game development. In our game, MQTT will act as a communication bridge between players and a central server. Players' data which is buffered temporarily on their devices will be published to MQTT topics, allowing real-time updates and efficient data exchange between players and the server. This is where our Python code and carefully chosen data structures come in - they'll handle the temporary storage and management of data before it's published through MQTT or saved to a persistent storage. If the players system involuntarely disconnects, their game data can be saved through MQTT's on_disconnect() function. This allows the game state to be saved avoiding unwanted headaches. MQTT has many more applications and those details might bog down our use of it here. So, if you are interested in those fine details, please refer to references at the bottom of this wiki page. To recap, MQTT will be the bridge that connects our players and their data and acts as a barrier to save player data. This data will be our player attributes, accolades, scores, and settings.

## What are Data Buffers?
In our Python game, we'll use software-based data structures as temporary buffers to store player data before sending it to a persistent storage or broadcasting it with MQTT. Key structures include lists to hold individual player scores and queues to manage data flow for processing or transmission. These buffers allow us to collect and manage data before permanently saving it or sharing it with other players, ensuring smooth gameplay even if network issues or other events occur. To illustrate how this would be implemented, its best to use a simple game we all know: Rock, Paper, Scissors: 

## Example Code
The following code will be a simplified example which tracks the lifetime wins of a player against the computer. When the player disconnects, the lifetime wins will be saved to a local file which will be opened every time the game is played. The next sections will go into detail analyzing the code.

```python
# 1. Import necessary libraries 
import paho.mqtt.client as mqtt
import json
import random
import time

# 2.Define data structure to store player data in memory (buffer)
player_data_buffer = {
    'player_1': {'user_score': 0, 'AI_score': 0},
    'player_2': {'user_score': 0, 'AI_score': 0},
    # ... more players can be added as needed
}

# 3. Load existing wins data from file
def load_player_data_from_file():
    try:
        with open("player_wins.json", "r") as file:
            return json.load(file)
    except FileNotFoundError:
        return {}

player_data_buffer = load_player_data_from_file()

# 4. MQTT callbacks
def on_connect(client, userdata, flags, rc):
    print("Connected with result code " + str(rc))
    client.subscribe("game/player_choices")

    # Check for and recover saved game data
    recover_game_data()

def on_disconnect(client, userdata, rc):
    if rc != 0:
        print('Unexpected Disconnect')
    else:
        print('Expected Disconnect')
        # Save player data to file when the client disconnects
        save_player_data_to_file()

def on_message(client, userdata, msg):
    player_choices = json.loads(msg.payload.decode())
    player_id = player_choices['player_id']

    # Determine the winner and update wins count
    user_choice = player_choices['user_choice']
    AI_choice = player_choices['AI_choice']
    user_score, AI_score = determine_winner(user_choice, AI_choice)

    player_data_buffer[player_id] = {
        "user_score": player_data_buffer.get(player_id, {}).get("user_score", 0) + user_score,
        "AI_score": player_data_buffer.get(player_id, {}).get("AI_score", 0) + AI_score
    }

    # Display the tally after each round
    print(f"{player_id}: {user_score} | AI: {AI_score}")
    print("Lifetime Wins Tally:")
    for player, scores in player_data_buffer.items():
        print(f"{player}: User - {scores['user_score']} | AI - {scores['AI_score']}")

    # Update the persistent wins data in the file
    save_player_data_to_file()

# 6. Define functions to handle file writing and reading 
def save_player_data_to_file():
    # Save player wins data to a file (player_wins.json)
    with open("player_wins.json", "w") as file:
        json.dump(player_data_buffer, file)

def recover_game_data():
    # Display the tally at the start of each round
    print("Lifetime Wins Tally:")
    for player, scores in player_data_buffer.items():
        print(f"{player}: User - {scores['user_score']} | AI - {scores['AI_score']}")

# 7. Function for game logic
def determine_winner(user_choice, AI_choice):
    if user_choice == AI_choice:
        return 0, 0
    elif (user_choice == 'R' and AI_choice == 'S') or \
         (user_choice == 'P' and AI_choice == 'R') or \
         (user_choice == 'S' and AI_choice == 'P'):
        return 1, 0
    else:
        return 0, 1
#--------------------------------------------------
# 8. Create client and begin comms with MQTT
# Create an MQTT client
client = mqtt.Client()
client.on_connect = on_connect
client.on_message = on_message

# Connect to the MQTT broker
client.connect("mqtt.eclipseprojects.io", 1883, 60)

# Start the MQTT client loop
client.loop_start()

try:
    while True:
        # In a real game, you would have logic to receive player choices and publish them to "game/player_choices" topic
        # For simplicity, let's assume choices are received from another part of your code
        user_choice = random.choice(['R', 'P', 'S'])
        AI_choice = random.choice(['R', 'P', 'S'])

        # Publish player choices to the MQTT topic
        player_choices = {'player_id': 'player_1', 'user_choice': user_choice, 'AI_choice': AI_choice}
        client.publish("game/player_choices", json.dumps(player_choices))

        time.sleep(5)  # Sleep for 5 seconds between games

except KeyboardInterrupt:
    pass
finally:
    # Disconnect the MQTT client when the program is interrupted
    client.loop_stop()
    client.disconnect()


```
## Implementing the Code

##### 1. Including Libraries 

Assuming the paho MQTT library is installed on your machine, the first step to use MQTT is including the library "paho.mqtt.client" in your python script. This libarary will allow us to create a client which will communicate through the MQTT broker. In addition, we also want to include the "json" library for file writing/reading, "random" to randomize the computers moves, and "time" which will be used to create delays in our code. 

##### 2. Defining Data Buffers

In this section of code, we are declaring the type of data structure that we will used to keep track of our game data.  


## References
####
1.	https://mqtt.org/
2.	[Usmani, Mohammad Faiz. "MQTT Protocol for the IoT."](https://www.researchgate.net/profile/Mohammad-Faiz-Usmani/publication/373640610_MQTT_Protocol_for_the_IoT_-_Review_Paper/links/64f522c648c07f3da3d5d423/MQTT-Protocol-for-the-IoT-Review-Paper.pdf)