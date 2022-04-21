## [Party_Data_Model](https://github.com/Shubhamchaursiya/ofbiz-training/wiki/Party_Data_Model)

### Here we are understanding all about the Order Data model.
The ORDER entity is subtyped into SALES ORDER and
PURCHASE ORDER to cover both sales and purchase orders. Orders are com-
posed of ORDER ITEMs that specify the product(s) that are to be ordered,
hence the relationship to PRODUCT. The ORDER ITEM is also subtyped into
PURCHASE ORDER ITEM and SALES ORDER ITEM to accommodate information about the ORDER ITEM that is just for a purchase order item or for a
sales order item. Each ORDER ITEM may be for one and only one PRODUCT
or maybe for one and only one PRODUCT FEATURE. PRODUCT FEATURES
may be ordered via an ORDER ITEM such as a certain COLOR, SIZE, SOFT-
WARE FEATURE, or other product variation that may be included in the order.
These features can be specified via the recursive relationship ordered 
from an ORDER ITEM that is for a product feature that is ordered for an
ORDER ITEM that is for a product feature.

### Important Notes
```
1. All entities are named in the Pascal case.
like: PartyRole.

2. All fields are named in the Camel case.
like: partyId.
```
For creating Order Data Model these entities are required:-
### 1. OrderHeader
### 2. OrderItem
### 3. OrderRole
### 4. ContactMech
### 5. OrderContactMech
### 6. OrderContactMechPurpose
### 7. OrderItemShipGroup
### 8. OrderItemShipGroupAssoc
### 9. OrderItemShipGrpInvRes
### 10. PaymentMethod
### 11. CreditCard
### 12. OrderPaymentPreference
### 13. PaymentGatewayResponse
### 14. InventoryItem
### 15. Picklist
### 16. PicklistBin
### 17. PicklistItem
### 18. Shipment
### 19. ShipmentItem
### 20. ShipmentContactMech
### 21. InvoiceItem
### 22. ShipmentItemBilling
### 23. ShipmentStatus
### 24. OrderShipment

### one-nofk:-
```
No foreign key indices are maintained for the one-nofk relationship, that is the reason why no foreign key constraints apply to a one-nofk relationship.
```
### 1. OrderHeader:-
An OrderHeader entity is a master entity. In this entity, we stored all related entities' Id. For creating PURCHASE_ORDER or SALES_ORDER type we give" orderTypeId" : "PURCHASE_ORDER" and orderId.

### 2. OrderItem:-
The Order Item entity contains the basic information of the item such as Product Id, Weight of the item, Quantity, etc. Also provides OrderId to connect OrderHeader and OrderItem.

There is a one to Many relationships between OrderHeader and OrderItem entities. 

### 3. OrderRole:-
The OrderRole entity is used to define its RoleType.

There are many too many relationships between Party and OrderHeader.

### Many to Many Relationship
```
Many-to-many relation is a context-based relationship, it is valid for a certain time. It associates entities like OrderContactMech associates Order and ContactMech.
```

### 4. ContactMech:-
ContactMech entity is the contact mechanism of a person.

Like: Postal address, Telephone, Email, etc.

### 5. PostalAddress:-
PostalAddress entity has created all types of addresses.

Like: General address, Billing address, Shipping address, Placing Address, etc. Also, give the ContactMechId for connecting the ContactMech entity.

There is a one to one-nofk relationship between ContactMech and PostalAddress.

### 6. TelecomNumber:-
TelecomNumber entity is used to create a contact number.

There is a one to one-nofk relationship between ContactMech and TelecomNumber.

### 7. OrderContactMech:-
The OrderContactMech entity has associated with the Order and ContactMech entities.

### 8. OrderItemShipGroup:
The OrderItemShipGroup entity does the grouping of the items of the order like we ordered 4 items in one order, 2 are Samsung phones and 2 iPhones, if both have different sellers then group the items of both the sellers together and will make it one order. 

### 9. PaymentMethod:-
PaymentMethod Entity is used to define the payment method of the order that we will do the payment COD, UPI, or credit card.

### 10. CreditCard:-
The Credit Card entity is created to pay for the order with the Credit Card.

### 11. InventoryItem:-
The InventoryItem entity is used to manage the items in the inventory, which inventory contains how many items.

### 12. CommunicationEvent:-
The CommunicationEvent entity is used to record communication between two parties.

### 13. OrderBlockList:-
 This entity is used to record every fraud of the customer.
### Important Note:-
```
1. The entity which has the attribute in the last name that is supported tables.
2. It supports other tables without affecting any other tables.
3. Where the future new field is needed, then by not adding a new field in the existing table and putting it in the attribute entity.
4. The attribute entity describes the many-to-many relationship between the attribute entity and other connecting entities.
```
**OrderHeader**
```JSON
[
{
"orderId" : "SHUBHAM2022",
"orderTypeId" : "PURCHASE_ORDER",
"orderName" : "Shubham Order" ,
"salesChannelEnumId" : "WEB_SALES_CHANNEL", 
"orderDate" : "2022-04-16 13:27:07.024",
"entryDate" : "2022-04-16 13:27:07.024", 
"visitId" : "10000",
"statusId" : "ORDER_APPROVED",
"createdBy" : "admin"
"currencyUom" : "IND",
"productStoreId" : "9000",
"remainingSubTotal" : "60.0",
"grandTotal" : "60.0"
}
]
```
```SQL
Query- insert into Order_Header(order_Id,order_Type_Id,order_Name,sales_Channel_Enum_Id,order_Date,entry_Date,visit_Id,status_Id,created_By,currency_Uom,product_Store_Id,remaining_Sub_Total,grand_Total)
values('SHUBHAM2022','PURCHASE_ORDER','Shubham Order','WEB_SALES_CHANNEL','2022-04-16 13:27:07.024','2022-04-16 13:27:07.024','10000','ORDER_APPROVED','admin','USD','9000',60.0,60.0)
```

**OrderItem**
```JSON
[
{
"orderId" : "SHUBHAM2022",
"orderItemSeqId" : "00001",
"orderItemTypeId" : "PRODUCT_ORDER_ITEM",
"productId" : "WG-1111", 
"prodCatalogId" : "DemoCatalog",
"isPromo" : "N", 
"quantity" : "15.0",
"selectedAmount" : "0.0",
"unitPrice" : "59.99",
"unitListPrice" : "60.0",
"isModifiedPrice" : "N",
"itemDescription" : "Micro Chrome Widget",
"statusId" : "ORDER_APPROVED"
}
]
```
```SQL
Query-insert into Order_Item(order_Id,order_Item_Seq_Id,order_Item_Type_Id,product_Id,prod_Catalog_Id,is_Promo,quantity,selected_Amount,unit_Price,unit_List_Price,is_Modified_Price,item_Description,status_Id)
values('SHUBHAM2022','00001','PRODUCT_ORDER_ITEM','WG-1111','DemoCatalog','N',15,0,59.99,60,'N','Micro Chrome Widget','ORDER_APPROVED')
```

**OrderRole**
```JSON
[
{
"orderId" : "SHUBHAM2022",
"partyId" : "shubham2022",
"roleTypeId" : "Customer"
}
]
```
```SQL
Query- insert into Order_Role(order_Id,party_Id,role_Type_Id)values('SHUBHAM2022','shubham2022','Customer')
```

**OrderContactMech**
```JSON
[
{
 "orderId" : "SHUBHAM2022",
 "contactMechPurposeTypeId" : "BILLING_LOCATION",
 "contactMechId" : "CURRENT2022"
 }
]
```
```SQL
Query- insert into Order_Contact_Mech(order_Id,contact_Mech_Purpose_Type_Id,contact_Mech_Id)values('SHUBHAM2022','BILLING_LOCATION','CURRENT2022')
``` 

**OrderContactMech**
```JSON
[
{
 "orderId" : "SHUBHAM2022",
 "contactMechPurposeTypeId" : "SHIPPING_LOCATION",
 "contactMechId" : "GENERAL2022"
 }
]
```
```SQL
Query- insert into Order_Contact_Mech(order_Id,contact_Mech_Purpose_Type_Id,contact_Mech_Id)values('SHUBHAM2022','SHIPPING_LOCATION','GENERAL2022')
 ```

**OrderItemShipGroup**
```JSON
[
{
"orderId" : "SHUBHAM2022",
"shipGroupSeqId" : "00001",
"shipmentMethodTypeId" : "GROUND",
"carrierPartyId" : "UPS",
"carrierRoleTypeId" : "CARRIER",
"contactMechId" : "GENERAL2022",
"maySplit" : "N",
"isGift" : "N"
}
]
```
```SQL
Query- insert into Order_Item_Ship_Group(order_Id,ship_Group_Seq_Id,shipment_Method_Type_Id,carrier_Party_Id,carrier_Role_Type_Id,contact_Mech_Id,may_Split,is_Gift)
values('SHUBHAM2022','00001','GROUND','UPS','CARRIER','GENERAL2022','N','N')
```

**OrderItemShipGroupAssoc**
```JSON
[
{
"orderId" : "SHUBHAM2022", 
"orderItemSeqId" : "00001", 
"shipGroupSeqId" : "00001",
"quantity" : "15.0"
}
]
```
```SQL
Query- insert into Order_Item_Ship_Group_Assoc(order_Id,order_Item_Seq_Id,ship_Group_Seq_Id,quantity)values('SHUBHAM2022','00001','00001',15)
```




**OrderItemShipGrpInvRes**
```JSON
[
{
 "orderId" : "SHUBHAM2022",
 "shipGroupSeqId" : "00001",
 "orderItemSeqId" : "00001",
 "inventoryItemId" : "9000",
 "reserveOrderEnumId" : "INVRO_FIFO_REC",
 "quantity" : "15.0",
 "quantityNotAvailable" : "0.0",
 "reservedDatetime" : "2022-04-16 16:49:31.474",
 "createdDatetime" : "2022-04-16 16:49:31.474",
 "promisedDatetime" : "2022-04-16 16:49:27.392",
 "priority" : "2"
 }
]
```
```SQL
Query- insert into Order_Item_Ship_Grp_Inv_Res(order_Id,ship_Group_Seq_Id,order_Item_Seq_Id,inventory_Item_Id,reserve_Order_Enum_Id,quantity,quantity_Not_Available,reserved_Datetime,created_Datetime,promised_Datetime,priority)
values('SHUBHAM2022','00001','00001','9000','INVRO_FIFO_REC',15,0,'2022-04-16 16:49:31.474','2022-04-16 16:49:31.474','2022-04-16 16:49:31.474','2')
```

**PaymentMethod**
```JSON
[
{
 "paymentMethodId" : "22",
 "paymentMethodTypeId" : "CREDIT_CARD",
 "partyId" : "shubham2022",
 "fromDate" : "2022-04-16 00:00:00.000"
 }
]
```
```SQL
Query- insert into Payment_Method(payment_Method_Id,payment_Method_Type_Id,party_Id,from_Date)values('22','CREDIT_CARD','shubham2022','2022-04-16 00:00:00.000')
```


**CreditCard**
```JSON
[
{
"paymentMethodId" : "22",
"cardType" : "CCT_VISA",
"cardNumber" : "4242424242424242",
"expireDate" : "02/25",
"firstNameOnCard" : "Shubham",
"lastNameOnCard" : "Chaursiya",
"contactMechId" : "CURRENT2022"
}
]
```
```SQL
Query- insert into Credit_Card(payment_Method_Id,card_Type,card_Number,expire_Date,first_Name_On_Card,last_Name_On_Card,contact_Mech_Id)
values('22','CCT_VISA','4242424242424242','02/25','Shubham','Chaursiya','CURRENT2022')
```

**OrderPaymentPreference**
```JSON
[
{
 "orderPaymentPreferenceId" : "2022",
 "orderId" : "SHUBHAM2022",
 "paymentMethodTypeId" : "CREDIT_CARD",
 "paymentMethodId" : "22",
 "presentFlag" : "N",
 "swipedFlag" : "N",
 "overflowFlag" : "N",
 "processAttempt" : "1",
 "statusId" : "PAYMENT_AUTHORIZED",
 "needsNsfRetry" : "N",
 "createdDate" : "2022-04-16 16:49:27.966",
 "createdByUserLogin" : "admin"
 }
]
```
```SQL
 Query- insert into Order_Payment_Preference(order_Payment_Preference_Id,order_Id,payment_Method_Type_Id,payment_Method_Id,present_Flag,swiped_Flag,overflow_Flag,process_Attempt,status_Id,needs_Nsf_Retry,created_Date,created_By_User_Login)
values('2022','SHUBHAM2022','CREDIT_CARD','22','N','N','N',1,'PAYMENT_AUTHORIZED','N','2022-04-16 16:49:27.966','admin')
```
**PaymentGatewayResponse**
```JSON 
[
{
"paymentGatewayResponseId" : "2222",
"orderPaymentPreferenceId" : "2022",
"altReference" : "1250501206422",
"amount" : "60.0",
"currencyUomId" : "USD",
"gatewayCode" : "100",
"gatewayFlag" : "A",
"gatewayMessage" : "This is a test processor; no payments were captured or authorized.",
"paymentMethodId" : "22",
"paymentMethodTypeId" : "CREDIT_CARD",
"paymentServiceTypeEnumId" : "PRDS_PAY_AUTH",
"referenceNum" : "1250501206422",
"transCodeEnumId" : "PGT_AUTHORIZE",
"transactionDate" : "2022-04-16 14:56:46.498"
}
]
```
```SQL
Query- insert into Payment_Gateway_Response(payment_Gateway_Response_Id,order_Payment_Preference_Id,alt_Reference,amount,currency_Uom_Id,gateway_Code,gateway_Flag,gateway_Message,payment_Method_Id,
payment_Method_Type_Id,payment_Service_Type_Enum_Id,reference_Num,trans_Code_Enum_Id,transaction_Date)
values('2222','2022','1250501206422',60,'USD','100','A','This is a test processor; no payments were captured or authorized.','22','CREDIT_CARD','PRDS_PAY_AUTH','1250501206422','PGT_AUTHORIZE','2022-04-16 14:56:46.498')
```
**InventoryItem**
```JSON
[
{
 "facilityId" : "WebStoreWarehouse",
 "locationSeqId" : "TLTLTLUL01",
 "datetimeReceived" : "2022-04-16 08:00:00.000",
 "inventoryItemId" : "20022" 
 "inventoryItemTypeId" : "NON_SERIAL_INV_ITEM",
 "productId" : "WG-1111",
 "ownerPartyId" : "Company",
 "currencyUomId" : "USD",
 "unitCost" : "20.5"
 }
 ]
 ```
```SQL
 Query- insert into Inventory_Item(facility_Id,location_Seq_Id,datetime_Received,inventory_Item_Id,inventory_Item_Type_Id,product_Id,owner_Party_Id,currency_Uom_Id,unit_Cost)
values('WebStoreWarehouse','TLTLTLUL01','2022-04-16 08:00:00.000','20022','NON_SERIAL_INV_ITEM','WG-1111','Company','USD',20.5)
```

**Picklist**
```JSON
[
{
 "picklistId" : "1022",
 "description" : "For picker",
 "shipmentMethodTypeId" : "GROUND",
 "statusId" : "PICKLIST_ASSIGNED",
 "picklistDate" : "2022-04-17 16:35:42.707",
 "createdByUserLogin" : "admin"
 }
 ]
 ```
```SQL
 Query- insert into Picklist(picklist_Id,description,shipment_Method_Type_Id,status_Id,picklist_Date,created_By_User_Login)values('1022','For picker','GROUND','PICKLIST_ASSIGNED','2022-04-17 16:35:42.707','admin')
```

**PicklistBin**
```JSON
[
{
 "picklistBinId" : "10122",
 "picklistId" : "1022",
 "binLocationNumber" : "8888888888",
 "primaryOrderId" : "SHUBHAM2022",
 "primaryShipGroupSeqId" : "00001",

 }
 ]
```
```SQL
 insert into Picklist_Bin(picklist_Bin_Id,picklist_Id,bin_Location_Number,primary_Order_Id,primary_Ship_Group_Seq_Id)
 values('10122','1022',8888888888,'SHUBHAM2022','00001')
 ```
**PicklistItem**
```JSON
[
{
 "picklistBinId" : "10122",
 "orderId" : "SHUBHAM2022",
 "orderItemSeqId" : "00001",
 "shipGroupSeqId" : "00001",
 "inventoryItemId" : "20022",
 " itemStatusId" : "ITEM_COMPLETED",
 "quantity" : "15.0"
 }
 ]
```
```SQL
 Query- insert into Picklist_Item(picklist_Bin_Id,order_Id,order_Item_Seq_Id,ship_Group_Seq_Id,inventory_Item_Id,item_Status_Id,quantity)
 values('10122','SHUBHAM2022','00001','00001','20022','ITEM_COMPLETED',15)
 ```
**Shipment**
```JSON
[
{
 "shipmentId" : "2222",
 "shipmentTypeId" : "SALES_SHIPMENT",
 "statusId" : "SHIPMENT_INPUT",
 "primaryOrderId" : "SHUBHAM2022",
 "primaryShipGroupSeqId" : "00001",
 "estimatedShipCost" : "12.45",
 "originFacilityId" : "WebStoreWarehouse",
 "originContactMechId" : "CURRENT2022",
 "originTelecomNumberId" : "PHONE2022",
 "destinationContactMechId" : "CURRENT2022",
 "destinationTelecomNumberId" : "PHONE2022",
 "partyIdTo" : "shubham2022",
 "createdDate" : "2022-04-18 12:59:26.8"
 }
 ]
```
```SQL
Query- insert into Shipment(shipment_Id,shipment_Type_Id,status_Id,primary_Order_Id,primary_Ship_Group_Seq_Id,estimated_Ship_Cost,origin_Facility_Id,origin_Contact_Mech_Id,origin_Telecom_Number_Id,
destination_Contact_Mech_Id,destination_Telecom_Number_Id,party_Id_To,created_Date)
values('2222','SALES_SHIPMENT','SHIPMENT_INPUT','SHUBHAM2022','00001',12.45,'WebStoreWarehouse','CURRENT2022','PHONE2022','CURRENT2022','PHONE2022','SHUBHAM1004','2022-04-18 12:59:26.8')
```

**ShipmentItem**
```JSON
[
{ 
"shipmentId" : "2222",
"shipmentItemSeqId" : "00022",
"productId" : "WG-1111",
"quantity" : "15"
}
]
```
```SQL
Query- insert into Shipment_Item(shipment_Id,shipment_Item_Seq_Id,product_Id,quantity)values('2222','00022','WG-1111',15)
```
**ShipmentContactMech**
```JSON
[
{
 "shipmentId" : "2222",
 "shipmentContactMechTypeId" : "SHIP_TO_ADDRESS",
 "contectMechId" : "GENERAL2022"
 }
 ]
```
```SQL
Query- insert into Shipment_Contact_Mech(shipment_Id,shipment_Contact_Mech_Type_Id,contact_Mech_Id)values('2222','SHIP_TO_ADDRESS','GENERAL2022')
```

**InvoiceItem**
```JSON
[
{
 "invoiceId" : "80022",
 "invoiceItemSeqId" : "00022",
 "invoiceItemTypeId" : "ITM_SALES_TAX",
 "overrideGlAccountId" : "224022",
 "productId" : "WG-1111",
 "parentInvoiceId" : "80022",
 "parentInvoiceItemSeqId" : "00001",
 "quantity" : "15",
 "amount" : "1.200",
 "description" : "1% OFB NA Tax"
 }
 ]
```
```SQL
Query- insert into Invoice_Item(invoice_Id,invoice_Item_Seq_Id,invoice_Item_Type_Id,override_Gl_Account_Id,product_Id,parent_Invoice_Id,parent_Invoice_Item_Seq_Id,quantity,amount,description)
values('8001','00022','ITM_SALES_TAX','224000','WG-1111','8009','00001',15,1.20,'1% OFB NA Tax')
```

**ShipmentItemBilling**
```JSON
[
{
 "shipmentId" : "2222",
 "shipmentItemSeqId" : "00022",
 "invoiceId" : "80022",
 "invoiceItemSeqId" : "00022"
 }
 ]
 ```
```SQL
Query- insert into Shipment_Item_Billing(shipment_Id,shipment_Item_Seq_Id,invoice_Id,invoice_Item_Seq_Id)
 values('2222','00022','8001','00022')
```
**ShipmentStatus**
```JSON
[
{ 
"statusId" : "SHIPMENT_SHIPPED",
"shipmentId" : "2222",
"statusDate" : "2022-04-18 16:35:42.707"
}
]
```
```SQL
Query- insert into Shipment_Status(status_Id,shipment_Id,status_Date)values('SHIPMENT_SHIPPED','2222','2022-04-18 16:35:42.707')
```

**OrderShipment**
```JSON 
[
{
"orderId" : "SHUBHAM2022",
"orderItemSeqId" : "00001",
"shipGroupSeqId" : "00001",
"shipmentId" : "2222",
"shipmentItemSeqId" : "00022",
"quantity" : "15.0"
}
]
```
```SQL
Query- insert into Order_Shipment(order_Id,order_Item_Seq_Id,ship_Group_Seq_Id,shipment_Id,shipment_Item_Seq_Id,quantity)
values('SHUBHAM2022','00001','00001','2222','00022',15)

```