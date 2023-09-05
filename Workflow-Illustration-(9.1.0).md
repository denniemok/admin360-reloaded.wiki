Left Window: PPT_T (Player)
Right Window: xWindwalker (Staff)

![](https://proxy.spigotmc.org/285b7eeb769930dae575bd658bd462b2afac6b4d?url=https%3A%2F%2Fi.imgur.com%2FkSNRrC0.gif)

<hr>

### Step 1: Creating Tickets (Player-In-Action)
Suppose a player, named Amy, opens a ticket using `/ticket create [details]`. Her request is then added to the Pending Queue following the principle of "First come, first serve".

At this stage, Amy can:
- Cancel her ticket using `/ticket cancel`.
- Check her ticket status using `/ticket status`.

<hr>

### Step 2: Picking Tickets (Staff-In-Action)
Suppose a staff, named David, proceeds to attend to the next help request in the Pending Queue using `/ticket next`.

Assume Amy's ticket is at the head of the queue. Her request is then removed from the Pending Queue and added to the Attending List.

Apart from `/ticket next`, David can:
- Manually pick a ticket from the Pending Queue using `/ticket select <name>` based on the info from `/ticket list`. <br>

[2 options here]

<hr>

### Step 3: Processing Tickets (Staff-In-Action)
David is then teleported to Amy's location by Admin360. Note that Admin360 does not provide a chat channel function. Your staff will have to make use of existing tools on the server to help their assigned clients before closing the case, e.g., using `/msg` in-game.

At this stage, David can:
- Teleport to Amy using `/ticket tp`.
- Retrieve information on Amy's ticket using `/ticket info`.

<hr>

### Step 4: Closing Tickets (Staff-In-Action)
After all the conversations, David closes (done-marked) the case using `/ticket close`. At this moment, Amy's request is removed from the Attending List and added to the Completing List.

By following this simple workflow, your staff are able to process tickets one by one and exercise their discretion case-by-case.

Apart from `/ticket close`, David can:
- Use `/ticket transfer <name>` to transfer the ticket to another staff if he is not able to handle it.
- Use `/ticket drop` if Amy's request is unreasonable. <br>

[3 options here]

<hr>

### Step 5: Giving Feedback (Player-In-Action)
To ensure service quality, Amy is asked to give a review regarding her service experience. David receives an honour point because Amy upvotes his service by typing `/ticket yes`. A Green Creeper Firework is launched right at David's location to congratulate him.

Apart from `/ticket yes`, Amy can:
- Use `/ticket no` to give David a bad rating if he isn't helpful at all. <br>

[2 options here]

<hr>

### Special Remarks

1. Technically, there are 4 kinds of ticket status:<br>
**In Queue:** The ticket is still in the queue, waiting to be processed. <br>
**In Progress:** It is when a staff is attending the request. <br>
**Awaiting Feedback:** It is when the ticket is closed, but the player still hasn't given any feedback. <br>
**Completed:** Everything is done. The details of that ticket will be stored as a historical record in the database, i.e., `/ticket history`.


2. When a player leaves the server, he/she will be removed from the system even if his/her tickets are in any of the statuses (except for the completed tickets).


3. When a player joins the server, if he/she has the permission `admin360.staff.basic`, then he/she will receive staff notifications.


4. It's so hard for me to explain everything here. Just give it a try, then you will know how it works!

<hr>

This project is released under the [MIT License](https://opensource.org/license/mit/).