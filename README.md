# A Gentle Introduction to MQTT (and a little adventure)

## Introduction

In our previous labs, we wrote programs that communicated with each other over the network. In some cases, we had to know the IP address and the port of the program we wanted to talk to. Today we shall try a somewhat different way of communication.

Imagine that you all have little computers with temperature sensors. Some of you would like to send the temperature readings, and some of you would like to receive them. Perhaps several people would like to receive the same readings. Should a sensor know the addresses of all those people? And what if someone else would like to receive the readings tomorrow?

One way to solve this problem is to use MQTT. It is a lightweight messaging protocol, often used by small devices, but there is nothing that prevents us from using it to write all sorts of interesting applications.

There are three terms we need to know:

- A **broker** is a server which receives messages and distributes them to interested clients.
- A **publisher** is a client which sends (publishes) a message to the broker.
- A **subscriber** is a client which tells the broker that it is interested in messages on a particular topic.

A client can be both a publisher and a subscriber. These are roles, not necessarily different programs or computers.

For example, our little sensor might publish a message to a topic called `sensor/temp`. The broker will deliver it to all clients subscribed to that topic. The sensor does not have to know who they are, or even whether there are any of them.

This way of communication is called *publish/subscribe*, or *pub/sub* for short.

```
                           +--------------> Subscriber A
                           |
 Publisher ---> Broker ----+--------------> Subscriber B
                           |
                           +--------------> Subscriber C
```

MQTT normally uses TCP. The usual port for MQTT without TLS is 1883. We shall be using a broker called Mosquitto, which is already set up on our server.

## 1. Our first MQTT message

Log in to `the.hell.am` as you did in our previous labs. All the commands in this lab are to be executed on that server, not on your Windows machine (or your own Linux or macOS machine).

Open two terminals and log in to the server from both of them. We have two little programs available to us: `mosquitto_sub` and `mosquitto_pub`.

In the first terminal, type:

```sh
mosquitto_sub -h localhost -p 1883 -t demo/topic
```

What happened? Nothing? Well, our program has connected to the broker and subscribed to a topic called `demo/topic`. It is now waiting for somebody to publish something to that topic. Don't stop it yet.

In the second terminal, type:

```sh
mosquitto_pub -h localhost -p 1883 -t demo/topic -m "Hello classroom!"
```

Now look at the first terminal. You should see:

```
Hello classroom!
```

You may also see messages sent by your classmates. You are all connected to the same broker, and you are all using the same topic!

(Note: `localhost` here means our server, `the.hell.am`, since that is where we are executing these programs. We did not have to open an MQTT port to the Internet.)

A few things about the arguments we used:

- `-h` specifies the host where the broker is running.
- `-p` specifies the port. Since 1883 is the default, we may omit this argument.
- `-t` specifies the topic (or, for a subscriber, a topic filter).
- `-m` specifies the message we want to publish.

Notice that the publisher exits after publishing the message, but the subscriber keeps running. You can stop the subscriber with Ctrl-C.

## 2. Who receives our messages?

Find somebody sitting next to you and agree on a topic, say `demo/alice-bob`. (Please choose your own names.) Subscribe to that same topic from both of your accounts:

```sh
mosquitto_sub -h localhost -t demo/alice-bob -v
```

The `-v` option tells our subscriber to print the topic name along with the message.

From another terminal, publish something to the topic. Ask your friend to publish something too.

Now try publishing to `demo/alice-bob/other` instead. Do your subscribers receive it? Why not?

See? You all can now write a little chat application using just two command-line programs. Neither of you needs to know the other person's IP address. You both need to know the broker and agree on a topic.

A topic is just a name used to distribute messages. We often use slashes to organize topics, much as we organize files into directories. But we do not need to create a topic before publishing to it, and subscribing to `demo/alice-bob` does not automatically subscribe us to its subtopics.

## 3. What if nobody is listening?

Let us do a small experiment. This time use a topic of your own, to avoid interfering with the experiments of others. In the following commands, replace `myname` with your actual Unix username.

Stop any subscriber you have running on this particular topic. Publish a message first:

```sh
mosquitto_pub -h localhost -t lab/myname/updates -m "MQTT works!"
```

Only after the publisher has exited, subscribe:

```sh
mosquitto_sub -h localhost -t lab/myname/updates
```

Do you receive the message you published earlier? (We assume this is a fresh topic.) You can wait, but nothing should happen. Stop the subscriber with Ctrl-C.

Usually, if there are no interested clients and no relevant persistent sessions or retained messages, the broker has no reason to keep the message. MQTT topics are not chat rooms with a history of all the messages ever published to them.

But imagine a temperature sensor again. We would like to know its last reading immediately when we subscribe, without having to wait for the next measurement.

MQTT has a little feature for this purpose. Try publishing the message with the `-r` (retain) option:

```sh
mosquitto_pub -h localhost -t lab/myname/updates -m "MQTT works!" -r
mosquitto_sub -h localhost -t lab/myname/updates
```

Ah, this time you should receive the message immediately! The broker remembers the last retained message for that topic and can deliver it to new subscribers. It is not a history of messages: a new retained message replaces the previous one.

Stop the subscriber and remove your retained message by publishing an empty retained message:

```sh
mosquitto_pub -h localhost -t lab/myname/updates -r -n
```

## 4. A few words about Quality of Service

MQTT provides three levels of Quality of Service (QoS):

- QoS 0 — *at most once*. A message is sent without an MQTT-level acknowledgement. It may be lost, for example if the connection breaks.
- QoS 1 — *at least once*. Acknowledgements and retransmission are used. A message may be delivered more than once.
- QoS 2 — *exactly once*. An additional exchange of packets is used to avoid duplicate delivery of an individual MQTT publication on that link.

Let us simulate a temperature sensor. In one terminal (again, replace `myname` with your username):

```sh
mosquitto_sub -h localhost -t lab/myname/sensor/temp -q 2
```

And in the other:

```sh
mosquitto_pub -h localhost -t lab/myname/sensor/temp -m "20°C" -q 0
mosquitto_pub -h localhost -t lab/myname/sensor/temp -m "21°C" -q 1
mosquitto_pub -h localhost -t lab/myname/sensor/temp -m "22°C" -q 2
```

All three messages will probably arrive. So what was the difference? To see what the programs are doing underneath, try the same commands with the `-d` (debug) option added to the publisher. Look for `PUBLISH`, `PUBACK`, `PUBREC`, `PUBREL` and `PUBCOMP`. Which of these do you see at each QoS level?

(Note: the publisher and the broker negotiate delivery separately from the broker and the subscriber. The QoS used to deliver a message to a subscriber cannot exceed either the QoS of the publication or the granted QoS of the subscription.)

Q. Would you use the same QoS for a sensor which publishes a temperature every second and for a message that asks a device to perform an important operation?

QoS is not the same thing as retaining a message. Nor does QoS alone make an application reliable in all circumstances; for example, it does not guarantee that an application has acted upon a message.

Now you know enough MQTT to play our little game. Stop your practice subscribers with Ctrl-C.

## 5. MQTT Quest

Welcome, Agent.

There are secret rooms hidden somewhere on our MQTT broker. There is a question waiting for you in each room. Your mission is to find your way from the first room to the final one, and to let us know that you have arrived.

Fortunately, you have been studying Network Programming for a whole semester. Most of the questions should sound familiar to you.

Your journey begins here:

```sh
mosquitto_sub -h localhost -p 1883 -t quest/start
```

You may need to wait a few seconds. The questions are published approximately every ten seconds. Read the question carefully. Its answer is the name of the next room.

Suppose the answer to some question was `banana`. Then you would stop your current subscriber with Ctrl-C and subscribe to:

```sh
mosquitto_sub -h localhost -p 1883 -t quest/banana
```

(Of course, I don't remember teaching you anything about bananas in our classes.)

The topic names in this game are case-sensitive. Use lowercase letters, or digits if the answer is a number. Use the short name of the answer, without spaces. If no message arrives after a complete publishing cycle, check your spelling or try another answer. A wrong topic does not give you an error; the broker simply has no message for you there.

You can also ask `mosquitto_sub` to exit automatically after receiving one message with `-C 1`. Try it if you like, but when you reach the final room, keep your subscriber running until you see the instructions (you may also see other agents' sign-ins).

Please visit the rooms in order and don't tell the agents next to you the answers. And please don't publish to the game topics until the final room asks you to do so. We are playing on a shared broker; don't spoil the game for others.

## 6. The final room

You'll know when you have reached the final room. You will be asked to publish your codename there.

Keep your subscriber running and use the second terminal to publish:

```sh
mosquitto_pub -h localhost -t quest/ANSWER -q 1 -m "Agent YOURNAME has arrived"
```

Replace `ANSWER` with the name of the final room (the answer to the last question), and `YOURNAME` with your GitHub username. Leave the rest of the message as it is. Do not retain your sign-in.

You should see your sign-in in your subscriber's terminal. There is also a subscriber on our side which records the names of agents who have arrived. This is how we shall know you have completed your mission.

That's it. Congratulations, Agent!

## 7. After you have finished the game

There is one more thing about MQTT topics which I have deliberately not told you about until now.

A subscriber does not always have to specify one exact topic. It can use *wildcards* in a topic filter. For example, `+` matches exactly one level of a topic, and `#` matches zero or more remaining levels. The `#` wildcard must be at the end of the filter, occupying a whole level.

Try this with our practice topics, not with the game (other agents may still be playing). In one terminal:

```sh
mosquitto_sub -h localhost -t 'lab/myname/+' -v
```

In another terminal, publish to these two topics (using your own username in both terminals):

```sh
mosquitto_pub -h localhost -t lab/myname/one -m "one"
mosquitto_pub -h localhost -t lab/myname/one/two -m "two"
```

Which message do you receive? Now stop the subscriber and try again with:

```sh
mosquitto_sub -h localhost -t 'lab/myname/#' -v
```

Publish the same two messages again. What changed?

(Note: keep the quotes around the topic filters so that the shell passes them to the program. Wildcards are for subscriptions, not for the topics to which you publish.)

Now you probably see why I didn't tell you about this feature before the game. (: 

If you ever need to experiment with MQTT again, you now know how to do it with just two little Unix programs. And if you want to have a broker on your own computer, Mosquitto is free software. There are also MQTT libraries for many programming languages, so you need not start a command-line program from your applications.

For more information, you can read `man mosquitto_pub` and `man mosquitto_sub`.

I hope you enjoyed our last lab.
