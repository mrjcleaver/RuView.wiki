Martin's notes on setting up

## Understand the Connections
```
┌─────────────────┐    ┌──────────────────┐    ┌────────────────────┐
│   WiFi Routers  │    │ CSI Wifi Receiver│    │Neural Net Pipeline │      <<< Hardware
│   (Send Wifi)   │──▶│ ESP32 Module(s)  │──▶ │  Cognitum Seed     │
└─────────────────┘    └──────────────────┘    └────────────────────┘
                                                        │
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Dashboard │◄───│  API Services   │◄───│ Pose Estimation │          <<< Services on computer
│   (Frontend)    │    │    Module       │    │     Engine      │              Typically in Docker
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │
                       ┌─────────────────┐
                       │ Configuration   │
                       │   Management    │
                       └─────────────────┘
```

https://github.com/ruvnet/RuView/blob/be4efecbcd9a8f357df07dcc654f363fc774f8fb/plans/phase1-specification/technical-spec.md (Conceptual Outline)


## Open the Laptop's firewall to UDP 5006 traffic
* [[Accept Inbound frames from CSI through Firewall]]
* Later: [[Test for inbound UDP traffic]]


## Sensing Server running in Docker
* http://localhost:3000/ui/index.html (Local RuView sensing server, running on laptop)
* Key end points
** http://localhost:3000/health
** http://localhost:3000/api/v1/nodes


## Cognitum Seed https://169.254.42.1:8443/guide#welcome running 1 app, RuView
<img width="1658" height="533" alt="image" src="https://github.com/user-attachments/assets/40701ff2-f2f5-41ba-9663-49f9439df177" />
* The logs button does nothing on this screen
** https://169.254.42.1:8443/api/v1/status


## ESP32 -> Seed
ESP32s send sensing info to seeds

* [[Flash the ESP32s]]

## Laptop <-> Seed
Seed (how is the sensing server supposed to get data?)

[Ensure traffic reaching sensing server](url)
