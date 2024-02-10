# Introduction
Have you ever poured hours into a game, only to lose all your progress when the power goes out?  Unfortunately, this was a frequent occurrence in the past. But fear not, intrepid gamer! With advancements like Python and MQTT, we can now create games that remember your every move, ensuring your victories (and defeats) are never lost. In this article, we'll explore how to use data buffers and MQTT to make sure your game remembers you, even if your dog accidentally pulls the plug! Buckle up, and let's dive into the world of persistent player data with Python!

## On MQTT
Before diving into data buffers, let's talk briefly about MQTT (Message Queuing Telemetry Transport). [MQTT](https://mqtt.org/) is a lightweight messaging protocol commonly used in internet of things (IoT) applications and game development. In our game, MQTT will act as a communication bridge between players and a central server. Players' data which is buffered temporarily on their devices will be published to MQTT topics, allowing real-time updates and efficient data exchange between players and the server. This is where our Python code and carefully chosen data structures come in - they'll handle the temporary storage and management of data before it's published through MQTT or saved to a persistent storage. If the players system involuntarely disconnects, their game data can be saved through MQTT's on_disconnect() function. This allows the game state to be saved avoiding unwanted headaches. MQTT has many more applications and those details might bog down our use of it here. So, if you are interested in those fine details, please refer to references at the bottom of this wiki page. To recap, MQTT will be the bridge that connects our players and their data and acts as a barrier to save player data. This data will be our player attributes, accolades, scores, and settings.

## What are Data Buffers?
In our Python game, we'll use software-based data structures as temporary buffers to store player data before sending it to a persistent storage or broadcasting it with MQTT. Key structures include lists to hold individual player scores and queues to manage data flow for processing or transmission. These buffers allow us to collect and manage data before permanently saving it or sharing it with other players, ensuring smooth gameplay even if network issues or other events occur. To illustrate how this would be implemented, its best to use a simple game we all know: Rock, Paper, Scissors: 

## Example Code
```python
import paho.mqtt.client as mqtt
import json
import time

# Dictionary to store player data in memory (buffer)
player_data_buffer = {}

# Load existing wins data from file
def load_player_data_from_file():
    try:
        with open("player_wins.json", "r") as file:
            return json.load(file)
    except FileNotFoundError:
        return {}

player_data_buffer = load_player_data_from_file()

# MQTT callbacks
def on_connect(client, userdata, flags, rc):
    print("Connected with result code " + str(rc))
    client.subscribe("game/player_choices")

    # Check for and recover saved game data
    recover_game_data()

def on_message(client, userdata, msg):
    player_choices = json.loads(msg.payload.decode())
    player_id_1 = player_choices['player_id_1']
    player_id_2 = player_choices['player_id_2']

    # Determine the winner and update wins count
    if player_choices[player_id_1] == player_choices[player_id_2]:
        print("It's a tie!")
    elif (player_choices[player_id_1] == 'R' and player_choices[player_id_2] == 'S') or \
         (player_choices[player_id_1] == 'P' and player_choices[player_id_2] == 'R') or \
         (player_choices[player_id_1] == 'S' and player_choices[player_id_2] == 'P'):
        print(f"{player_id_1} wins!")
        player_data_buffer[player_id_1] = player_data_buffer.get(player_id_1, 0) + 1
    else:
        print(f"{player_id_2} wins!")
        player_data_buffer[player_id_2] = player_data_buffer.get(player_id_2, 0) + 1

    # Display the tally at the start of each round
    print("Wins Tally:")
    for player, wins in player_data_buffer.items():
        print(f"{player}: {wins} wins")

    # Update the persistent wins data in the file
    save_player_data_to_file()

def save_player_data_to_file():
    # Save player wins data to a file (player_wins.json)
    with open("player_wins.json", "w") as file:
        json.dump(player_data_buffer, file)

def recover_game_data():
    # Display the tally at the start of each round
    print("Wins Tally:")
    for player, wins in player_data_buffer.items():
        print(f"{player}: {wins} wins")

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
        player_choices = {'player_id_1': 'R', 'player_id_2': 'S'}
        client.publish("game/player_choices", json.dumps(player_choices))

        time.sleep(5)  # Sleep for 5 seconds between games

except KeyboardInterrupt:
    pass
finally:
    # Disconnect the MQTT client when the program is interrupted
    client.loop_stop()
    client.disconnect()

```

## References
####
1.	https://mqtt.org/
2.	[Usmani, Mohammad Faiz. "MQTT Protocol for the IoT."](https://www.researchgate.net/profile/Mohammad-Faiz-Usmani/publication/373640610_MQTT_Protocol_for_the_IoT_-_Review_Paper/links/64f522c648c07f3da3d5d423/MQTT-Protocol-for-the-IoT-Review-Paper.pdf)