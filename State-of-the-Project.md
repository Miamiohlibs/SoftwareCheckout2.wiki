# Update: 2021-05-04

Current best branch: v2

In the past week I've been focusing on:
* getting an app that will actually update Adobe upon `restart` (it does!) 
  * app.js calls adobeService
    * adobeService uses AdobeRepo to get current entitlements
    * adobeService uses LibCalRepo to get current reservations
    * adobeService uses AdobeRepo to revoke outdated entitlements & add new ones
* logging using winston (implemented in `services/logger.js`)
* started work on converting emails to authoritativeEmails (ie uniqId+@miamioh.edu)
    * `models/EmailConverterApi` has functionality to convert emails 
    * `services/emailConverterService has a pseudocode outline for what happens in the app
    * in between will be repos for both the emailConverterApi and the database layer
* I've gotten set up with access to our AWS documentDb instance -- I can connect via MongoDB Compass but have not tried connecting via Node.

## What's next? 
* getting Docker working / learning how to connect to the Docker instance of mongo and how to work with both the docker/mongo and real-life AWS database instances
* we have a docker-composer file, but not a Dockerfile; I expect we need one of those, right?
* I've gotten the API keys for Jamf, so once we've got the Adobe version working with email correction, I'll start working on our developing the code for Jamf.

## Questions for Jerred:
* as always, how does the code look? 
* still trying to figure out what to do with the stray classes; where to put them? 

# Update: 2021-04-28

Current best branch: v2

In the past week, I've focused on four things:
* reorganizing the overall folder structure to use the repository-service-model architecture
* breaking the previous AdobeUserMgmtApi class into to two part: models/AdobeApi and repositories/AdobeRepository
* writing unit tests, including mocks and spies, for the Adobe classes
* writing models/LibCalApi and tests for it too

Overall, it's gone pretty well, though a lot of slowness in learning how to use mocks and spies effectively. 

## What's next?
* working on the LibCalRepository and the AdobeService
  * LibCalRepository will contain methods called by all of the vendor-specific services
  * AdobeService will call on LibCalRepo and AdobeRepo methods to fetch, compare, and update Adobe Data
  * AdobeService will be the model for services for future vendors

## Questions for Jerred: 
* any suggestions about the restructuring or the main new files:
  * models/AdobeApi
  * repositories/AdobeRepository
  * models/LibCalApi
* I have a bunch of “little” classes like the Throttle and Utils — I wonder where things like that ought to live. Currently, they are still in “classes” but I’m sure they’ll want to move.