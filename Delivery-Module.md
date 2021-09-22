# Belpapyrus Delivery Module
This module consummates the lifecycle of a Jumboreel product from its creation to its delivery.

`URL: /bil/bpl_delivery_form`

## Creating a Delivery Form
To kickstart the delivery transaction, a delivery form must be created. To do this, the following fields are required:

* Date
* Customer
* Truck number
* Loader
* Driver Name
* Empty Truck Weight

### Required Fields

**Date:**
The date on which the delivery form is created.

**Customer:**
The customer for whom the delivery form is created. If the specified customer is `Belimpex Limited`, the other input fields are disabled, otherwise enabled.

**Truck Number:**
The truck number for the vehicle transporting the Jumboreel product.

**Loader:**
Name of the loader

**Driver Name:**
Name of the driver

**Empty Truck Weight:**
The initial value of the weight of the truck without the loaded Jumboreel products in it.

![Create a Delivery Form](https://res.cloudinary.com/dbdgevqyn/image/upload/v1632328996/boulos-assets/Screenshot_134.png) 

## Scanning a Barcode
The next step is to scan the barcode of the ordered Jumboreel products for the customer. The barcode is scanned only when that product has been exited from the store. That is, the store exit table is used for this scanning process. When a barcode is scanned, the Barcode, Hardroll Number, Grade, Product, and Weight are retrieved alongside. An error is returned for one of the following reasons:

1. The barcode doesn't exist.
2. The barcode has been scanned out from the store for another delivery transaction.
3. The barcode has already been scanned for that delivery.

Once all these conditions have been passed, a barcode is generated for the delivery module and has the status of pending on the reports page.

![Scanning a Barcode](https://res.cloudinary.com/dbdgevqyn/image/upload/v1632329155/boulos-assets/Screenshot_135.png)

## Delivery Form Report
The delivery form report contains all the existing delivery transactions in a paginated format. All transactions with a status of `pending` are displayed followed by transactions with a status of `completed` for the day.

`URL: /bil/report_bpl_delivery`

### The report table contains the following fields
1. **Date:**
The date specified for the delivery transaction to be created. Only an Admin can specify a backdated transaction.
2. **Delivery Barcode:**
The created barcode for the delivery transaction in YY-MM-DD-BPD-001 format. The integer increments on every new delivery transaction created and starts afresh every new day.
3. **Customer Name:**
The customer name which was specified when creaating the delivery form.
4. **Status:**
* `Pending:` A status of pending signifies a full weight hasn't been added to the delivery transaction.
* `Completed:` A status of completed signifies a full weight has been added to the delivery transaction.
5. **Truck number**
6. **Ordered:** The number of products contained in the delivery transaction.
7. **Full weight:** The full weight of the truck.
8. **Truck weight:** The net weight of the truck is obtained by the difference between the full weight and the empty weight where the net weight is always greater than the total weight of Jumboreel products in the transaction.  
Net weight = Full weight - Empty Weight  
Net weight > Sum total of the weights of Jumboreel products

![Reports Page](https://res.cloudinary.com/dbdgevqyn/image/upload/v1632329320/boulos-assets/Screenshot_140.png)

### Adding a Full Weight
A full weight can be added when the ![Plus Icon](https://res.cloudinary.com/dbdgevqyn/image/upload/v1632328459/boulos-assets/outline_control_point_black_24dp.png) is clicked. This button is only visible on Pending transactions. However, the ![Print Icon](https://res.cloudinary.com/dbdgevqyn/image/upload/v1632328459/boulos-assets/outline_print_black_18dp.png) is visible on completed transactions.

![Adding the Full Weight](https://res.cloudinary.com/dbdgevqyn/image/upload/v1632329411/boulos-assets/Screenshot_142.png)

## Access Level Authorizations
### User Level 1 (Super Admin)
1. Edit and Delete a Transaction
2. Backdate a transaction 

### User Level 2 (All Reports and BPL Entries User)
1. View Reports
2. Print completed delivery transactions

### User Level 20 (All Reports User)
1. View Reports
2. Print completed delivery transactions

### User Level 30 (B.P.L Production and Store User)
1. View Reports
2. Create a new delivery transaction.
3. Add the Full weight of a delivery transaction
4. Print completed transactions

