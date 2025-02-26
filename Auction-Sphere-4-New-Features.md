# New Features
## Messaging System
The fourth iteration of Auction Sphere introduces a messaging system, enabling users to message one another based on products being sold. 

### Sending a message
Conversations are initiated by prospective bidders to sellers corresponding to a product. Prospective bidders can have multiple unique conversations with the same seller across different products. To start a conversation, prospective bidders go to the Product Details page (when logged in) and click the "Message Seller" button. Pressing this message sends a message to the seller with the current logged in user set as recipient, and a message payload of "hi I am interested in your product".  Users can follow up on the interaction in the Message page by clicking the Messages tab in the navigation bar.

### Browsing Messages
Clicking the Messages tab in the navigation bar (only visible if user is signed in) takes the user to the Messages page. This page initially displays a list of conversations the user is involved in (whether a seller, or prospective bidder). Each  conversation card includes the product name and the other party involved, as well as the time sent of the last message and a shortened version of said message. If a message is unread, it will be highlighted red. If the product is less than one day away from reaching the auction deadline, an alarm icon appears next to the product name. Clicking the conversation card opens the conversation chain corresponding to that message. 

### Reading Conversations & Responding
Messages are displayed in chronological order. At the bottom of the conversation chain is a small form where users can write additional messages to contribute to the conversation.

## Notifications
This iteration adds the foundation of a notification system. This systems allows for different processes to trigger notification events that will alert different users depending on predefined relationships to that action. The notification system was written to be reusable for different purposes, and has some notifications built for this iteration.

### Notifications on Add Bid
When a user places a bid, the user who was outbid, and the seller receive a notification informing them of the newly placed bid. Notifications are logged to the notification database.

### Reading notifications
Notifications are accessible to the user from the navigation bar, displaying only unread notifications. Viewing the notification view marks seen notifications as read. Upon reading the notifications, the database is updated to mark the notifications as read.

![](https://github.com/CSC-510-Group-19/Auction-Sphere-4/blob/develop/docs/notifications.PNG)