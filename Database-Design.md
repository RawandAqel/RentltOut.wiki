### **Database Overview**

The RentItOut database is designed for a peer-to-peer rental platform. It includes several tables that store information about users, items, barters, rentals, payments, feedback, and various other related entities.

---

### **Tables and Their Purpose**


### 1. `activities` Table
   - **Purpose**: Records the activities or events performed by users related to items or services.
   - **Key Fields**: `user_id` for the user who performed the activity, `item_id` for the related item.

### 2. `admin` Table
   - **Purpose**: Stores information specific to system administrators.
   - **Key Fields**: `user_id` linking each admin to their user account in the `users` table.

### 3. `barters` Table
   - **Purpose**: Logs barter (exchange) requests between users.
   - **Key Fields**: `item_id` for the item to be exchanged, `barter_item_id` for the item in exchange, and `renter_id` for the user initiating the barter.

### 4. `category` Table
   - **Purpose**: Contains types or categories of items listed in the system.
   - **Key Fields**: `id` as a unique identifier for each category.

### 5. `category_items` Table
   - **Purpose**: Links items to their respective categories (many-to-many relationship).
   - **Key Fields**: `category_id` for the category, and `items_id` for the related item.

### 6. `client` Table
   - **Purpose**: Stores information specific to regular users or clients.
   - **Key Fields**: `user_id` to link each client to their account in the `users` table.

### 7. `damage_policies` Table
   - **Purpose**: Records damage policies applicable to rented items.
   - **Key Fields**: `policy_id` as the unique identifier for each damage policy.

### 8. `feedback` Table
   - **Purpose**: Records comments and ratings provided by users.
   - **Key Fields**: `user_id` for the user giving feedback.

### 9. `items` Table
   - **Purpose**: Logs items or objects available for renting or exchanging.
   - **Key Fields**: `user_id` for the item owner.

### 10. `location` Table
   - **Purpose**: Stores information about available geographic locations.
   - **Key Fields**: `id` as a unique identifier, along with other location details.

### 11. `logistics` Table
   - **Purpose**: Holds information about shipping or logistic arrangements.
   - **Key Fields**: `userId` for the user associated with the logistic service.

### 12. `manual_verifications` Table
   - **Purpose**: Logs manual verifications of user information.
   - **Key Fields**: `user_id` representing the user whose information was verified.

### 13. `messages` Table
   - **Purpose**: Stores messages exchanged between users.
   - **Key Fields**: `sender_id` for the sender, `receiver_id` for the recipient.

### 14. `notifications` Table
   - **Purpose**: Logs notifications sent to users.
   - **Key Fields**: `user_id` for the user receiving the notification.

### 15. `payments` Table
   - **Purpose**: Stores payment information related to rental transactions.
   - **Key Fields**: `rental_id` for the transaction the payment is associated with.

### 16. `recommendations` Table
   - **Purpose**: Provides recommendations based on user activity or preferences.
   - **Key Fields**: `user_id` for the user receiving the recommendation.

### 17. `rentals` Table
   - **Purpose**: Records rental transactions and their details.
   - **Key Fields**: `item_id` for the rented item, and `renter_id` for the user renting it.

### 18. `rental_deposits` Table
   - **Purpose**: Logs deposits paid for rental transactions.
   - **Key Fields**: `rental_id` for the rental transaction the deposit is linked to.

### 19. `rental_insurance` Table
   - **Purpose**: Stores insurance details for rented items.
   - **Key Fields**: `rental_id` for the rental transaction linked to the insurance.

### 20. `reports` Table
   - **Purpose**: Records reports or complaints made by users against other users.
   - **Key Fields**: `reported_user_id` for the user being reported and `reporter_user_id` for the user filing the report.

### 21. `revenue` Table
   - **Purpose**: Logs revenue generated from rental transactions.
   - **Key Fields**: `fk_rentalID` for the rental transaction linked to the revenue.

### 22. `reviews` Table
   - **Purpose**: Records reviews and ratings given by users on services or items.
   - **Key Fields**: `rental_id` for the rental transaction linked to the review.

### 23. `users` Table
   - **Purpose**: Contains information about all system users, such as usernames, email addresses, and passwords.
   - **Key Fields**: `username` and `email` as unique identifiers.

### 24. `user_documents` Table
   - **Purpose**: Stores documents submitted by users for verification purposes.
   - **Key Fields**: `user_id` for the user associated with the documents.

### 25. `user_verifications` Table
   - **Purpose**: Logs verification actions related to users.
   - **Key Fields**: `user_id` for the user whose information was verified.

### 26. `verification_codes` Table
   - **Purpose**: Stores verification codes sent to users to confirm their accounts.
   - **Key Fields**: `user_id` for the user who received the code.

---

### **Constraints and Relationships**

- **Foreign Keys**: Many tables are interconnected via foreign keys. For example, the `barters` table references the `items` and `users` tables to track barter transactions.
- **Primary Keys**: Each table has a primary key (`id`, `user_id`, `item_id`, etc.) to uniquely identify each record.
- **Auto-Increment**: Most tables with primary keys set to auto-increment, ensuring that new records are automatically assigned unique IDs.

---

### **Indexes**

Indexes are added to frequently queried columns to enhance performance. These include fields like `user_id`, `item_id`, `rental_id`, and `location_id`, which are commonly used in JOIN operations or WHERE clauses.

---

### **Additional Features**

- **Auto-Increment**: Tables like `activities`, `admin`, `barters`, etc., have auto-increment settings for their primary key fields.
- **ON DELETE CASCADE**: Some foreign key relationships, such as those between `admin` and `users`, use the `ON DELETE CASCADE` option, which ensures that if a user is deleted, their associated admin record will also be removed automatically.

---

### **Future Updates**

- Additional tables for handling promotions, insurance policies, or item categories can be added as the platform grows.
- Enhancements for scalability and security can be made to optimize the system for large-scale operations.

--- 