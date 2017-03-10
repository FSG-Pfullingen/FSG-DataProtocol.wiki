#Quickstart:

To see more see the [Examples](https://github.com/GQDeltex/FSG-DataProtocol/Examples/) section.

## Sender Quickstart:
     import FSGDP
     
     Sender = FSGDP.sender() # standart pins and timing
     Sender.send("Hello World!")
     Sender.close_connection()
     
## Receiver Quickstart:
     import FSGDP
     
     Recv = FSGDP.receiver() # again, standart pins and timing
     Recv.receive() # Receive until EOL / '\n' is received
     Recv.make_HR() # Print to the Console
     Recv.close_connection()
