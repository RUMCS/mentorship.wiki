Note: Given that it is more convenient, the db PostgreSQL has been installed in the compute engine, in this way we only utilize one resource for developing our projects.


Go to cloud SQL navigating from GCP console:

![image](https://user-images.githubusercontent.com/12820300/44961594-c6252d80-aee1-11e8-9c38-7419534aaec0.png)

Click on "Create Instance" 

![image](https://user-images.githubusercontent.com/12820300/44961638-83178a00-aee2-11e8-844a-f52afaf53605.png)

Select "PostgreSQL"
![image](https://user-images.githubusercontent.com/12820300/44961648-b3f7bf00-aee2-11e8-815f-ae532b7f5735.png)

Give a name to the instance and set a password:

![image](https://user-images.githubusercontent.com/12820300/44961780-b529eb80-aee4-11e8-9ef4-acab00e7b619.png)

Open up the configure machine type

![image](https://user-images.githubusercontent.com/12820300/44961877-7d23a800-aee6-11e8-91bd-81c770bd5601.png)

Then select 4 GPU cores, and maximize memory,increase the storage capacity to 200 GB and Enable Automatic storage increases.

![image](https://user-images.githubusercontent.com/12820300/44961945-8103fa00-aee7-11e8-851c-2ed06158e655.png)

After doing all of the above, kick off INSTANCE CREATION, until the instance shows a green mark at the beginning, it will meant that has been created.

![image](https://user-images.githubusercontent.com/12820300/44962110-8b26f800-aee9-11e8-84fe-327489ee97e0.png)

If we click on the instance we will see its configuration, note the attributes to be able to connect to the instance,
IPv4 and instance name.

![image](https://user-images.githubusercontent.com/12820300/44962147-0e484e00-aeea-11e8-92a0-c26c32d3ca41.png)

Note of the actual parameters of our instance:

Instance Name: cloud-sql-instance

password: cloudsql

We can connect to the DB by clicking on "Connect the Cloud Shell"

A Linux command line will open up, you just hit enter to the command entered by default, enter the root password (in this case "cloudsql"). At this point we are connected to the data base and we may add data to our db.

![image](https://user-images.githubusercontent.com/12820300/44962341-ac3d1800-aeec-11e8-8ea0-bc9fe64b04fc.png)

Now, we need to Configure access to our Cloud SQL instance, for this go to: [https://cloud.google.com/sql/docs/postgres/connect-admin-ip#configure-instance-mysql](https://cloud.google.com/sql/docs/postgres/connect-admin-ip#configure-instance-mysql)

We need to follow the following steps to gran acess to our instance:

![image](https://user-images.githubusercontent.com/12820300/44962592-a6e1cc80-aef0-11e8-92dc-e9bfebe03a28.png)

to find out our local IP go to: [http://ipv4.whatismyv6.com/](http://ipv4.whatismyv6.com/) and note your own IP address.

Go to the AUTHORIZATION tab of the cloud SQL instance and add the IP address found in the previous step:

![image](https://user-images.githubusercontent.com/12820300/44962694-ebba3300-aef1-11e8-8937-603ebafcad5e.png)







