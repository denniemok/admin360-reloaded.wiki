1. Admin360 uses 4 major stages (i.e., status) and data structures (i.e., queue and list) to administer requests:

- **Pending**: The Pending Queue holds all Pending Requests that await processing (i.e., not attended to by staff).
- **Attending**: The Attending List holds all Attending Requests that are currently in progress (i.e., attended to by staff).
- **Completing**: The Completing List holds all Closed Requests that await user review (i.e., feedback not received).
- **Completed**: Completed requests are not managed in Memory. Instead, they exist in the database so all historical entries there can be referred to this stage.

2. The first 3 stages are managed completely in Memory and in a real-time manner, while completed requests are saved to the database for statistical and logging purposes.

3. Incomplete requests will be voided on server restart.

4. Incomplete requests will be voided on player leave. When a player leaves the server, he or she will be removed entirely from the request system regardless of his or her ticket's in-memory status.

5. What Admin360 does is manage the transition between these stages.

- **When a ticket is created**, the request is added to the Pending Queue.
- **When a staff attends to the request**, it is moved from the Pending Queue to the Attending List, hence the status transition from Pending to Attending.
- **When the ticket closes**, the request is removed from the Attending List and added to the Completing List, hence the status transition from Attending to Completing.
- **Once a review is received**, the request is removed from the Completing List and saved to the database. At this stage, the request is considered Completed.

5. When a player joins the server, if he or she has the permission "admin360.staff.basic", he or she will be added to the Staff List to receive staff-wide notifications.

6. It's so hard for me to explain everything here. Just give it a try, you will know how it works eventually!

<hr>

This project is released under the [MIT License](https://opensource.org/license/mit/).