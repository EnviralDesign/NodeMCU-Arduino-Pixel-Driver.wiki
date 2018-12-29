### GET, POST, HTTP EndPoints

  - **192.168.1.xxx**
    - HTTP: This home page displays memory use and pin status.
  - **192.168.1.xxx/survey**
    - HTTP: This command returns a visual graph that shows SSID's and their respective signal strength in the eyes of that particular PxlNode.
  - **192.168.1.xxx/getstatus**
    - HTTP: [TODO]
  - **192.168.1.xxx/mcu_info**
    - HTTP: [TODO]
  - **192.168.1.xxx/getframes**
    - HTTP: This command returns a list of several seconds of received frame diagnostic data. Useful to query this right after a stutter, or visual glitch to see where the problem might lie.
  - **192.168.1.xxx/edit**
    - HTTP: This page is where files may be uploaded, intended primarily for uploading / managing sprites.
  - **192.168.1.xxx/mcu_json**
    - GET: When this endpoint receives a GET request it returns information about the device in a JSON formatted string.
    - POST: When the endpoint receives a POST request, it is assumed that the message is a JSON string and will be parsed expecting certain variables.
  - **192.168.1.xxx/play**
    - POST: When the endpoint receives a POST command at this address it's expecting a command structured one of several ways. This can trigger a simple hue shift, or a sprite effect to play.