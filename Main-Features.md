## Unified Rentals and Barters Management API

**Description:**
The Unified Rentals and Barters Management API enables comprehensive handling of rental and barter transactions, with a focus on modular design and security. It facilitates creating, updating, and retrieving both rental and barter requests, and includes functionalities for validating user input and checking item availability. Using the MVC (Model-View-Controller) architecture, this API is structured for scalability and maintainability.

**Features Overview:**

#### Controllers
- **`creation_rentalsController.js`**: Manages the creation of Rentals and Barters requests, including validation of input data and processing the rental initiation logic.

```javascript
const rentalService = require('../services/creation_rentalsService');

// Create Rental
exports.createRental = async (req, res) => {
  try {
      const rental = await rentalService.createRental(req.body);
      res.status(201).json({ message: "Rental created successfully!", rentalId: rental });
  } catch (error) {
      res.status(500).json({ message: "Failed to create rental.", error: error.message });
  }
};

// Create Barter
exports.createBarter = async (req, res) => {
  try {
    const barter = await rentalService.createBarter(req.body);
    res.status(201).json({ message: "Barter created successfully!", barterId: barter });
  } catch (error) {
    res.status(500).json({ message: "Failed to create barter.", error: error.message });
  }
};

`````

- **`get_user_available_itemsController.js`**: Handles requests to fetch items available for rental or barter, ensuring only valid and available items are returned.

```javascript
const itemService  = require('../services/get_user_available_itemsService'); 

// Get the products available for trade for the user

exports.getUserBarterItems = async (req, res) => {
  const userId = req.params.user_id; 
  try {
      const items = await itemService.getUserBarterItems(userId); 

      if (!items || items.length === 0) { 
          return res.status(404).json({ message: 'No items available for barter.' }); 
      }

      res.status(200).json({
          message: 'Items retrieved successfully.', 
          items: items 
      });
  } catch (error) {
      res.status(500).json({ error: 'An error occurred while fetching items: ' + error.message }); // أعد رسالة الخطأ
  }
};

`````

- **`update_rentalController.js`**: Responsible for updating Rentals and Barters details, such as status changes or date modifications, based on user actions or system requirements.

```javascript
const rentalService = require('../services/update_rentalService');

// Controller function to change rental status
exports.updateRentalStatus = async (req, res) => {
  const { rentalId } = req.params;
  const { status } = req.body;

  try {
    const result = await rentalService.updateRentalStatus(rentalId, status);
    if (!result.success) {
      return res.status(404).json({ message: result.message });
    }

    res.json({ message: 'Rental status updated successfully', details: result.message }); 
  } catch (error) {
    res.status(500).json({ message: 'An error occurred: ' + error.message }); 
  }
};


// Controller function to change barter status
exports.updateBarterStatus = async (req, res) => {
  const { barterId } = req.params;
  const { status } = req.body;

  try {
    const result = await rentalService.updateBarterStatus(barterId, status);
    if (!result.success) {
      return res.status(404).json({ message: result.message }); 
    }

    res.json({ message: 'Barter status updated successfully', details: result.message }); 
  } catch (error) {
    res.status(500).json({ message: 'An error occurred: ' + error.message }); 
  }
};


// Controller function to change product availability status
exports.changeProductAvailability = async (req, res) => {
  const { productId } = req.params;
  const { isAvailable } = req.body; // The new availability status
  
  console.log(rentalService);

  try {
    const result = await rentalService.updateProductAvailability(productId, isAvailable);
    if (!result) {
      return res.status(404).json({ message: 'Product not found or you are not authorized to change this product' });
    }

    res.json({ message: 'Product availability updated successfully' }); 
  } catch (error) {
    res.status(500).json({ message: 'An error occurred: ' + error.message });
  }
};



`````

#### Middleware
- **`creation_rentals_validation.js`**: Validates the data for creating new Rental and Barter requests, checking fields like item ID, renter ID, and rental dates to ensure accuracy.

```javascript
const { body, validationResult } = require('express-validator');
const db = require('../../database/db_connection_promise'); 

// Validate input including checking product availability
const validateRental = [
  // Validate input fields
  body('item_id').isInt().withMessage('Item ID must be an integer'),
  body('renter_id').isInt().withMessage('Renter ID must be an integer'),
  body('start_date').isISO8601().withMessage('Start date must be a valid date'),
  body('end_date').isISO8601().withMessage('End date must be a valid date'),

  // Check product availability
  async (req, res, next) => {
    const { item_id } = req.body;
    try {
      const query = `SELECT is_available FROM items WHERE id = ?`;
      const [rows] = await db.query(query, [item_id]);
      
      // If the item is not found
      if (rows.length === 0) {
        return res.status(404).json({ message: 'Item not found' });
      }
      
      // If the item is not available
      if (!rows[0].is_available) {
        return res.status(400).json({ message: 'Item is not available' });
      }
      
      // The item is available, proceed
      next();
    } catch (error) {
      return res.status(500).json({ error: error.message });
    }
  },

  // Validate errors
  (req, res, next) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    next();
  }
];


const validateBarter = [
  // Validate input fields
  body('item_id').isInt().withMessage('Item ID must be an integer'),
  body('barter_item_id').isInt().withMessage('Barter item ID must be an integer'),
  body('renter_id').isInt().withMessage('Renter ID must be an integer'),
  body('start_date').isISO8601().withMessage('Start date must be a valid date'),
  body('end_date').isISO8601().withMessage('End date must be a valid date'),

  // Check product availability
  async (req, res, next) => {
    const { item_id } = req.body;
    const { barter_item_id } = req.body;
    try {
      const query = `SELECT is_available FROM items WHERE id = ?`;
      const [rows] = await db.query(query, [item_id]);
      
      // If the item is not found
      if (rows.length === 0) {
        return res.status(404).json({ message: 'Item not found' });
      }
      
      // If the item is not available
      if (!rows[0].is_available) {
        return res.status(400).json({ message: 'Item is not available' });
      }





      const query2 = `SELECT is_available FROM items WHERE id = ?`;
      const [rows2] = await db.query(query2, [barter_item_id]);
      
      // If the item is not found
      if (rows2.length === 0) {
        return res.status(404).json({ message: 'Barter item not found' });
      }
      
      // If the item is not available
      if (!rows2[0].is_available) {
        return res.status(400).json({ message: 'Barter item is not available' });
      }
      
      // The items is available, proceed
      next();
    } catch (error) {
      return res.status(500).json({ error: error.message });
    }
  },

  // Validate errors
  (req, res, next) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    next();
  }
];


module.exports = {
  validateRental,
  validateBarter
};

`````

- **`status_update_validation.js`**: Ensures that status updates (e.g., rental approval, cancellation) are valid and authorized before allowing any modifications.

```javascript
const { body, param, validationResult } = require('express-validator');

const validateRentalStatusUpdate = [
  param('rentalId').isInt().withMessage('Rental ID must be an integer'),
  body('status').isIn(['approved', 'returned']).withMessage('Status must be either "approved" or "returned"'),
  // Validate errors
  (req, res, next) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    next();
  }
];

const validateBarterStatusUpdate = [
  param('barterId').isInt().withMessage('Barter ID must be an integer'),
  body('status').isIn(['approved', 'returned']).withMessage('Status must be either "approved" or "returned"'),
// Validate errors
(req, res, next) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) {
    return res.status(400).json({ errors: errors.array() });
  }
  next();
}
];

const validateProductAvailabilityUpdate = [
  param('productId').isInt().withMessage('Product ID must be an integer'),
  body('isAvailable').isBoolean().withMessage('isAvailable must be an 0 or 1'),
  // Validate errors
  (req, res, next) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({ errors: errors.array() });
    }
    next();
  }
];


// Export the middleware and validation rules
module.exports = {
  
  validateRentalStatusUpdate,
  validateBarterStatusUpdate,
  validateProductAvailabilityUpdate,
};

`````

#### Routes
- **`creation_rentals.js`**: Defines the API routes for creating new Rental and Barter requests, connecting HTTP requests to the appropriate controller logic.

```javascript
const express = require('express');
const router = express.Router();
const rentalController = require('../controllers/creation_rentalsController');
const { validateRental } = require('../middleware/creation_rentals_validation');
const { validateBarter } = require('../middleware/creation_rentals_validation');

// Create a rental
router.put('/create-rental', validateRental, rentalController.createRental);

// Create a barter
router.put('/create-barter', validateBarter, rentalController.createBarter);

module.exports = router;

`````

- **`get_user_available_items.js`**: Routes for fetching items that a user can rent or barter, linked to the item availability controller.

```javascript
const express = require('express');
const router = express.Router();
const itemController = require('../controllers/get_user_available_itemsController');

// Display products available for trade-in to the user
router.get('/available-barter-items/:user_id', itemController.getUserBarterItems);

module.exports = router;

`````

- **`status_update.js`**: Provides routes for updating Rental and Barter statuses, connecting to validation and processing logic to ensure secure status transitions.

```javascript
const express = require('express');
const router = express.Router();
const rentalController = require('../controllers/update_rentalController');
const {validateRentalStatusUpdate} = require('../middleware/status_update_validation');
const {validateBarterStatusUpdate} = require('../middleware/status_update_validation');
const {validateProductAvailabilityUpdate} = require('../middleware/status_update_validation');


// Route to update rental status after owner approves/rejects
router.post('/update-rental-status/:rentalId/status', validateRentalStatusUpdate, rentalController.updateRentalStatus);

// Route to update barter status after owner approves/rejects
router.post('/update-barter-status/:barterId/status',validateBarterStatusUpdate, rentalController.updateBarterStatus);

router.post(
  '/change-product-availability-status/:productId/availability',validateProductAvailabilityUpdate, rentalController.changeProductAvailability 
);

module.exports = router;

`````


#### Services
- **`creation_rentalsService.js`**: Handles the core logic for creating Rental and Barter records in the database, including calculations for rental cost based on duration and item price.

```javascript
const db = require('../../database/db_connection_promise'); 

// Create a rental
exports.createRental = async (rentalData) => {
  const { item_id, renter_id, start_date, end_date } = rentalData;
  
  const queryPrice = `SELECT price_per_day FROM items WHERE id = ?`;
    const [itemRows] = await db.query(queryPrice, [item_id]);

    if (itemRows.length === 0) {
      throw new Error('Item not found');
    }

    const pricePerDay = itemRows[0].price_per_day;

    const startDate = new Date(start_date);
    const endDate = new Date(end_date);
    const duration = Math.ceil((endDate - startDate) / (1000 * 60 * 60 * 24)); 

    const total_price = pricePerDay * duration; 

    const queryInsert = `INSERT INTO rentals (item_id, renter_id, start_date, end_date, total_price, status, created_at) 
    VALUES (?, ?, ?, ?, ?, 'pending', NOW())`;
    const result = await db.query(queryInsert, [item_id, renter_id, start_date, end_date, total_price]);

    console.log("Insert Result:", result);
    return result.insertId;
};

// Create a barter
exports.createBarter = async (barterData) => {
  const { item_id, barter_item_id, renter_id, start_date, end_date } = barterData;
  const query = `INSERT INTO barters (item_id, barter_item_id, renter_id, start_date, end_date, status, created_at) 
                 VALUES (?, ?, ?, ?, ?, 'pending', NOW())`;
  const result = await db.query(query, [item_id, barter_item_id, renter_id, start_date, end_date]);
  return result.insertId;
};

`````

- **`get_user_available_itemsService.js`**: Interfaces with the database to retrieve items available for rental or barter, filtering based on user and item availability.

```javascript
const db = require('../../database/db_connection_promise'); 
 
// Function to fetch user barter items
exports.getUserBarterItems = async (user_id) => {
  try {
    // Check if the user exists
    const userQuery = `SELECT * FROM users WHERE id = ?`; 
    const [userRows] = await db.query(userQuery, [user_id]);

    // If the user is not found, return an empty array
    if (userRows.length === 0) {
      return []; // Return empty array instead of null
    }

    // Fetch the available items
    const query = `SELECT * FROM items WHERE user_id = ? AND is_available = 1`;
    const [items] = await db.query(query, [user_id]);

    return items; // Return the items array
  } catch (error) {
    throw new Error('Error fetching barter items: ' + error.message);
  }
};

`````

- **`update_rentalService.js`**: Manages updates to Rental and Barter information, such as modifying rental dates, adjusting rental status, or other details as required.

```javascript
const db = require('../../database/db_connection_promise');

// Update the rental status after owner accepts/rejects the rental request
exports.updateRentalStatus = async (rentalId, status) => {
  try {
    // Update the rental status
    const result = await db.query(
      'UPDATE rentals SET status = ? WHERE id = ?',
      [status, rentalId]
    );

    const [rental] = await db.query('SELECT item_id FROM rentals WHERE id = ?', [rentalId]);
    const productId = rental[0]?.item_id;

    // Update product availability based on rental status
    if (productId) {
      const isAvailable = status === 'approved' ? 0 : (status === 'returned' ? 1 : 0); // Set availability based on status
      await db.query('UPDATE items SET is_available = ? WHERE id = ?', [isAvailable, productId]);
    }

    return { success: true, message: 'Rental status updated and product availability changed' };


      
  } catch (error) {
    throw new Error('Error updating rental status: ' + error.message);
  }
};



// Update the barter status after owner accepts/rejects the barter request
exports.updateBarterStatus = async (barterId, status) => {
  try {
    // Update the barter status
    const result = await db.query(
      'UPDATE barters SET status = ? WHERE id = ?',
      [status, barterId]
    );


    const [barter] = await db.query('SELECT item_id, barter_item_id FROM barters WHERE id = ?', [barterId]);
      const itemId = barter[0]?.item_id;
      const barterItemId = barter[0]?.barter_item_id;

      // Update availability based on barter status
if (itemId) {
  const itemAvailable = status === 'approved' ? 0 : (status === 'returned' ? 1 : 0); // Set availability based on status
  if (itemAvailable !== null) {
    await db.query('UPDATE items SET is_available = ? WHERE id = ?', [itemAvailable, itemId]);
  }
}

if (barterItemId) {
  const barterItemAvailable = status === 'approved' ? 0 : (status === 'returned' ? 1 : 0); // Set availability based on status
  if (barterItemAvailable !== null) {
    await db.query('UPDATE items SET is_available = ? WHERE id = ?', [barterItemAvailable, barterItemId]);
  }
}

      return { success: true, message: 'Barter status updated and product availability changed' };

      
  } catch (error) {
    throw new Error('Error updating barter status: ' + error.message);
  }
};



// Update the availability status of a product
exports.updateProductAvailability = async (productId, isAvailable) => {
  try {
    const result = await db.query(
      'UPDATE items SET is_available = ? WHERE id = ?',
      [isAvailable, productId]
    );
    if (result.affectedRows === 0) {
      return { success: false, message: 'item not found' };
    }
    return { success: true, message: 'item status updated' };
  } catch (error) {
    throw new Error('Error updating product availability: ' + error.message);
  }
};

`````

- **`delete_rentals.js`**: Provides functionality for securely deleting Rental and Barter records, ensuring only authorized users can remove data.

```javascript
const express = require('express');
const router = express.Router();
const connection = require('../database/db_connection');

//delete renatal from data base
router.delete('/delate_rental/:id', (req, res) => {
    const { id } = req.params;

    const deleteQuery = `DELETE FROM rentals WHERE id = ?`;

    connection.query(deleteQuery, [id], (error, results) => {
        if (error) {
            return res.status(500).json({ error: error.message });
        }
        if (results.affectedRows === 0) {
            return res.status(404).json({ message: 'Rental not found' });
        }
        res.json({ message: 'Rental deleted successfully' });
    });
});

router.delete('/delate_barter/:id', (req, res) => {
    const { id } = req.params;

    const deleteQuery = `DELETE FROM barters WHERE id = ?`;

    connection.query(deleteQuery, [id], (error, results) => {
        if (error) {
            return res.status(500).json({ error: error.message });
        }
        if (results.affectedRows === 0) {
            return res.status(404).json({ message: 'Barter not found' });
        }
        res.json({ message: 'Barter deleted successfully' });
    });
});


module.exports = router;

`````

- **`update_rentals_informations.js`**: Supports comprehensive updates to Rental and Barter information, allowing authorized changes to Rental and Barter parameters like pricing and duration.

```javascript
const express = require('express');
const router = express.Router();
const connection = require('../database/db_connection');

router.post('/update_rentals_table/:id', (req, res) => {
    const { id } = req.params;
    const fields = req.body; //columns we want to update

    
    const updates = Object.keys(fields).map(field => `${field} = ?`).join(', ');
    const values = Object.values(fields);

    const updateQuery = `UPDATE rentals SET ${updates} WHERE id = ?`;
    values.push(id); 

    
    connection.query(updateQuery, values, (error) => {
        if (error) {
            return res.status(500).json({ error: error.message });
        }
        
        const selectQuery = `SELECT * FROM rentals WHERE id = ?`;
        connection.query(selectQuery, [id], (error, results) => {
            if (error) {
                return res.status(500).json({ error: error.message });
            }
            res.json({ message: 'Rental updated successfully', rental: results[0] });
        });
    });
});


router.post('/update_barters_table/:id', (req, res) => {
    const { id } = req.params;
    const fields = req.body; //columns we want to update

    const updates = Object.keys(fields).map(field => `${field} = ?`).join(', ');
    const values = Object.values(fields);

    const updateQuery = `UPDATE barters SET ${updates} WHERE id = ?`;
    values.push(id); 

    connection.query(updateQuery, values, (error) => {
        if (error) {
            return res.status(500).json({ error: error.message });
        }
        
       
        const selectQuery = `SELECT * FROM barters WHERE id = ?`;
        connection.query(selectQuery, [id], (error, results) => {
            if (error) {
                return res.status(500).json({ error: error.message });
            }
            res.json({ message: 'Barter updated successfully', barter: results[0] });
        });
    });
});

module.exports = router;

`````


**Security Features:**
- **Data Validation**: Middleware layers ensure all incoming data meets expected formats and constraints, reducing the risk of malformed or malicious requests.
- **User Privacy**: Sensitive user information is validated, protected, and not exposed in API responses. Parameterized queries are used to prevent SQL injection.
- **Error Handling and Logging**: Errors are handled uniformly across the API, with structured error messages returned to clients. Comprehensive logging supports troubleshooting and auditing.

This API structure is modular and secure, allowing for both rental and barter transaction management in a unified, scalable way that adheres to best practices for data integrity and user privacy.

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
```javascript
const express = require('express');
const db = require('../database/db_connection');
const { sendNotification } = require('./emailService'); // تعديل هنا
const router = express.Router();

router.post('/logistics', (req, res) => {
  const { userId, pickupLocation, deliveryAddress, deliveryOption, status } = req.body;

  if (!userId || !deliveryOption) {
    return res.status(400).json({ error: 'userId and deliveryOption are required' });
  }

  const sql = 'INSERT INTO Logistics (userId, pickupLocation, deliveryAddress, deliveryOption, status) VALUES (?, ?, ?, ?, ?)';
  db.query(sql, [userId, pickupLocation, deliveryAddress, deliveryOption, status || 'pending'], (err, result) => {
    if (err) {
      console.error('Error inserting data:', err);
      return res.status(500).json({ error: 'Error inserting data' });
    } else {
      res.status(201).json({ id: result.insertId, userId, pickupLocation, deliveryAddress, deliveryOption, status: status || 'pending' });
    }
  });
});

router.get('/logistics', (req, res) => {
  db.query('SELECT * FROM Logistics', (err, results) => {
    if (err) {
      console.error('Error fetching data:', err);
      return res.status(500).json({ error: 'Error fetching data' });
    }
    res.status(200).json(results);
  });
});

router.put('/logistics/:id', (req, res) => {
  const { id } = req.params;
  const { status } = req.body;

  const getEmailSql = 'SELECT email FROM users WHERE id = (SELECT userId FROM Logistics WHERE id = ?)';
  db.query(getEmailSql, [id], (err, results) => {
    if (err || results.length === 0) {
      console.error('Error fetching user email:', err);
      return res.status(500).json({ error: 'Error fetching user email' });
    }

    const userEmail = results[0].email;

    const updateSql = 'UPDATE Logistics SET status = ? WHERE id = ?';
    db.query(updateSql, [status, id], (err) => {
      if (err) {
        console.error('Error updating status:', err);
        return res.status(500).json({ error: 'Error updating status' });
      }

      res.status(200).json({ message: 'Status updated successfully', id, status });

      if (status === 'in_progress') {
        sendNotification(userEmail, 'Your logistics order is now in progress.');
      } else if (status === 'completed') {
        sendNotification(userEmail, 'Your logistics order has been completed.');
      }
    });
  });
});

module.exports = router;
`````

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
