This is a small e-commerce project that implements multiple design patterns realized in HTML, CSS, and JS. 
Members:
Lameda, Christian Arron
Pialane, Julie Mae
Gudes, Lea Mae

Sequence/Flow

1. User must provide the doctor's prescription. It needs the prescriptionRequired = true, if not, the system will block the transaction and alert that it needs a prescription to continue

2. It needs to verify the prescription and if verified, it will then proceed.

3. The user will select a product in the UI. The productFactory will be the one to create sa product object (createProduct()).

4. Ang created Product can wrap using the DiscountDecorator or InsuranceDecorator.

5. The user can add a product to the Cart gamit addItem(). The Cart will store the list of items added by the user.

6. After adding, the Cart wil call the notify() to inform all Observers (e.g. TotalDisplay).

7. TotalDisplay will implement the update(cart) to automatically update the total price display on the screen.
