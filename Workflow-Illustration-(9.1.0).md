Left Window: PPT_T (Player) | Right Window: xWindwalker (Admin)

![](https://proxy.spigotmc.org/2cb65dc75f32498eb27726713d49e921e8b6377a?url=https%3A%2F%2Fi.imgur.com%2FoVac8QS.gif)

<hr>

### Step 1: Creating Tickets (Player-In-Action)
Suppose a player, named Amy, opens a ticket using `/ticket create [details]`. Her request is then added to the Pending Queue with respect to the "First come, first serve" principle.

At this stage, Amy can:
- Cancel her ticket using `/ticket cancel`.
- Check her ticket status using `/ticket status`.

<hr>

### Step 2: Picking Tickets (Staff-In-Action)
Suppose a staff, named David, proceeds to attend to the next help request in the Pending Queue using `/ticket next`.

Assume Amy's ticket is at the head of the queue. Her request is then moved from the Pending Queue to the Attending List.

Apart from `/ticket next`, David can:
- Manually pick a ticket from the Pending Queue using `/ticket select <name>` based on the info from `/ticket list`.

<hr>

### Step 3: Processing Tickets (Staff-In-Action)
David is then teleported to Amy's location by Admin360.

Note that Admin360 does not provide a chat channel function. Staff will have to make use of available tools on the server to help the requesters out, e.g., using `/msg` in-game.

At this stage, David can:
- Teleport to Amy using `/ticket tp`.
- Retrieve information on Amy's ticket using `/ticket info`.

<hr>

### Step 4: Closing Tickets (Staff-In-Action)
After all the conversations, David closes (done-marked) the case using `/ticket close`. Amy's request is then removed from the Attending List and added to the Completing List. 

By following this simple workflow, your staff are able to process tickets one by one and exercise their discretion case-by-case.

Apart from `/ticket close`, David can:
- Use `/ticket transfer <name>` to transfer the ticket to another staff if he is not able to handle it.
- Use `/ticket drop` if Amy's request is unreasonable.

<hr>

### Step 5: Giving Feedback (Player-In-Action)
To ensure service quality, Amy is asked to give a review regarding her service experience.

Suppose Amy upvotes David's service using `/ticket yes`. Her request is then removed from the Completing List and added to the database.

David receives an honour point with a Green Creeper Firework launched right at his location to congratulate him.

Apart from `/ticket yes`, Amy can:
- Use `/ticket no` to give David a bad rating if he isn't helpful at all.

<hr>

This project is released under the [MIT License](https://opensource.org/license/mit/).