## Chatting System:
•  **Sending Messages**: This feature allows users to send text messages to other users. When a message is sent, it is stored in the database along with the sender's and receiver's information and the message content.

•  **Retrieving Messages**: This feature enables users to retrieve all the messages sent and received between them and others. The messages are retrieved in chronological order, with all relevant details of each message displayed.

________________________________________
## Email Notification Feature:
The feature added to this application is the ability to send email notifications. Using the `nodemailer` library, the application can automatically send emails to users. A Gmail account is used to send the emails. 

This feature allows the application to communicate directly with users via email, enhancing user engagement and providing an effective way to inform them about updates.

________________________________________
## Barter  (Barter Transactions)
**Description**:
The Barter API allows users to make CRUD Operations on barter requests by exchanging one item for another. It shares a similar structure to the Rental API with key differences focused on managing barters:

**Controller**: Manages the logic of creating barter transactions, checking availability of both items involved in the barter, and responding with a success message.

**Middleware**: The creation_rentals_validation.js file also validates barter data, ensuring that both the rental item and barter item are available for trade.

**Service**: The service layer in creation_rentalsService.js handles the actual insertion of barter transactions into the database.

### Security Features:

**User Privacy and Data Security**: Barter transactions ensure privacy by validating both the renter and the items involved. Sensitive data is stored securely and not exposed in any responses.
**Error Handling and Logging**: Similar to the rental process, errors are handled efficiently and logged for tracking and troubleshooting.

________________________________________
