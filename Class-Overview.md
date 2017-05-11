# Classes with functions:
* class Sender (object)
 * __init__(data_pin=13, clock_pin=15, time_duration=0.005)   
   Initializes the Sender (configuring the GPIO-Ports)
 * send_data(data, duration)   
   Sends one bit (High / Low)
 * send(eingabe='', adress='')    
   Sends given string or prompt user input when no string is given
 * send_file(file_location, adress)   
   Sends a the file at 'file_location'
* class receiver (object)
 * __init__(data_pin=16, clock_pin=18)   
   Initializes the Receiver (configuring the GPIO-Ports) and resets the receive buffer
 * receive()    
   Receives the data from the Connection, either until a stop character (255) is received or until you press Ctrl^C to stop it
 * make_hr(input_list=self.daten)    
   Prints the Received Data as ASCII-Text to the console
 * write_to_file(target_file)    
   Writes the Received Data to a file at 'target_file'
* function close_connection()   
  Closes the connection (cleans the GPIO-Ports)
