HTTP can also be used to manipulate the GPO's. The device will listen on POST path `/press/bank/{bankNr}/{index}`. Additionally a body can be provided to keep a contact open or closed permanently (until another message is received).

Bodyless messages will auto open after 15 milliseconds (borrowed from the OSC protocol)

The Index number needs to be between [1 and 6].

![Screenshot 2023-02-01 at 16 27 54](https://user-images.githubusercontent.com/4082369/216086268-b28270d2-a5bb-4420-926b-8c0df18cf3a6.png)
