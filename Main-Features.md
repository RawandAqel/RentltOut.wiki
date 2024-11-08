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

***

## Payment Processing for Rentals 
This feature allows the platform to handle payments for rental transactions, ensuring that payments are processed correctly and securely for both renters and item owners. It validates rental status, payment amount, and method, while also managing the platform’s revenue collection (10% fee) from each rental payment.

***

## Revenue Tracking and User Transaction
This feature includes a set of APIs designed to track and manage the revenue generated by the platform as well as individual user transactions. It provides functionality to calculate the total revenue generated by the platform for a specific period (monthly, yearly, or total) and also allows users to retrieve their own revenue information based on their rental and barter transactions. This feature supports period-specific queries and helps platform administrators and users monitor financial performance.
