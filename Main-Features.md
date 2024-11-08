## Rental API (Rentals Management)
**Description:**
The Rental API manages all rental-related actions(CRUD operations), by example including creating rental requests, validating input data, and ensuring that the requested items are available. It focuses on both functionality and security by utilizing the MVC architecture (Model, View, Controller). This feature is broken into several modules:

**Controller**: Handles the logic for operations on rental, processes requests to rent an item, and returns appropriate responses (success or failure).

**Middleware**: validation on the input data (like item ID, renter ID, and dates).

**Service**: The service is responsible for interacting with the database to store ,edit and delete rental information, including calculating the total price based on the rental duration and item price.

***

### Security Features:

**User Privacy and Data Security**: The API ensures sensitive data like user information is validated and protected. It uses parameterized queries to prevent SQL injection.
**Error Handling and Logging**: All errors (e.g., invalid input, unavailable items) are caught and logged. The errors are returned in a structured format to help clients understand what went wrong.


***


##   Damage Policy Management 

This feature allows the platform to handle damage policies for rental items, helping manage the fees associated with minor and major damages to ensure fair compensation in case of item damage.

```javascript
// routes/rentals/damage_policy.js
const express = require('express');
const router = express.Router();
const db = require('../database/db_connection');

// Add a new damage policy
router.post('/add-damage-policy', (req, res) => {
    const { description, minor_damage_fee, major_damage_fee } = req.body;

    db.query(
        'INSERT INTO damage_policies (description, minor_damage_fee, major_damage_fee) VALUES (?, ?, ?)', 
        [description, minor_damage_fee, major_damage_fee], 
        (err) => {
            if (err) return res.status(500).send('Database error');
            res.send('Damage policy added successfully');
        }
    );
});

// Show all damage policies
router.get('/damage-policies', (req, res) => {
    db.query('SELECT * FROM damage_policies', (err, results) => {
        if (err) return res.status(500).send('Database error');
        res.json(results);
    });
});

// Update corruption policy details
router.put('/update-damage-policy', (req, res) => {
    const { policy_id, description, minor_damage_fee, major_damage_fee } = req.body;

    db.query(
        'UPDATE damage_policies SET description = ?, minor_damage_fee = ?, major_damage_fee = ? WHERE policy_id = ?', 
        [description, minor_damage_fee, major_damage_fee, policy_id], 
        (err) => {
            if (err) return res.status(500).send('Database error');
            res.send('Damage policy updated successfully');
        }
    );
});

module.exports = router;
`````
***

##  Security Deposit Management

This feature allows the platform to manage security deposits for rental items, ensuring that renters provide a refundable deposit to cover any potential damages during the rental period. This increases the security and trust for both renters and item owners.

```javascript
const express = require('express');
const router = express.Router();
const db = require('../database/db_connection');
// Add a new security deposit
router.post('/add-deposit', (req, res) => {
    const { rental_id, deposit_amount } = req.body; 

   // Enter security deposit data into the database
    db.query('INSERT INTO rental_deposits (rental_id, deposit_amount) VALUES (?, ?)', [rental_id, deposit_amount], (err) => {
        if (err) return res.status(500).send('Database error');
        res.send('Deposit added successfully');
    });
});

// Update the security deposit status
router.put('/update-deposit', (req, res) => {
    const { id, status } = req.body; 

   
    db.query('UPDATE rental_deposits SET status = ? WHERE id = ?', [status, id], (err) => {
        if (err) return res.status(500).send('Database error'); 
        res.send('Deposit status updated successfully');
    });
});

module.exports = router; 
`````

***

##   Insurance Policy Management 

 This feature allows the platform to manage insurance policies for rental items, ensuring renters have the option to add insurance coverage for potential damages. This enhances security and peace of mind for both the renter and the item owner.
```javascript
const express = require('express');
const router = express.Router();
const db = require('../database/db_connection');
// Add a new insurance policy
router.post('/add-insurance', (req, res) => {
    const { rental_id, insurance_fee, policy_details } = req.body; 

    db.query('INSERT INTO rental_insurance (rental_id, insurance_fee, policy_details) VALUES (?, ?, ?)', 
    [rental_id, insurance_fee, policy_details], (err) => {
        if (err) return res.status(500).send('Database error'); 
        res.send('Insurance added successfully'); 
    });
});

// Update the insurance policy status
router.put('/update-insurance', (req, res) => {
    const { id, insurance_status } = req.body; 

  
    db.query('UPDATE rental_insurance SET insurance_status = ? WHERE id = ?', [insurance_status, id], (err) => {
        if (err) return res.status(500).send('Database error');
        res.send('Insurance status updated successfully'); 
    });
});

module.exports = router; 

`````

***

##  Document Management 

This feature enables users to upload documents for verification purposes, such as identification or proof of address. It allows the platform administrators to review, approve, or reject documents, helping to build trust and ensure a safer rental experience.
```javascript
// routes/users/document_management.js
const express = require('express');
const router = express.Router();
const db = require('../database/db_connection');
// Upload a document to the user
router.post('/upload-document', (req, res) => {
    const { user_id, document_type, document_path } = req.body;

    db.query(
        'INSERT INTO user_documents (user_id, document_type, document_path) VALUES (?, ?, ?)', 
        [user_id, document_type, document_path], 
        (err) => {
            if (err) return res.status(500).send('Database error');
            res.send('Document uploaded successfully');
        }
    );
});

// Display user documentation
router.get('/user-documents/:user_id', (req, res) => {
    const { user_id } = req.params;

    db.query(
        'SELECT * FROM user_documents WHERE user_id = ?', 
        [user_id], 
        (err, results) => {
            if (err) return res.status(500).send('Database error');
            res.json(results);
        }
    );
});

// Update document status (approval/rejection)
router.put('/update-document-status', (req, res) => {
    const { id, verified_status } = req.body;

    db.query(
        'UPDATE user_documents SET verified_status = ? WHERE id = ?', 
        [verified_status, id], 
        (err) => {
            if (err) return res.status(500).send('Database error');
            res.send('Document status updated successfully');
        }
    );
});

module.exports = router;

`````

***

## Manual Verification

This feature allows administrators to manually verify user information, adding a level of trust and ensuring that only legitimate users can access certain platform functionalities. Administrators can add manual verification entries, review users, and update their verification status.
```javascript
// routes/users/manual_verification.js
const express = require('express');
const router = express.Router();
const db = require('../database/db_connection');
// Add manual verification
router.post('/add-manual-verification', (req, res) => {
    const { user_id, reviewer_id, review_notes } = req.body;

    db.query(
        'INSERT INTO manual_verifications (user_id, reviewer_id, review_notes) VALUES (?, ?, ?)', 
        [user_id, reviewer_id, review_notes], 
        (err) => {
            if (err) return res.status(500).send('Database error');
            res.send('Manual verification added successfully');
        }
    );
});

//Display manual verification details
router.get('/manual-verification/:user_id', (req, res) => {
    const { user_id } = req.params;

    db.query(
        'SELECT * FROM manual_verifications WHERE user_id = ?', 
        [user_id], 
        (err, results) => {
            if (err) return res.status(500).send('Database error');
            res.json(results);
        }
    );
});

// Update the status of manual verification
router.put('/update-verification-status', (req, res) => {
    const { id, status } = req.body;

    db.query(
        'UPDATE manual_verifications SET status = ? WHERE id = ?', 
        [status, id], 
        (err) => {
            if (err) return res.status(500).send('Database error');
            res.send('Manual verification status updated successfully');
        }
    );
});

module.exports = router;

`````
***

## User Reporting

This feature allows users to report other users for potential violations or misconduct on the platform. Reports can include evidence and a reason for reporting. Administrators can then review these reports, take necessary action, and record their review.
```javascript
const express = require('express');
const router = express.Router();
const db = require('../database/db_connection');
// Report a user
router.post('/report', (req, res) => {
    const { reported_user_id, reporter_user_id, reason, evidence_path } = req.body; 

    db.query('INSERT INTO reports (reported_user_id, reporter_user_id, reason, evidence_path) VALUES (?, ?, ?, ?)', 
    [reported_user_id, reporter_user_id, reason, evidence_path], (err) => {
        if (err) return res.status(500).send('Database error'); 
        res.send('Report submitted successfully'); 
    });
});

// Update the report status after review

router.put('/review-report', (req, res) => {
    const { report_id, action_taken, reviewer_id, notes } = req.body; 

    db.query('UPDATE report_reviews SET action_taken = ?, reviewer_id = ?, notes = ? WHERE report_id = ?', 
    [action_taken, reviewer_id, notes, report_id], (err) => {
        if (err) return res.status(500).send('Database error'); 
        res.send('Report reviewed successfully'); 
    });
});

module.exports = router; 

`````
***

## Email Verification Identity

This feature helps verify the authenticity of users by sending a unique 6-digit code to each user. Users need to enter this code to confirm their email, which enhances trust and security on the platform.

```javascript
const express = require('express');
const router = express.Router();
const db = require('../database/db_connection');
const crypto = require('crypto');
// Send the activation code to the user
router.post('/send-code', (req, res) => {
    const { user_id } = req.body;
    const code = crypto.randomInt(100000, 999999).toString(); // Generate a random 6-digit activation code

// Enter the code and expiration date into the database
    db.query('INSERT INTO verification_codes (user_id, code, expiration) VALUES (?, ?, NOW() + INTERVAL 10 MINUTE)', 
    [user_id, code], (err) => {
        if (err) return res.status(500).send('Database error'); 
        res.send(`Verification code sent to user ${user_id}`); 
    });
});

// Verify the sent activation code
router.post('/verify-code', (req, res) => {
    const { user_id, code } = req.body; 

   
    db.query('SELECT * FROM verification_codes WHERE user_id = ? AND code = ? AND expiration > NOW()', [user_id, code], (err, result) => {
        if (err || result.length === 0) return res.status(400).send('Invalid or expired code'); 

        db.query('UPDATE user_verifications SET verified_email = TRUE WHERE user_id = ?', [user_id], (err) => {
            if (err) return res.status(500).send('Verification failed'); 
            res.send('User verified successfully'); 
        });
    });
});

module.exports = router; 

`````
***


## Logistics Feature: Delivery and Pickup

**Description**:
The logistics feature enables users to manage delivery and pickup options for their orders. Users can specify preferred locations and timings for pickup or delivery. The system tracks each order’s status throughout its lifecycle, updating it as the process advances. The primary statuses include "pending," "in_progress," and "completed."

**How the Feature Works:**
1.	Order Creation: Users can create a new logistics order by specifying the pickup location, delivery address, and delivery option. By default, the order status is set to "pending."
2.	Status Updates: The order status is updated as it progresses. When an order moves to "in_progress" or "completed," the user receives an email notification, keeping them informed of the order’s progress.

***


## Payment Processing for Rentals 
This feature allows the platform to handle payments for rental transactions, ensuring that payments are processed correctly and securely for both renters and item owners. It validates rental status, payment amount, and method, while also managing the platform’s revenue collection (10% fee) from each rental payment.

create_new_payment:

```javascript

const express = require('express');
const connection = require('../database/db_connection_promise');

const router = express.Router();

// Payment processing for rentals
router.put('/payment', async (req, res) => {
    const { rentalId, userId, amount, paymentMethod } = req.body;

    try {
        // Check if rental exists, is approved, and belongs to the correct user
        const [rentalResult] = await connection.execute(
            'SELECT total_price, status, item_id FROM rentals WHERE id = ? AND renter_id = ?;',
            [rentalId, userId]
        );

        console.log(rentalResult); // Log results for debugging

        // Verify rental data is returned, otherwise send error response
        if (!Array.isArray(rentalResult) || rentalResult.length === 0) {
            return res.status(404).json({ message: 'Rental not found or unauthorized.' });
        }

        // Check if rental status is approved
        if (rentalResult[0].status !== 'approved') {
            return res.status(400).json({ message: 'Rental request has not been approved yet.' });
        }

        // Verify payment amount is sufficient
        const totalPrice = rentalResult[0].total_price;
        if (amount < totalPrice) {
            return res.status(400).json({ message: 'Amount is less than the total rental cost.' });
        }

        // Validate payment method
        const validPaymentMethods = ['PayPal', 'CreditCard'];
        if (!validPaymentMethods.includes(paymentMethod)) {
            return res.status(400).json({ message: 'Invalid payment method. Use PayPal or CreditCard.' });
        }

        // Check if payment for this rental already exists
        const paymentCheckQuery = 'SELECT * FROM payments WHERE rental_id = ?;';
        const [paymentCheckResult] = await connection.execute(paymentCheckQuery, [rentalId]);

        if (Array.isArray(paymentCheckResult) && paymentCheckResult.length > 0) {
            return res.status(400).json({ message: 'Payment for this rental has already been processed.' });
        }

        // Insert payment record into payments table
        const paymentQuery = 'INSERT INTO payments (rental_id, amount, payment_method, payment_status, transaction_date) VALUES (?, ?, ?, ?, NOW())';
        const [paymentResult] = await connection.execute(paymentQuery, [rentalId, amount, paymentMethod, 'completed']);

        const paymentId = paymentResult.insertId;

        // Calculate platform revenue (10%) and insert into revenue table
        const platformRevenue = amount * 0.10;
        const revenueQuery = 'INSERT INTO revenue (rentalID, platformRevenue, ownerRevenue, revenueDate) VALUES (?, ?, ?, NOW())';
        await connection.execute(revenueQuery, [rentalId, platformRevenue, amount - platformRevenue]);

        // Fetch product and user information
        const itemId = rentalResult[0].item_id;
        const itemQuery = 'SELECT title, description, price_per_day FROM items WHERE id = ?;';
        const [itemResult] = await connection.execute(itemQuery, [itemId]);

        const userQuery = 'SELECT username FROM users WHERE id = ?;';
        const [userResult] = await connection.execute(userQuery, [userId]);

        // Verify product and user exist
        if (!Array.isArray(itemResult) || itemResult.length === 0) {
            return res.status(404).json({ message: 'Product not found.' });
        }

        if (!Array.isArray(userResult) || userResult.length === 0) {
            return res.status(404).json({ message: 'User not found.' });
        }

        // Prepare response data
        const itemDetails = itemResult[0];
        const userName = userResult[0].username;

        res.status(201).json({
            message: 'Payment processed successfully.',
            payment_id: paymentId,
            rental_info: {
                item: {
                    title: itemDetails.title,
                    description: itemDetails.description,
                    price_per_day: itemDetails.price_per_day,
                },
                user: userName,
                total_price: totalPrice,
            },
        });
    } catch (error) {
        console.error('Error processing payment:', error.message);
        res.status(500).json({ message: 'Internal server error' });
    }
});

module.exports = router;


`````

***

## Revenue Tracking and User Transaction
This feature includes a set of APIs designed to track and manage the revenue generated by the platform as well as individual user transactions. It provides functionality to calculate the total revenue generated by the platform for a specific period (monthly, yearly, or total) and also allows users to retrieve their own revenue information based on their rental and barter transactions. This feature supports period-specific queries and helps platform administrators and users monitor financial performance.

**platform_revenue:**

```javascript

const express = require('express');
const db = require('../database/db_connection_promise'); 
const router = express.Router();


//print platform revenue
router.get('/platformRevenues', async (req, res) => {
    const { month, year } = req.query;

    try {
        let query = `
            SELECT 
                SUM(r.ownerRevenue) AS totalPlatformRevenue
            FROM revenue r
        `;
        
        const params = []; 
        if (year) {
            query += ' WHERE YEAR(revenueDate) = ?';
            params.push(year);
        }

        if (month) {
            query += ' AND MONTH(revenueDate) = ?';
            params.push(month);
        }

        const [revenues] = await db.query(query, params);

        if (!revenues[0] || revenues[0].totalPlatformRevenue === null) {
            return res.status(404).json({ error: 'No revenues available for the platform.' });
        }
        
        res.json({
            totalPlatformRevenue: revenues[0].totalPlatformRevenue || 0,
            message: year && month 
                ? `Total revenues for the platform in ${month}/${year}`
                : year 
                ? `Total revenues for the platform in year ${year}`
                : `Total revenues for the platform`
        });
    } catch (error) {
        console.error("Database error:", error);
        res.status(500).json({ error: 'Failed to calculate platform revenues.', details: error.message });
    }
});

module.exports = router;


`````
**users revenue:**

```javascript

const express = require('express');
const router = express.Router();
const connection = require('../database/db_connection_promise'); // Import the MySQL connection

router.get('/users/:userId/revenues', async (req, res) => {
    const userId = req.params.userId;
    const { month, year } = req.query;

    try {
        let query = `
            SELECT 
                SUM(r.ownerRevenue) AS totalOwnerRevenue 
            FROM revenue r
            JOIN rentals rn ON r.rentalID = rn.id
            JOIN items it ON rn.item_id = it.id
            WHERE it.user_id = ?
        `;
        
        const params = [userId];

        if (year) {
            query += ' AND YEAR(revenueDate) = ?';
            params.push(year);
        }

        if (month) {
            query += ' AND MONTH(revenueDate) = ?';
            params.push(month);
        }

        // استخدم pool لعمل الاستعلام
        const [revenues] = await connection.query(query, params);

        if (!revenues[0] || !revenues[0].totalOwnerRevenue) {
            return res.status(404).json({ error: 'User not found or no revenues available.' });
        }
        
        res.json({
            userId,
            totalOwnerRevenue: revenues[0].totalOwnerRevenue || 0,
            message: month && year 
                ? `Revenues for user with ID ${userId} in month ${month}/${year}`
                : year 
                ? `Revenues for user with ID ${userId} in year ${year}`
                : `Total revenues for user with ID ${userId}`
        });
    } catch (error) {
        console.error("Database error:", error); 
        res.status(500).json({ error: 'Failed to calculate user revenues.', details: error.message });
    }
});

module.exports = router;


`````
**User records:**

```javascript

const express = require('express');
const router = express.Router();
const connection = require('../database/db_connection');

//show all rentals and baters for specific user
router.get('/user_records/:user_id', (req, res) => {
    const { user_id } = req.params;

    const rentalsQuery = `SELECT * FROM rentals WHERE renter_id = ?`;
    
    const bartersQuery = `
        SELECT b.* 
        FROM barters b
        JOIN items i ON b.item_id = i.id
        WHERE b.renter_id = ? OR i.user_id = ?
    `;

    connection.query(rentalsQuery, [user_id], (rentalError, rentals) => {
        if (rentalError) {
            return res.status(500).json({ error: rentalError.message });
        }

        connection.query(bartersQuery, [user_id, user_id], (barterError, barters) => {
            if (barterError) {
                console.error('Database query error:', barterError); // قم بطباعة الخطأ للمعاينة
                return res.status(500).json({ error: barterError.message });
            }

            res.json({
                message: 'User transactions retrieved successfully',
                rentals: rentals,
                barters: barters
            });
        });
    });
});

module.exports = router;


`````
