This module is use to keep track of the products that are leaving the store.
1. Checks for the availability of the product in the ***/bpl_storentrance*** table using the barcode and returns false if it's not found. Otherwise, it displays the details of the product (product name and weight)
2. Changes the product's status with that barcode in the ***/bpl_production*** table to Exited and inserts the product's details to the ***/bpl_storeexit*** table.
3. Removes the product from the BPL Stock report and reduces the weight count.