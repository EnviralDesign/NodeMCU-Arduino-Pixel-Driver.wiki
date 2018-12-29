The device will respond to udp packets with bytes in this format (OPCODE of 200 == Poll) :

| 1-20 | 21 |
|---|---|
|EnviralDesignPxlNode| 200 |



The full Byte string to send over UDP to poll devices would look like this:

69,110,118,105,114,97,108,68,101,115,105,103,110,80,120,108,78,111,100,101,200