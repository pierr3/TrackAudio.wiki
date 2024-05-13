## Introduction

TrackAudio features a simple interface to allow you to read in real time which stations are transmitting on all the channels you are listening to. This can be useful in the development of a Radio Direction Finder tool, for example.

## Server Interface

TrackAudio run an HTTP server on 0.0.0.0:49080 (see below to change the port). 

## Websocket endpoint and messages

TrackAudio runs a websocket server on `ws://0.0.0.0:49080/ws`

The following packets are available and will be sent by TrackAudio automatically when the relevant event occurs. Upon connection, TrackAudio will immediately send a kFrequencyStateUpdate message with the current status of all frequencies. All frequencies in the WebSocket endpoint are in Hertz

#### Example of kRxBegin message:
- **@type**: the type of the message
- **@value**: the callsign of the station (pilot or ATC) who started transmitting the radio, and the frequency which is being transmitted on
- **JSON**: 
  ```json
  {"type": "kRxBegin", "value": {"callsign": "AFR001", "pFrequencyHz": 123000000}}
  ```

#### Example of kRxEnd message:
- **@type**: the type of the message
- **@value**: the callsign of the station (pilot or ATC) who stopped transmitting the radio, and the frequency which was being transmitted on
- **JSON**: 
  ```json
  {"type": "kRxEnd", "value": {"callsign": "AFR001", "pFrequencyHz": 123000000}}
  ```

#### Example of kFrequencyStateUpdate message:
- **@type**: the type of the message
- **@value**: The state of each frequency being used in VectorAudio, separated in frequencies that are RX, TX, or XC or multiple of those.
- **JSON**: 

```json
{
  "type": "kFrequencyStateUpdate",
  "value": {
    "rx": [
      {
        "pFrequencyHz": 118775000,
        "pCallsign": "EDDF_S_TWR"
      }
    ],
    "tx": [
      {
        "pFrequencyHz": 119775000,
        "pCallsign": "EDDF_N_TWR"
      }
    ],
    "xc": [
      {
        "pFrequencyHz": 121500000,
        "pCallsign": "EDDF_S_GND"
      }
    ]
  }
}
```

#### Example of kTxBegin message:**
- **@type**: the type of the message
- **@value**: the frequencies which are being transmitted on
- **JSON**: 
```json
{
  "type": "kTxBegin",
  "value": {
    "pFrequenciesHz": [123000000, 118000000]
  }
}
```

#### Example of kTxEnd message:**
- **@type**: the type of the message
- **@value**: the frequencies which are being transmitted on
- **JSON**: 
```json
{
  "type": "kTxEnd",
  "value": {
    "pFrequenciesHz": [123000000, 118000000]
  }
}
```

## HTTP Endpoints

**/!\ The HTTP endpoint is deprecated, please use websockets /!\**

The following endpoints are implemented

```bash
GET /* -> returns 'TrackAudio/0.0.0' with the current version string

GET /transmitting -> returns nothing or a comma delimited list of callsigns which are transmitting. Empty if nothing.
GET /rx -> returns a comma delimited packet of each frequency that is currently on RX, see example. Empty if nothing.
GET /tx -> returns a comma delimited packet of each frequency that is currently on TX, see example. Empty if nothing.
```

Examples:
```bash
GET /transmitting -> EJU1652,LSGG_TWR
GET /transmitting -> AFR007
GET /tx -> LFPG_TWR:118.700,LFMN_APP:134.475
GET /rx -> EGLL_N_TWR:118.700
```

## Limitations and notes
- HTTPS is not supported
- WSS is not supported
- Sometimes, TrackAudio may send multiple kRxBegin messages with the same content: while this is being investigated, ensure that your software is able to filter out messages it already received.