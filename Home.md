## Main net test site
Although this software is still being developed, there is usually a test site running on the main net.  You can point your mining client at tcp+stratum://209.182.216.47:3333
You currently must set the user to a valid saicoin wallet address.  Password is ignored.
You can view the clients connected at: http://209.182.216.47/clients.html

# Note: There is no accounting, so any hash rate you throw at this is being donated to help test the software

Marlin Example: 

    ./marlin -H 209.182.216.47:3333 -u YourAddress.YourWorker -I 20 -v