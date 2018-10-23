Scenario: you want to create a child object that references it's parent (the nested object) by an external id.

The parent must exist, but does not have to be created at the same time as the child.

```
parent_account = {'FirstName': 'Jane', 'LastName': 'Doe', 'RecordTypeId': '0121N000001DoI5QAK', 'External_Id__c': '1234'}
acct = sf.Account.create(parent_account)
print(acct) # OrderedDict([('id', '0014F00000DV5LmQAL'), ('success', True), ('errors', [])])
```

In this example the child is a custom object called Business that has a business owner attribute that is a reference to an Account.

```
child_business = {'Name': 'ACME Inc.', 'Business_Owner__r': {'External_Id__c': '1234'}} 
sf.Business__c.create(child_business)
```

Note that we refer to the parent with *__r* and use a nested dict containing the lookup id (in this case External_id) of the parent.

It is also possible to just use the Salesforce object id of the parent like so:

```
child_business = {'Name': 'ACME Inc.', 'Business_Owner__c': '0014F00000DV5LrQAL'} 
sf.Business__c.create(child_business)
```