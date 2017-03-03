Welcome to the simple-salesforce wiki!


Some simple useful snippets


### Create a `yaml` file

```Python
import yaml

data = """
user: 'example@email.com'
password: 'PSWD'
token: 'SOME_ACCESS_TOKEN'
sandbox: ''
"""

parsed = yaml.load(data)

with open('filename.yml', 'w') as out:
	yaml.dump(parsed, out, default_flow_style=False)
```

### Load and read a `yaml` file

```Python
import yaml

with open('filename.yml', 'r') as infile:
	myyaml_dict = yaml.load(infile)

print(myyaml_dict)
# OUT: {'sandbox': '', 'password': 'PSWD', 'token': 'SOME_ACCESS_TOKEN', 'user': 'example@email.com'}
```