# payload & handler
These are essentially the same thing. Payloads can function as hubs for other payloads. The simplest payload will have modules that know how to connect to IP addresses and, eventually, dynamically load modules.

# control
Payloads connect back to this for the attacker to control. 

# protocol

Two layers

1) routing level - routes packets between nodes

2) Command and control level - each protocol will be specific to a module
the file access module defines its own protocol, the hub routing messages does not need to know the file access protocol



