To send orders to patients in allscripts first you have to build the xml using 
***

xml = AllscriptsApi::Orders::Order.build_xml(site_id, user_id, order_date, encounter_id)

***

The user id is marked as 'person id' on the provider and to send the order to user must be a provider (orderorderedby in xml) . 
The site id is the orderlocation in the xml.
The order date is ordertobedone in the xml. 

The next step in sending orders is to run the save_orders method. 

***

client.save_order(emr_patient_id, xml, order_category, order_id)

***

All of the fields are sent across as strings.
Make sure the encounter you put in the xml corresponds with the patient you put in the save_order function. 