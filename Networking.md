Client interact with simulation via 2 different channels for video and control.
- video default port is `44209`
- control default port is `44210` 

### Packets structure

All packets are `TCP/IP`. Data length is equal to 0 when packet doesn't have data. Data length is in little endian.  
**IMPORTANT Video request packet is only 1 byte long, it is just packet type byte!**

| Packet type | Packet flag | Data length as int32 | Data |
| ----------- | ----------- | -------------------- | ---- | 
| 1 byte      | 1 byte      | 4 bytes              | n bytes |

### Simulation control

This channel is responsible for controlling simulation: steering the robot, recording data etc. Not all packets include data so see [packets structure](#packets-structure). All data is in JSON format. All packets types are listed in the table below.

Packet type bytes are groped by activity they are connected with:
- `0x00` to `0x9F` none 
- `0xA0` to `0xAF` **motors**
- `0xB0` to `0xBF` **sensors**
- `0xC0` to `0xCF` **simulation**
- `0xD0` to `0xDF` **data** (e.g. recording robot position)
- `0xE0` to `0xEF` none
- `0xF0` to `0xFF` none

| Byte | Abbreviation | Description | JSON from client | JSON from server | Working |
| ---- | ------------ | ------------| ---------------- | ---------------- | ------- | 
| `0xA0` | [SET_MTR](#set_mtr) | Sets motor power | ```{FL, FR, ML, MR, B}``` |  | Yes
| `0xA1` | [ARM_MTR](#ARM_MTR) | Arms motors |  |  | 
| `0xA2` | [DISARM_MTR](#DISARM_MTR) | Disarms motors |  |  | 
| `0xA3` | [SET_CONTROL_MODE](#SET_CONTROL_MODE) | Sets control mode | `mode` |  | 
| `0xA4` | [SET_ACRO](#SET_ACRO) | Sets Acro mode values | `{rot_speed, vel}` |  | 
| `0xA5` | [SET_STABLE](#SET_STABLE) | Sets Stable mode values | `{rot, vel}` |  | 
| `0xB0` | [GET_SENS](#get_sens) | Gets sensors read outs	|  | `{accel, gyro, baro}` | Yes
| `0xB1` | [GET_DEPTH](#GET_DEPTH) | Requests depth texture |	 | `{depth}` | Yes
| `0xB2` | [GET_DEPTH_BYTES](#GET_DEPTH_BYTES) | Requests depth texture |	 | `binary data` | Yes
| `0xB3` | [GET_VIDEO_BYTES](#GET_VIDEO_BYTES) | Requests video frame |	 | `binary data` | Yes
| `0xC0` | [SET_SIM](#set_sim) | Sets simulation options | `{quality}` |	 |
| `0xC1` | [ACK](#ack) | Acknowledgement |  |  | Yes
| `0xC2` | [GET_ORIEN](#get_orien) | Gets Okon’s orientation |  | `{pos, rot}` | Yes
| `0xC3` | [SET_ORIEN](#set_orien) | Sets Okon’s orientation |	`{pos, rot}` |  | Yes
| `0xC4` | [RST_SIM](#rst_sim) | Resets simulation |  |  | Yes
| `0xC5` | [PING](#ping) | Sends ping to server |	`{timestamp, ping}` | `{timestamp, ping}` | Yes
| `0xC6` | [GET_CPS](#get_cps) | Requests checkpoints state |	 | `[{id,reached},...]` | Yes
| `0xC7` | [HIT_NGZ](#hit_ngz) | Transmits when Okon hits NGZ |	 | `{id}` | Yes
| `0xC8` | [HIT_FZ](#hit_fz) | Transmits when Okon hits FZ |	 | `{id}` | Yes
| `0xC9` | [CHK_AP](#chk_ap) | Checks actionpoint state | `{id}` |  `{active}` | Yes
| `0xD0` | [REC_STRT](#REC_STRT) | Starts recording pos. and dir. | | *Verification?*
| `0xD1` | [REC_ST](#REC_ST) | Stops recording | | |
| `0xD2` | [REC_RST](#_RST) | Resets and clear recording | | |
| `0xD3` | [GET_REC](#GET_REC) | Gets recorded data | | *Array of pos and dir*

---

#### SET_MTR

Packet sets thrusters power and direction. `FL, FR, ML, MR, B` are abbreviations e.g. `FL` `FrontLeft` thruster. Values are in range from `-1.0f` to `1.0f`.  
JSON structure:  
- FL
- FR
- ML
- MR
- B

Example request`{"FL":0.1,"FR":-1.0,"ML":0.1,"MR":0.0,"B":0.008}`

#### ARM_MTR

Packet arms motors. Without being armed, motors will not spin.

#### DISARM_MTR

Packet disarms motors. Without being armed, motors will not spin.

#### SET_CONTROL_MODE

Packet sets robots control mode:
  - `stable` - robot will keep set rotation
  - `acro` - robot will keep set rotation speed
  - `manual` - robot will not correct its rotation

#### SET_ACRO

Packet sets desired rotation speed and velocity in local coordinate system.   
JSON structure:  
- rot_speed
  - x
  - y
  - z
- vel
  - x
  - y
  - z

Example request`{"rot_speed":{"x":0,"y":0,"z":0},"vel":{"x":0,"y":0,"z":0}}`

#### SET_STABLE

Packet sets desired rotation and velocity in local coordinate system.   
JSON structure:  
- rot
  - x
  - y
  - z
- vel
  - x
  - y
  - z

Example request`{"rot":{"x":0,"y":0,"z":0},"vel":{"x":0,"y":0,"z":0}}`

#### GET_SENS

Packet requests current values of on-board sensors (*gyroscope*, *accelerometer* and *barometer*). Values `x, y, z` for *gyroscope* are in degrees.  
JSON structure:
- gyro
    - x
    - y
    - z
- rot_speed
    - x
    - y
    - z
- accel
    - x
    - y
    - z
- angular_accel
    - x
    - y
    - z
- baro 
  - pressure  

Example response `{"gyro":{"x":-9.81e-16,"y":180.0,"z":5.269e-7},"rot_speed":{"x":1.2e-9,"y":1.41e-11,"z":2.282e-11},"accel":{"x":4.0e-16,"y":0.084,"z":-5.37e-17},"angular_accel":{"x":6.2e-11,"y":7.024e-13,"z":1.13e-12},"baro":{"pressure":11115.315}}`

#### GET_DEPTH

Packet requests depth map.
JSON structure:
- depth

Example response `{"depth":"BASE64_DEPTH_IMAGE_STRING"}`

#### GET_DEPTH_BYTES

Packet requests depth map.  
binary data containing JPG/PNG encoded image

#### GET_VIDEO_BYTES

Packet requests video frame.  
binary data containing JPG/PNG encoded image

#### GET_ORIEN

Packet requests current orientation of the robot (*rotation* and *position*). *Position* values are in simulation's world coordinates.
JSON structure:
- rot
    - x
    - y
    - z
- pos
    - x
    - y
    - z

Example response `{"rot":{"x":0.0,"y":0.0,"z":0.0},"pos":{"x":-1.2400000095367432,"y":-0.19980505108833314,"z":-2.7100000381469728}}`

#### SET_ORIEN

Packet allows to set *position* and *rotation* of the robot in simulation's world space. *Rotation* values are in degrees.  
JSON structure:  
- rot
    - x
    - y
    - z
- pos
    - x
    - y
    - z

Example request `{"rot":{"x":0.0,"y":0.0,"z":0.0},"pos":{"x":1.0900000095367432,"y":-0.89980505108833314,"z":-2.7100000381469728}}`

#### RST_SIM

Packet restart mission by randomizing Okons orientation and reseting all checkpoints.

#### PING

Packet allows to measure ping between client and simulation. Client sends only own *timestamp* (UNIX time stamp milliseconds) leaving *ping* equal to 0. Server responses with *timestamp* (also UNIX milliseconds) of received packet and value of the ping.  
JSON structure:
- timestamp
- ping

Example response `{"timestamp":637156806029701490,"ping":11}`

#### GET_CPS

Packet allows to retrive all checkpoints state.
JSON structure:  
- Array
    - Object
      - id
      - reached
    - ...

Example response `[{"id":"chk1","reached":true},{"id":"chk2","reached":false}]`

#### HIT_NGZ

Packet send to all clients when Okon swims into No Go Zone.
JSON structure:
- id

Example response `{"id":"NGZ1"}`

#### HIT_FZ

Packet send to all clients when Okon swims into Finish Zone.
JSON structure:
- id

Example response `{"id":"FZ1"}`

#### CHK_AP

Packet allows to checks if Okon is in a given actionpoint.
JSON structure:
- active

Example request `{"id":"AP1"}`  
Example response `{"active":"true"}`

#### SET_SIM

This packet allows to set the compression level of the frame. Value of the *quality* is in range from `0` to `100` (see [settings file](#settings-file)).  
JSON structure

- quality	

#### ACK

ACK packet can help debugging networking. They are sent after each request of the client. *State* tells if last request was OK and *fps* tells last frames per second during last frame.    
JSON structure:
- fps
- state