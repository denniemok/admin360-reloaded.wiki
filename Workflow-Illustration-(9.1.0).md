Left Window: PPT_T (Player)
Right Window: xWindwalker (Staff)

![](https://proxy.spigotmc.org/285b7eeb769930dae575bd658bd462b2afac6b4d?url=https%3A%2F%2Fi.imgur.com%2FkSNRrC0.gif)

<hr>

## hi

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

### Internal Mechanics

1. Admin360 uses 4 major stages (i.e., status) and data structures (i.e., queue and list) to administer requests:

- Pending: The Pending Queue holds all Pending Requests that await processing (i.e., not attended to by staff).
- Attending: The Attending List holds all Attending Requests that are currently in progress (i.e., attended to by staff).
- Completing: The Completing List holds all Closed Requests that await user review (i.e., feedback not received).
- Completed: Completed requests are not managed in Memory. Instead, they exist in the database so all historical entries there can be referred to this stage.

2. The first 3 stages are managed completely in Memory and in a real-time manner, while completed requests are saved to the database for statistical and logging purposes.

3. Incomplete requests will be voided on server restart.

4. Incomplete requests will be voided on player leave. When a player leaves the server, he or she will be removed entirely from the request system regardless of his or her ticket's in-memory status.

- What Admin360 does is manage the transition between these stages.
- When a ticket is created, the request is added to the Pending Queue.
- When a staff attends to the request, it is moved from the Pending Queue to the Attending List, hence the status transition from Pending to Attending.
- When the ticket closes, the request is removed from the Attending List and added to the Completing List, hence the status transition from Attending to Completing.
- Once a review is received, the request is removed from the Completing List and saved to the database. At this stage, the request is considered Completed.

5. When a player joins the server, if he or she has the permission "admin360.staff.basic", he or she will be added to the Staff List to receive staff-wide notifications.

6. It's so hard for me to explain everything here. Just give it a try, you will know how it works eventually!

<hr>

This project is released under the [MIT License](https://opensource.org/license/mit/).