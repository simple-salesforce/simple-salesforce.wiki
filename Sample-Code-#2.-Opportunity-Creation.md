`		import datetime`
		`from datetime import timedelta`
		`from simple_salesforce import Salesforce`
		`sf=Salesforce(username='user@myorg.org',password='password',security_token='',sandbox=True,version='35.0')`

		`fmt = '%Y-%m-%dT%H:%M:%S'`
		`d = datetime.datetime.now()`
		`print d.strftime(fmt)`
		`addDays = timedelta(days=29)`
		`d = d + addDays`
		`print d.strftime(fmt)`

		`#Query Profiles`
		`dic = sf.query('Select Id, Username, LastName, FirstName, Profile.Id, Profile.Name, IsActive from User WHERE Profile.Name = \'42\' AND IsActive = true LIMIT 1')`
		`values=dic.values()`
		`for profile in values[2]:`
			`ownerId = profile['Id']`
			`print ownerId`
		`acc = sf.Account.create({'Name':'The Daily Planet'})`
			
		`xre = sf.Opportunity.create(`
				`{`
				`'AccountId':acc['id'],`
				`'Amount':'1225.00',`
				`'CurrencyIsoCode': 'USD',`
				`'Name':'The Daily Planet',`
				`'StageName':'Prospecting',`
				`'Type': 'Bid',`
				`'CloseDate':d.strftime(fmt),`
				`'OwnerId':ownerId`
			`})`
		`print xre['id']`