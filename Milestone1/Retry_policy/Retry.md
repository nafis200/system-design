
# 1. Retry
# 2. Timeout
# 3. BackOff

Why Retry Policy Need

Creah Failure: Process stopped node is no longer responding


Omission Failure: Server live, Communication is unreliable

Request 1 --> x
Request 2 --> ok
Request 3 --> x


Temporal Failure : Live too slowly

Some question Answer for retry policy:

 - should I retry?
 - How many Times retry?
 - how long should I wait?
 - should I increase the waiting time?


 Policy No retry: 


