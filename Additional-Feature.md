## Chatting System:
•  **Sending Messages**: This feature allows users to send text messages to other users. When a message is sent, it is stored in the database along with the sender's and receiver's information and the message content.

•  **Retrieving Messages**: This feature enables users to retrieve all the messages sent and received between them and others. The messages are retrieved in chronological order, with all relevant details of each message displayed.
```javascript 
const express = require('express');
const mysql = require('mysql2');
const router = express.Router();
const connection = require('../database/db_connection'); // تأكد من تحديث المسار المناسب

// إرسال رسالة
router.post('/send', (req, res) => {
    const { sender_id, receiver_id, message } = req.body;

    const insertQuery = 'INSERT INTO messages (sender_id, receiver_id, message) VALUES (?, ?, ?)';
    
    connection.execute(insertQuery, [sender_id, receiver_id, message], (err, results) => {
        if (err) {
            console.error(err);
            return res.status(500).json({ message: 'Error saving message' });
        }
        res.status(201).json({ message: 'Message sent successfully', message_id: results.insertId });
    });
});

// استرجاع الرسائل
router.get('/history/:userId', (req, res) => {
    const userId = req.params.userId;

    const selectQuery = `
        SELECT * FROM messages
        WHERE sender_id = ? OR receiver_id = ?
        ORDER BY sent_at ASC
    `;

    connection.execute(selectQuery, [userId, userId], (err, results) => {
        if (err) {
            console.error(err);
            return res.status(500).json({ message: 'Error fetching messages' });
        }
        res.status(200).json(results);
    });
});

module.exports = router;
`````


________________________________________
## Email Notification Feature:
The feature added to this application is the ability to send email notifications. Using the `nodemailer` library, the application can automatically send emails to users. A Gmail account is used to send the emails. 

This feature allows the application to communicate directly with users via email, enhancing user engagement and providing an effective way to inform them about updates.
```javascript 
// emailService.js
const nodemailer = require('nodemailer');
require('dotenv').config();

const transporter = nodemailer.createTransport({
  service: 'gmail',
  auth: {
    user: process.env.EMAIL_USER, // البريد الإلكتروني
    pass: process.env.EMAIL_PASS  // كلمة المرور الخاصة بالتطبيق
  }
});

function sendNotification(userEmail, message) {
  const mailOptions = {
    from: process.env.EMAIL_USER,
    to: userEmail,
    subject: 'Logistics Status Update',
    text: message
  };

  transporter.sendMail(mailOptions, (error, info) => {
    if (error) {
      console.error('Error sending email notification:', error);
    } else {
      console.log('Email sent:', info.response);
    }
  });
}

module.exports = { sendNotification };
 `````

________________________________________
## Reminder Notification System: 

This feature periodically checks for upcoming deadlines on active rentals and barters. If an end date is within 24 hours, it sends a reminder notification to the user. The system automates notifications to increase user awareness and ensure smooth and timely exchanges.

```javascript
const express = require('express');
const router = express.Router();
const db = require('../database/db_connection');

// Function to check for reminders and insert notifications
const checkReminders = () => {
    const queryRentals = `
        SELECT r.id, u.id AS user_id, r.end_date 
        FROM rentals r 
        JOIN users u ON r.renter_id = u.id 
        WHERE DATEDIFF(r.end_date, CURDATE()) = 1 
          AND r.status = 'approved';
    `;

    const queryBarters = `
        SELECT b.id, u.id AS user_id, b.end_date 
        FROM barters b 
        JOIN users u ON b.renter_id = u.id 
        WHERE DATEDIFF(b.end_date, CURDATE()) = 1 
          AND b.status = 'approved';
    `;

    // Check rentals
    db.query(queryRentals, (error, rentals) => {
        if (error) return console.error('Error checking rentals for reminders:', error);

        rentals.forEach(rental => {
            const message = `Reminder: Your rental is due tomorrow. Rental ID: ${rental.id}`;
            db.query(`INSERT INTO notifications (user_id, message, created_at) VALUES (?, ?, NOW())`, 
                [rental.user_id, message], 
                (error) => {
                    if (error) console.error('Error inserting rental notification:', error);
                });
        });
    });

    // Check barters
    db.query(queryBarters, (error, barters) => {
        if (error) return console.error('Error checking barters for reminders:', error);

        barters.forEach(barter => {
            const message = `Reminder: Your barter is due tomorrow. Barter ID: ${barter.id}`;
            db.query(`INSERT INTO notifications (user_id, message, created_at) VALUES (?, ?, NOW())`, 
                [barter.user_id, message], 
                (error) => {
                    if (error) console.error('Error inserting barter notification:', error);
                });
        });
    });
};

// Schedule reminders to check every 20 seconds
setInterval(checkReminders, 20000);

// Route to manually trigger reminders check
router.get('/test-reminders', (req, res) => {
    checkReminders();
    res.json({ message: 'Reminder check executed and notifications added if applicable.' });
});

// Route to retrieve notifications for a specific user
router.get('/notifications/:user_id', (req, res) => {
    const userId = req.params.user_id;
    db.query(`SELECT * FROM notifications WHERE user_id = ?`, [userId], (error, results) => {
        if (error) {
            return res.status(500).json({ error: 'Failed to retrieve notifications' });
        }
        res.json(results);
    });
});

module.exports = router;

`````
