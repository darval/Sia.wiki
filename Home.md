## Main net test site
Although this software is still being developed, there is usually a test site running on the main net.  You can point your mining client at tcp+stratum://stratum.darval.works:3333
You currently must set the user to a valid saicoin wallet address.  Password is ignored.
You can view the clients connected at: http://www.darval.works

# Note: There is now account tracking and internal accounts for all miners.  Payouts are currently manual. This is still early days, so bugs and other errors can still cause lost contributions.

Marlin Example: 

    ./marlin -H stratum.darval.works:3333 -u YourAddress.YourWorker -I 20 -v

## Status
I am adding this section to try to keep any interested informed of progress I am making.  It is never as quick as any of us want, but there is usually progress of some sort to report.  I will try to keep the updates at a weekly pace.

**Nov 25, 2017** - Updated the server with the latest software.  We now track and distribute block rewards to internal accounts which can be viewed with the client command.  Payouts from the internal accounts are still manual.  The payout scheme is proportional which is not a good scheme (pool hopping defeats it) but it is in place until something else can replace it.

**Nov 19, 2017** - Cleaned up a bunch of minor, but annoying, issues which caused the db layer to incorrectly record (or miss) recording some shift info.  This would be critical once we start using that information to pay miners for their contributions.  Still appear to have either a memory leak, or just need a much larger working set than before tho.

**Nov 14, 2017** - We found out first block last night.  The nice hash we rented on the weekend is still running and found block 131753.  If you look at the arbitrary data in the explorer [here](https://explore.sia.tech/block.html?height=131753) and decode the base64 encoded data into ascii, you will see _Darval's Test Pool_ in there.

**Nov 12, 2017** - Cleaned up a lot minor little issues and unlike last weekend, it actually managed to run for a few days.  There is still at least one minor problem (or two) and I am not sure whether they are in the code, or whether it is caused by bad data from previous versions.  It is able to run without noticible errors with nice hash pounding it.

**Nov 5, 2017** - Managed to finish the database changes this weekend and it "appears" to be working.  I am currently testing with a nice hash to see if that breaks it.  I moved to an approach which the majority of the database activity is an insert and all the quick activity is done in memory.  Since I now write to the database on a 10 minute interval (or a block if we find one), this should be much more scalable.
_siac pool clients_ command still needs some work, but the pool is currently up and running.

**Oct 29, 2017** -  Last week I introduced my first attempt at storing the data in a persistent database (sqlite3).  This worked but it quickly became apparent that the current approach is not scalable.  My attempt this weekend reduced the number of errors by an order of magnitude, but didn't remove the problem. I am sure everyone trying to write a pool has learned the same thing so I am currently rethinking both the approach and schema used.  This may mean no externally visible changes until I get something I think is more scalable than what I currently have.