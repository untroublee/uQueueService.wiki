# uQueueService Methods
## .new(queueParams : {}) -> `Queue`
Creates a new `Queue` object. 
## :GetTeleportData() -> `any`
## :GetQueueById(id : string | number) -> `Queue`
Will get a `Queue` by its id provided in the params at creation. Returns nil if queue is not found.
## :GetQueues() -> `{}`

# Queue Methods
## :AddPlayer(plr : Player) -> boolean
## :RemovePlayer(plr : Player) -> boolean
## :Teleport() -> ()
## :Destroy() -> ()
# Queue Properties
## queued
A table containing every player inside of the queue.
## Do not edit:
### _uniqueId