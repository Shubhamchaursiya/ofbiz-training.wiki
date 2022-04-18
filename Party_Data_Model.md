### Here we are understanding all about the Party Data model.
So firstly understand about the party.
### Party:
Any person, organization, or group can be a party.
### Example: 
In any function, many parties work in it like cooking party, decoration party, DJ party, etc. These are all parties.

The same data model also has a party.
Here party has two subtypes:-
1. PERSON.
2. ORGANIZATION.

Any single person or customer is a PERSON type party and any company or organization are ORGANIZATION type party.

Here we understand all about the PERSON-type party.

For creating a PERSON or ORGANIZATION type Party Data Model these entities are required:-
1. Party.
2. Person.
3. RoleType.
4. PartyRole.
5. ContactMech.
6. PostalAddress.
7. TelecomNumber.
8. PartyContactMech.
9. PartyContactMechPurpose.

Here I am creating a PERSON-type Party.
### Important Notes
```
1. All entities are named in the Pascal case.
like: PartyRole.

2. All fields are named in the Camel case.
like: partyId.
```
Let's understand the above entity one by one:-
### 1. Party:-
A Party entity is a master entity. In this entity, we stored all related entities' Id. For creating PERSON type we give "partyTypeId" : "PERSON" and  partyId.

### 2. Person:-
In this entity, we give all about the person's information like the person's firstName,lastName, gender, etc., and also give the partyId for connecting the party entity.

There is a one to one-nofk relationship between the party and the person.

There must be a question coming into our mind what is **one-nofk** relationship?
### one-nofk:-
```
No foreign key indices are maintained for the one-nofk relationship, that is the reason why no foreign key constraints apply to a one-nofk relationship.
```
### 3. RoleType:-
This entity defines the role of the PERSON.

Like: CUSTOMER.

### 4. PartyRole:-
The PartyRole entity has associated with the Party and RoleType entities.

There is a Many to Many relationships between Party and RoleType entities. 

### 5. ContactMech:-
ContactMech entity is the contact mechanism of a person.

Like: Postal address, Telephone, Email, etc.

### 6. PostalAddress:-
PostalAddress entity has created all types of addresses.

Like: General address, Billing address, Shipping address, Placing Address, etc. Also, give the ContactMechId for connecting the ContactMech entity.

There is a one to one-nofk relationship between ContactMech and PostalAddress.

### 7. TelecomNumber:-
TelecomNumber entity is used to create a contact number.

There is a one to one-nofk relationship between ContactMech and TelecomNumber.

### 8. PartyContactMech:-
The PartyContactMech entity has associated with the Party and ContactMech entities.

### 9. PartyContactMechPurpose:-
The PartyContactMechPurpose entity has associated with the Party and ContactMech entities. And give the purpose "contactMechPurposeTypeId" : "GENERAL_LOCATION".

There are many too many relationships between Party and ContactMech.

Here we created the JSON data and insert it into related entities and created Party Data Model.


**Party**
```JSON

[
{
"partyId" : "shubham2022",
"partyTypeId" : "PERSON"
}
]
```
```SQL
Query- insert into party (party_Id,party_Type_ID) values(‘shubham2022’,‘PERSON’)
```
**Person**
```JSON
[
{
"partyId" : "shubham2022",
"firstName" : "Shubham",
"lastName" : "Chaursiya",
"personalTitle" : "Mr.",
"nickName" : "Jiggi",
"gender" : "Male",
"birthDate" : "05-06-2001",
"height" : "177",
"weight" : "55",
"occupation" : "Software Engineer"
}
]
```
```SQL	
Query- insert into Person (party_Id,first_Name,last_Name,Personal_Title,Nickname,gender,birth_Date,height,weight,Occupation)
values('shubham2022','Shubham','Chaursiya','Mr','Jiggi','M','2001-06-05',177,55,'Software Engineer')
```

**RoleType**
```JSON
[
{
"roleTypeId" : "Customer",
}
]
```
```SQL
Query- insert into Role_Type(role_Type_Id) values ('Customer')
```
**PartyRole**
```JSON
[
{
"partyId" : "shubham2022",
"roleTypeId" : "Customer"
}
]
```
```SQL
Query- insert into Party_Role (party_Id,role_Type_Id)values('shubham2022','Customer')
```

**ContactMech**
```JSON
[
{
"contactMechId" : "GENERAL2022",
"contactMechTypeId" : "POSTAL_ADDRESS"
}
]
```
```SQL
Query- insert into Contact_Mech(contact_Mech_Id,contact_Mech_Type_ID) values('GENERAL2022','POSTAL_ADDRESS')
```

**PostalAddress**
```JSON
[
{
 "contactMechId" : "GENERAL2022",
 "toName" : "Shubham Chaursiya",
 "address1" : "Village Gorgi Post Mahasonw", 
 "city" : "Rewa",
 "postalCode" : "486553",
 "countryGeoId" : "IND" 
 "stateProvinceGeoId" : "MP"
 }
]
```
```SQL
 Query- insert into Postal_Address(contact_Mech_Id,to_Name,address1,city,postal_Code,country_Geo_Id,state_Province_Geo_Id) values('GENERAL2022','Shubham Chaursiya','Village Gorgi Post Mahasonw','Rewa','486553','IND','MP')
```

**PartyContactMech**
```JSON
[
{
"partyId" : "shubham2022",
"contactMechId" : "GENERAL2022"
"fromDate" : "2022-04-10 00:00:00.000"
}
]
```
```SQL
Query- insert into Party_Contact_Mech(party_Id,contact_Mech_Id,from_Date) values('shubham2022','GENERAL2022','2022-04-10 00:00:00.000')
```

**PartyContactMechPurpose**
```JSON
[
{
"partyId" : "shubham2022",
"contactMechId" : "GENERAL2022",
"contactMechPurposeTypeId" : "GENERAL_LOCATION",
"fromDate" : "2022-04-10 00:00:00.000"
}
]
```
```SQL
Query- insert into Party_Contact_Mech_Purpose(party_Id,contact_Mech_Id,contact_Mech_Purpose_Type_Id,from_Date)
values('shubham2022','GENERAL2022','GENERAL_LOCATION','2022-04-10 00:00:00.000')
```

**ContactMech**
```JSON
[
{
"contactMechId" : "CURRENT2022",
"contactMechTypeId" : "POSTAL_ADDRESS"
}
]
```
```SQL
Query- insert into Contact_Mech(contact_Mech_Id,contact_Mech_Type_ID) values('CURRENT2022','POSTAL_ADDRESS')
```

**PostalAddress**
```JSON
[
{
 "contactMechId" : "CURRENT2022",
 "toName" : "Shubham Chaursiya",
 "address1" : "141 gali number03 Meghdoot nagar", 
 "city" : "Indore",
 "postalCode" : "452011",
 "countryGeoId" : "IND" 
 "stateProvinceGeoId" : "MP"
 }
]
```
```SQL

Query- insert into Postal_Address(contact_Mech_Id,to_Name,address1,city,postal_Code,country_Geo_Id,state_Province_Geo_Id) values('CURRENT2022','Shubham Chaursiya','141 gali number03 Meghdoot nagar','Indore','452001','IND','MP')
```

**PartyContactMech**
```JSON
[
{
"partyId" : "shubham2022",
"contactMechId" : "CURRENT2022"
"fromDate" : "2022-04-10 00:00:00.000"
}
]
```
```SQL
Query- insert into Party_Contact_Mech(party_Id,contact_Mech_Id,from_Date) values('shubham2022','CURRENT2022','2022-04-10 00:00:00.000')

```
**PartyContactMechPurpose**
```JSON
[
{
"partyId" : "shubham2022",
"contactMechId" : "CURRENT2022",
"contactMechPurposeTypeId" : "BILLING_LOCATION",
"fromDate" : "2022-04-10 00:00:00.000"
}
]
```
```SQL
Query- insert into Party_Contact_Mech_Purpose(party_Id,contact_Mech_Id,contact_Mech_Purpose_Type_Id,from_Date)
values('shubham2022','CURRENT2022','BILLING_LOCATION','2022-04-10 00:00:00.000')
```	

**ContactMech**
```JSON
[
{
"contactMechId" : "EMAIL2022",
"contactMechTypeId" : "EMAIL_ADDRESS",
"infoString" : "shubham@gmail.com"
}
]
```
```SQL
Query- insert into Contact_Mech(contact_Mech_Id,contact_Mech_Type_ID,info_String) values('EMAIL2022','EMAIL_ADDRESS','shubham@gmail.com')
```

**PartyContactMech**
```JSON
[
{
"partyId" : "shubham2022",
"contactMechId" : "EMAIL2022"
"fromDate" : "2022-04-10 00:00:00.000"
}
]
```
```SQL

Query- insert into Party_Contact_Mech(party_Id,contact_Mech_Id,from_Date) values('shubham2022','EMAIL2022','2022-04-10 00:00:00.000')
```

**PartyContactMechPurpose**
```JSON
[
{
"partyId" : "shubham2022",
"contactMechId" : "EMAIL2022",
"contactMechPurposeTypeId" : "PRIMARY_EMAIL",
"fromDate" : "2022-04-10 00:00:00.000"
}
]
```
```SQL
Query- insert into Party_Contact_Mech_Purpose(party_Id,contact_Mech_Id,contact_Mech_Purpose_Type_Id,from_Date)
values('shubham2022','EMAIL2022','PRIMARY_EMAIL','2022-04-10 00:00:00.000')
```	
**ContactMech**
```JSON
[
{
"contactMechId" : "PHONE2022",
"contactMechTypeId" : "TELECOM_NUMBER"
}
]
```
```SQL
Query- insert into Contact_Mech(contact_Mech_Id,contact_Mech_Type_ID) values('PHONE2022','TELECOM_NUMBER')
```

**TelecomNumber**
```JSON
[
{
"contactMechId" : "PHONE2022",
"areaCode" : "+91",
"contactNumber" : "9713030224"
}
```
```SQL
Query- insert into Telecom_Number(contact_Mech_Id,area_Code,contact_Number) values ('PHONE2022','+91','9713030224')
```

**PartyContactMech**
```JSON
[
{
"partyId" : "shubham2022",
"contactMechId" : "PHONE2022"
"fromDate" : "2022-04-10 00:00:00.000"
}
]
```
```SQL
Query- insert into Party_Contact_Mech(party_Id,contact_Mech_Id,from_Date) values('shubham2022','PHONE2022','2022-04-10 00:00:00.000')
```

**PartyContactMechPurpose**
```JSON
[
{
"partyId" : "shubham2022",
"contactMechId" : "PHONE2022",
"contactMechPurposeTypeId" : "PHONE_WORK",
"fromDate" : "2022-04-10 00:00:00.000"
}
]
```
```SQL
Query-insert into Party_Contact_Mech_Purpose(party_Id,contact_Mech_Id,contact_Mech_Purpose_Type_Id,from_Date)
values('shubham2022','PHONE2022','PHONE_WORK','2022-04-10 00:00:00.000')
```