># Copy-Right goes to 'Zahra Sheykhpour', 'Arashk Taqinia' and the SSS Company

# About federated search

Do you need to run searches or queries for the data that are indexed outside of the current Splunk platform (regardless of its deployment topology)?
Federated Search is here to rescue you.
🧐 let's learn some terminologies 

![image](https://github.com/user-attachments/assets/48568ffa-209b-41a1-8acb-99dfc770596d)


### Local deployment (or local zone)
for example, you have one search head (which is connected to its local indexer with its indexes) that will search through another remote search head (which is connected to its local indexer with its indexes)
the first search head is: FSH (federated search head) is located in the local zone.

### Federated provider (provider is the remote zone that you want to search through its data)
The second search head is here: RSH (Remote Search Head) is located in a Federated provider zone.
It is your remote branch that you want to search in from your central branch or local zone.

### Federated search head
This is the Splunk search head in your local(central branch or local zone) deployment that starts and manages federated searches and pulls the data from the federated provider zone. technically, it will request the data from RSH, and then RSH will take the data from its local indexers and transfer it to the FSH or Requester. (note that the requester or FSH can request from multiple federated providers)

### Federated index
index/indexes that you create on your federated search head (central branch or local zone). Each federated index maps to a specific remote dataset (index/saved-search/data-model) on a federated provider.

### Remote dataset
A dataset on a federated provider zone. It is a collection of data stored in a <b>standard mode</b> federated provider.

**NOTE: <b>standard mode</b> federated provider is explained below**

**NOTE: federated provider zone can be multiple. or even you can have multiple local zones based on your needs**

# Standard vs Transparent

You have two **federated provider** mode types: 
**Standard** and **transparent**
+ Choose standard mode if you want to restrict data access to specific remote datasets such as indexes, saved searches, last scheduled search jobs, or data models. 
**Standard** mode is the best fit for federated search users who are not migrating from a hybrid search setup(Cloud-based).
+ Do not be curious about the transparent mode. we don't have time 🥴. Just know it's for Cloud-based Splunk. 


# Steps

You should do five main steps to set up Federated Search:

Step 1: Service Account Creation on RSH(remote search head)

Step 2: Define a Splunk platform federated provider on FSH 

Step 3: Create a federated index on FSH

step 4: Ensure federated index replication to search head cluster members in your local Splunk Enterprise deployment

Step 5: Run a Federated Search

# 1. Service Account Creation on RSH

Create a service user account on RSH.
The service account facilitates secure communication between the FSH and RSH.
login to your RSH(remote search head). 

### Role Creation
> web UI \> Setting \> Roles \> New Role

Give a unique name to this role. in this case, we select:
> federated_service_account

> Inheritance \> user \> save

![Capture001](https://github.com/user-attachments/assets/aab7fa41-65ef-435b-b2a6-9e90e70a5a36)

### User Creation
Create a new service account user on RSH and assign the role to it.
> web UI \> Setting \> Users \> New User

> Name\: federated_service_account

> set password \: \<password\>

> Assign roles \: federated_service_account

> uncheck or deselect option **Require password change on next login**

![Capture02](https://github.com/user-attachments/assets/9dc64986-5534-46f8-8759-f59b8a5492de)


# 2. Define a federated provider zone on FSH

The federated provider definition makes your local zone for connecting to a Federated Provider zone. 
The federated provider definition is also where you select the provider mode which in your case is **Standard**.
login to your FSH (federated search head) and do the below steps:

> Settings \> Federation \> Federated Providers \> add Federated Provider

> Provider mode \: Standard
  
> Provider name \: Select a unique name for the federated provider
  
> Remote Host \: \<federated_Provider_IP\>:8089
  
> Service account username \: federated_service_account
  
> service account password \: \<password\>

> Application short name\: leave it blank here, the Splunk software applies search by default.

![Capture03](https://github.com/user-attachments/assets/d9a544ba-e0a6-498e-b7c5-2d9ecedd9b40)

![Capture04](https://github.com/user-attachments/assets/9ba0bc22-f8a3-4ab5-8900-9c54d41cc403)



# 3. Create a federated index on FSH

**
NOTE😏
Federated indexes do not ingest or store external data or events and cannot be used for data inputs. Instead, they route your federated search to a specific dataset on a standard-mode federated provider.
**

After you set up one or more federated provider zones to be used for your local zone, you need to define federated indexes for use in federated searches. Each federated index you define maps to one remote dataset on a federated provider.
To do this log in to your FSH and do the following:
> Settings \> Federated Search \> Federated Indexes \> add Federated Index

> Federated index name \: \<Federated_IDX\>
give a unique name that somehow points to your provider index.


> Federated Provider \: \< Name you select at \"Define a Splunk platform federated provider on FSH\" \>

**
Note😏 Each federated index maps to only one remote dataset, so the name should reference to that dataset.
**

> Dataset type \: Index

> Dataset name \: \<for example: wineventlog\>

**
NOTE😏
you should select an index that exists on Provider.
**

After this part, you can see the  defined index in:
> settings \> indexes

**
NOTE😏
**

the format of the defined index is:
> federated \: \<Federated index name\>

![Capture05](https://github.com/user-attachments/assets/8ca37011-1cd0-431a-8914-2c8b80e680be)

![Capture06](https://github.com/user-attachments/assets/e9337b35-4775-4661-b3cf-e50795365e49)



# 4. Ensure federated index replication to search head cluster members in your local Splunk Enterprise deployment
go to your local SHCD (the one that is located in your local zone) and do the following: (if you don't have SHCD you should config your search head instead)
+ Open this path
```
vi /opt/splunk/etc/system/local/server.conf
```

+ add this part to \[shclustering\] stanza
```
conf_replication_include.indexes = true
```

+ Restart your Splunk
```
/opt/splunk/bin/splunk restart
```

+ Push changes to your SHs
```
/opt/splunk/bin/splunk apply shcluster-bundle --answer-yes -target https://\<ip_address_of_captain\>:8089
```

# 5. Run a Federated Search
On your FSH run this query:
```
index = federated:<Federated index name>
```

**
NOTE😏
you can add multiple providers by using this structure.
+ create service accont on second Provider  (RSH-2)
+ Add (define) second Provider on your FSH
+ Create a federated index related to your second Provider on your FSH
**

# Reference
[Splunk_Doc_Resource](https://docs.splunk.com/Documentation/Splunk/8.2.0/Search/Aboutfederatedsearch?_gl=1*dcgsqh*_gcl_au*OTE0MDYzMjMxLjE3Mzg3NDU5NTQ.*FPAU*OTE0MDYzMjMxLjE3Mzg3NDU5NTQ.*_ga*MjAyNTY4Nzg2Ni4xNzM4NzQ1OTIy*_ga_5EPM2P39FV*MTczOTk3NjQyNi4yMy4wLjE3Mzk5NzY0MjYuMC4wLjI0Nzg5NTM5MQ..*_fplc*SzF4eTlRbm9mZm4wb2VoZ0clMkJiVlBUUTFsMkozZTFLajM0d3BCSGlQZkpheW0wMUFpUTFmNENuZUJKbjFsSG9TblJLWXJmOEFvSExMSzNQME9GeHAySEthS2FQbVgxMVNqVGJBS2xMaWolMkZVamJQUjRvcnljaWRscWRwOTVWUSUzRCUzRA..)
