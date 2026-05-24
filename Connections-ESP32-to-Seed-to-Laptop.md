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