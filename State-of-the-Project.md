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