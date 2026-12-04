## docker-minecraft

A nice and easy way to get a Pumpkin-MC server and Playit Agent up and running using docker. For
help on getting started with docker see the [official getting started guide][0].
For more information on Minecraft and check out it's [website][1].
If you want to learn more about Pumpkin-MC you can do so on the project's [website] [2].
If you don't know what a Playit Agent is you can learn all about it [here] [3].

### Quickstart

First you're going to need a secret key for your Playit agent. After loggin in into your
Playit account go to the "Agents" section, click "Add Agent" and select "Docker".
Choose a name you like for your agent, confirm and you're going to be presendted with
your 64 charachter secret key. DO NOT SHARE IT WITH ANYONE. Copy the key and paste it into
"playit.env" file. It should look like this:

    SECRET_KEY=00112233445566778899aabbccddeeff00112233445566778899aabbccddeeff

Next, create a directory where you wish the server ought to save its files. By default
it's "/srv/minecraft/minecraft-data", but it can be whatever suits you. If you choose
a different path, make sure to change LOCAL_MOUNT_PATH in "compose.env" file accordingly.

If for some reason you want to not use persistent volumes (don't want the world and 
playerdata to be saved between relaunches) delete or comment out (add "#" on the beggining 
of each line) "volumes" sections from "compose.yaml" file (lines 7-8 and 24-30).

Finally, to get your containers up and running make sure you are in the directory where
"compose.yaml" file is located and execute the following command:

    docker compose --env-file "example env/compose.env" up -d

For debugging remove "-d" option from the command above

###

[0]: http://www.docker.io/gettingstarted/
[1]: http://minecraft.net/
[2]: https://pumpkinmc.org/
[3]: https://playit.gg/