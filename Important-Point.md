
### Some important points related to the data model.

* ContactMech entity is immutable means When we update the existing contact then-new record will be created.
* We can take the data of the contactMech entity for historical purposes.
* If any entity has a Many-to-Many relationship then this entity also has a thruDate and fromDate.
* Many-to-many relationships are time-sensitive that's why it is content thru date and from date.
* SQL field also cares about the camel case. like-:orderId,orderPart
* UOM entity the full form of UNIT OF MEASUREMENT.moqui provides us a facility to measure currency, data size, etc.
* Whenever we discuss quantity then uom(Unit of measurement) will come.
* If we write a table name using 2 to 3 words then SQL separates that with the help of (_)
* We can see the Extensibility pattern in the data model.
* Attribute implementation of Extensibility pattern. Ex:- If we want to add a new field in the existing table then it is not possible to alter the existing data model that why we using the attribute. With the help of the attribute table, we can add a new field.
* Like we have an order header table and we want to add a new field then we use an attribute. We can create an order attribute table and add this table to the order header table.
* An attribute is a suffix of that table in which we want to add the new field. Like orderHeader->orderAttribute.
* For the Attribute table, some important table is needed. attribute type-> Which type of Attribute do we want to add.
* Localization and Internalization both are critical capabilities of the framework.
* CommunicationEvent entity->When we want to store communication of two parties then we will use a communication event.
* Life cycle event of order.-> These types of data that are not documented when events run then we can use the CommunicationEvent entity to store that type of data.
* Self Document-> The data which is already documented at the framework level it is known as framework level handling.
* Order Block list->We are using this entity to track the fraud .but now we use an external service to track the fraud because this topic become large we can’t handle this with a single software.
* OrderHeaderWorkEffort->This entity is used for tracking the work of the order.