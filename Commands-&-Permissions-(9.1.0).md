### General Commands
* `/ticket`, `/ticket help` - (no permission) - Display a list of commands.
* `/admin360 help` - (no permission) - Display a list of commands.
* `/admin360` - (no permission) - Display Admin360 information.
* `/request`, `/helpop` - (no permission) - Aliases of /ticket.

<hr>

### Player Commands (admin360.player.*)
[]: Optional; <>: Compulsory
* `/ticket create [details]` - (admin360.player.basic) - Create a new request.
* `/ticket cancel` - (admin360.player.basic) - Cancel your request.
* `/ticket status` - (admin360.player.status) - Query your request status.
* `/ticket stats` - (admin360.player.stats) - View request statistics.
* `/ticket yes` - (admin360.player.basic) - Feedback: Upvote a service.
* `/ticket no` - (admin360.player.basic) - Feedback: Downvote a service.

<hr>

### Staff Commands (admin360.staff.*)
[]: Optional; <>: Compulsory

**STEP 1: Picking a Request**
* `/ticket list` - (admin360.staff.basic) - Display a list of requests in the Pending Queue.
* `/ticket select <name>` - (admin360.staff.basic) - Hand-pick a request from the Pending Queue.
* `/ticker next` - (admin360.staff.basic) - Attend to the next request in the Pending Queue.

[2 options here: You either pick a request or attend to the next one.]

**STEP 2: Processing a Request**
* `/ticket tp` - (admin360.staff.teleport) - Teleport yourself to the requester.
* `/ticket info` - (admin360.staff.info) - Retrieve details of the request you attended to.

[Use other plugins for the communication part. e.g., `/msg`, `/reply`, etc.]

**STEP 3: Making a Decision**
* `/ticket transfer <name>` - (admin360.staff.transfer) - Transfer the request to another staff member.
* `/ticket drop` - (admin360.staff.drop) - Drop the request, especially useful for barring any unreasonable requests.
* `/ticket close` - (admin360.staff.basic) - Close and done-mark the request.

[3 options here: You either transfer the ticket, drop it or close it.]

**Request Removal**
* `/ticket remove <name>` - (admin360.staff.remove) - Remove silently the target from all stages regardless of status.
* `/ticket purge [stage]` - (admin360.staff.purge) - Remove all requests of a particular stage.

[Possible stages: pending (default), attending, completing, all]

**Honour Point System**
* `/ticket hpstats [name]` - (admin360.staff.hpstats) - Display honour points statistics.
* `/ticket hptop [line]` - (admin360.staff.hptop) - Display honour points leaderboard.
* `/ticket history [line]` - (admin360.staff.history) - Print honour points history, which can be viewed as ticket history.
* `/ticket hpreset <name>` - (admin360.staff.hpreset) - Reset all history entries of the target.

**Config Reloading**
* `/admin360 reload` - (admin360.staff.reload) - Reload the config file.

<hr>

### Important Remarks
These permissions are not given to any user groups by default except for OPs. You will have to manually add the nodes to suitable permission group(s) on your server.

Admin360 registers those having the permission `admin360.staff.basic` to Staff List on server join. If someone is granted the above permission while being online, that user should re-enter the server.

To combat boosting, staff with permission `admin360.staff.basic` are blocked from using `/ticket create` and `/ticket cancel` as a hard-coded policy. 

<hr>

This project is released under the [MIT License](https://opensource.org/license/mit/).