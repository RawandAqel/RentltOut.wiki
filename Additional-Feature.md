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

**Controller**: Manages the logic of barter transactions, checking availability of both items involved in the barter, and responding with a success message.

**Middleware**: validates barter data, ensuring that both the rental item and barter item are available for trade.

**Service**: The service layer in handles the actual operations of barter transactions into the database.

### Security Features:

**User Privacy and Data Security**: Barter transactions ensure privacy by validating both the renter and the items involved. Sensitive data is stored securely and not exposed in any responses.
**Error Handling and Logging**: Similar to the rental process, errors are handled efficiently and logged for tracking and troubleshooting.

________________________________________

## Reminder Notification System: 

This feature periodically checks for upcoming deadlines on active rentals and barters. If an end date is within 24 hours, it sends a reminder notification to the user. The system automates notifications to increase user awareness and ensure smooth and timely exchanges.

const express = require('express');
const router = express.Router();
const db = require('../database/db_connection');

// Function to check for reminders and insert notifications
`const checkReminders = () => {`
    `const queryRentals = ``
        `SELECT r.id, u.id AS user_id, r.end_date `
        `FROM rentals r `
        `JOIN users u ON r.renter_id = u.id `
        `WHERE DATEDIFF(r.end_date, CURDATE()) = 1 `
          `AND r.status = 'approved';`
    ``;`

    `const queryBarters = ``
        `SELECT b.id, u.id AS user_id, b.end_date `
        `FROM barters b `
        `JOIN users u ON b.renter_id = u.id `
        `WHERE DATEDIFF(b.end_date, CURDATE()) = 1 `
          `AND b.status = 'approved';`
    ``;`

    // Check rentals
    `db.query(queryRentals, (error, rentals) => {`
        `if (error) return console.error('Error checking rentals for reminders:', error);`

        `rentals.forEach(rental => {`
            `const message = `Reminder: Your rental is due tomorrow. Rental ID: ${rental.id}`;`
            `db.query(`INSERT INTO notifications (user_id, message, created_at) VALUES (?, ?, NOW())`, `
                `[rental.user_id, message], `
                `(error) => {`
                    `if (error) console.error('Error inserting rental notification:', error);`
                `});`
        `});`
    `});`

    // Check barters

    `db.query(queryBarters, (error, barters) => {`
        `if (error) return console.error('Error checking barters for reminders:', error);`

        `barters.forEach(barter => {`
            `const message = `Reminder: Your barter is due tomorrow. Barter ID: ${barter.id}`;`
            `db.query(`INSERT INTO notifications (user_id, message, created_at) VALUES (?, ?, NOW())`, `
                `[barter.user_id, message], `
                `(error) => {`
                    `if (error) console.error('Error inserting barter notification:', error);`
                `});`
        `});`
    `});`
`};`

// Schedule reminders to check every 20 seconds

`setInterval(checkReminders, 20000);`

// Route to manually trigger reminders check

`router.get('/test-reminders', (req, res) => {`
    `checkReminders();`
    `res.json({ message: 'Reminder check executed and notifications added if applicable.' });`
`});`

// Route to retrieve notifications for a specific user

`router.get('/notifications/:user_id', (req, res) => {`
    `const userId = req.params.user_id;`
    `db.query(`SELECT * FROM notifications WHERE user_id = ?`, [userId], (error, results) => {`
        `if (error) {`
            `return res.status(500).json({ error: 'Failed to retrieve notifications' });`
        `}`
        `res.json(results);`
    `});`
`});`

`module.exports = router;`
