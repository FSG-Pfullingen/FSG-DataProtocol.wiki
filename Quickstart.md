Install the module just run the setup.py as admin/sudo.

To see more take a look at the [Examples](https://github.com/GQDeltex/FSG-DataProtocol/tree/master/Examples) section.

## Sender Quickstart:
     import FSGDP
     
     Sender = FSGDP.Sender() # standart pins and timing
     Sender.send("Hello World!")
     FSGDP.close_connection()
     
## Receiver Quickstart:
     import FSGDP
     
     Recv = FSGDP.Receiver() # again, standart pins and timing
     Recv.receive() # Receive until EOL / '\n' is received
     Recv.make_hr() # Print to the Console
     FSGDP.close_connection()
