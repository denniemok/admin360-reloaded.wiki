### Commands without Permissions
* `/ticket`, `/ticket help` - (no permission) - Display a list of commands
* `/admin360 help` - (no permission) - Display a list of commands
* `/admin360` - (no permission) - Display Admin360 information

<hr>

### Player Commands (admin360.player.*)
[]: Optional; <>: Compulsory
* `/ticket create [details]` - (admin360.player.basic) - Create a new request.
* `/ticket cancel` - (admin360.player.basic) - Cancel your request.
* `/ticket status` - (admin360.player.status) - Query your status.
* `/ticket stats` - (admin360.player.stats) - View overall statistics.
* `/ticket yes` - (admin360.player.basic) - Feedback: Upvote a service.
* `/ticket no` - (admin360.player.basic) - Feedback: Downvote a service.

<hr>

### Staff Commands (admin360.staff.*)
[]: Optional; <>: Compulsory

**STEP 1: Choosing a Request**
* `/ticket list` - (admin360.staff.basic) - Display a list of requests in the Pending Queue.
* `/ticket select <name>` - (admin360.staff.basic) - Hand-pick a request from the Pending Queue.
* `/ticker next` - (admin360.staff.basic) - Attend to the next request in the Pending Queue.

[2 options here: You either pick one or do the next one.]

**STEP 2: Processing a Request**
* `/ticket tp` - (admin360.staff.teleport) - Teleport yourself to the requester.
* `/ticket info` - (admin360.staff.info) - Retrieve information of the request.

[Use other plugins for the communication part. e.g., `/msg`, `/reply`, etc.]

**STEP 3: Making a Decision**
* `/ticket transfer <name>` - (admin360.staff.transfer) - Transfer the request to another staff member.
* `/ticket drop` - (admin360.staff.drop) - Drop the request, especially useful for barring unreasonable requests.
* `/ticket close` - (admin360.staff.basic) - Close and done-mark the request.

[3 options here: You either redirect the ticket to someone else, drop it or close it.]

**Removal Tools**
* `/ticket remove <name>` - (admin360.staff.remove) - Remove silently a target from all stages regardless of status.
* `/ticket purge [stage]` - (admin360.staff.purge) - Remove all requests of a particular stage.

[Possible stages: pending (default), attending, completing, all]

**Honor Points System**
* `/ticket hpstats [name]` - (admin360.staff.hpstats) - Display honour points statistics.
* `/ticket hptop [line]` - (admin360.staff.hptop) - Display honour points leaderboard.
* `/ticket history [line]` - (admin360.staff.history) - Print honour points history, which can be viewed as ticket history.
* `/ticket hpreset <name>` - (admin360.staff.hpreset) - Reset all history entries of the target.

**Reload Config**
* `/admin360 reload` - (admin360.staff.reload) - Reload the config file.

<hr>

### Special Remarks
These permissions are not given to any user groups by default (except for OPs). You will have to manually add the nodes to any suitable permission group(s) on your server. Admin360 will recognise those who have the permission `admin360.staff.basic` as staff when they join the server.

To prevent boosting, staff with permission `admin360.staff.basic` will be blocked from using the commands `/ticket create` and `/ticket cancel`. This is a hard-coded anti-exploit mechanism. 

<hr>

This project is released under the [MIT License](https://opensource.org/license/mit/).