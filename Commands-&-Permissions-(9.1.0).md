### Commands without Permissions
* `/ticket`, `/ticket help` - (no permission) - Display a list of commands <br>
* `/admin360 help` - (no permission) - Display a list of commands <br>
* `/admin360` - (no permission) - Display Admin360 information

<hr>

### Player Commands (admin360.player.*)
[]: Optional; <>: Compulsory <br>
* `/ticket create [details]` - (admin360.player.basic) - Create a new request. <br>
* `/ticket cancel` - (admin360.player.basic) - Cancel your request. <br>
* `/ticket status` - (admin360.player.status) - Query your request status. <br>
* `/ticket stats` - (admin360.player.stats) - View request statistics. <br>
* `/ticket yes` - (admin360.player.basic) - Feedback: Upvote a service. <br>
* `/ticket no` - (admin360.player.basic) - Feedback: Downvote a service.

<hr>

### Staff Commands (admin360.staff.*)
[]: Optional; <>: Compulsory

**STEP 1: Choosing a ticket**
* `/ticket list` - (admin360.staff.basic) - Display a list of pending requests. A handy tool for `/ticket select`.
* `/ticket select <name>` - (admin360.staff.basic) - Hand-pick a request from the queue, often based on the info from `/ticket list`.
* `/ticker next` - (admin360.staff.basic) - Proceed to process the next request in the queue. Good for those who are indecisive.
[2 options here: You either pick one or do the next one.]

**STEP 2: Processing a ticket**
* `/ticket tp` - (admin360.staff.teleport) - Teleport to the player who opened the ticket that you are processing
* `/ticket info` - (admin360.staff.info) - Retrieve the details about the ticket that you are processing
[Use other plugins for the communication part. e.g., `/msg`, `/reply`, etc.]

**STEP 3: Making a decision**
* `/ticket transfer <name>` - (admin360.staff.transfer) - Transfer the ticket to another staff if it can only be resolved by staff of a senior rank.
* `/ticket drop` - (admin360.staff.drop) - Drop or abandon the ticket, maybe because the one who opened the ticket asked silly questions or raised unreasonable requests. This can avoid receiving a revenge rating from some bad guys.
* `/ticket close` - (admin360.staff.basic) - Close and done-mark the ticket.
[3 options here: You either redirect the ticket to someone else, drop it or close it.]

**Removal Tools**
* `/ticket purge [type]` - (admin360.staff.purge) - Remove all tickets in a particular stage.
Possible type: pending, attending, completing, all
* `/ticket delete <name>` - (admin360.staff.delete) - Delete silently a target from all stages regardless of his/her ticket status.

**Honor Points System**
* `/ticket hpstats [name]` - (admin360.staff.hpstats) - Display honour points statistics.
* `/ticket hptop [#]` - (admin360.staff.hptop) - Display honor points leaderboard.
* `/ticket history [#]` - (admin360.staff.history) - Print honor points history. This can also be used as ticket history.
* `/ticket hpreset <name>` - (admin360.staff.hpreset) - Reset all records of a particular staff. It will also affect his or her records in /ticket history.

**Reload Config**
* `/admin360 reload` - (admin360.staff.reload) - Reload the config file.

<hr>

### Special Remarks
These permissions are not given to any user groups by default. You have to add them to the suitable permission group(s) by yourself. Admin360 will recognise those who have the permission `admin360.staff.basic` as staff when they join the server.

To prevent boosting, your staff with permission `admin360.staff.basic` will not be allowed to use the command `/ticket create` by default. This is a hard-coded anti-exploit mechanism. 

<hr>

This project is released under the [MIT License](https://opensource.org/license/mit/).