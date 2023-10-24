# Student: Fastly Forward Security Workshop

90 Minute total session, 30 minute Hands On

## Workshop Environment 
**Attendee Equipment**

**Laptop**
**Terraform CLI installation** (also possible with Terraform Cloud)   

**OWASP Zap Installation** (Optional but highly preferred)

**Base outline:**
* Example Attack being allowed through using DVWA App
* Automate the WAF policy with Terraform - using the Fastly NGWAF Terraform Template
* Re-send specific attack request to show it being blocked.
* OWASP ZAP against the website to populate attacks (You could also use a different tool to launch attacks)
* Reporting Discovery activity


**Activity:**
Example Attacks using the DVWA Web App

If you want good guides or hints on how to perform different levels of attacks - see the following guides:

> https://wiki.owasp.org/index.php/OWASP_Testing_Guide_v4_Table_of_Contents

> https://bughacking.com/dvwa-ultimate-guide-first-steps-and-walkthrough

**Log into the Damn Vulnerable Web App Application**

URL: http://student<1-20>.fastlylab.com

Username: admin  
Password: Talk to instructor   


The first time you login, you may be asked to setup the app. All you need to do is click on the Create/Reset Database button, then login again.

 
<img width="175" alt="Untitled" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/cd4c18a0-efa6-4769-aec3-3f875dc51aa9">. 

<img width="900" alt="Untitled 1" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/9dd1f2c2-0cba-49bb-9d22-47c13e6fc91b">

   

**Click on “DVWA Security” and ensure it is set to Low**

## **Cross Site Scripting**
### Perform a variety of Cross Site Scripting (XSS) Attacks:    
<img width="893" alt="Untitled 2" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/2a79661a-9e50-4962-9c93-1d82a55045cb">.  

**Exercise:**

Perform a cross site scripting attack that will make a popup appear every time someone visits the page that looks like the following:  

<img width="885" alt="Untitled 4" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/cb79e9a2-919b-4176-af2f-92802261d351">  

Notice what happens when you navigate away and return to the webpage?   
Think about how could this be used in a real world app:  
- Some pasting HTML code that looks like an authentication form with the results being posted to the attackers website
- Executing code in the context of the logged in user  




## Command Injection  

Navigate to the Command Injection page:  

<img width="884" alt="Untitled 5" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/01e4b29b-f916-4765-af8d-2d10c16ac5c2">  

Enter an IP address into the form and confirm that it works:  

<img width="887" alt="Untitled 6" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/a4c76285-05e2-46a0-8927-838096e2e4cf"> 
 
Now try to enter a Linux command and see if it works - for example: cat /etc/passwd  


**Exercise:**   
Perform a Command Injection Attack that will show the contents of passwd file or the hosts file?
Can you perform an attack that will display the two files at the same time?  

**Answer:** Try to append a command after the IP address: **8.8.8.8; cat /etc/passwd** 

 
<img width="887" alt="Untitled 7" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/09cfd6e7-e38a-4622-922a-34d733c2cd47"> 
 
  
Now that you are able to freely probe around the filesystem, perform a command injection attack that while tell you what type of linux release the website is running on - including the version. Use this technique to find any other interesting information.  

**Exercise:**   

What flavour of OS is the webserver running? 

**Hint**: Linux has a file in the /etc directory that can display the OS Release information.  

* Rocky Linux?
* Ubuntu?
* Red Hat?
* Oracle Linux?  



## SQL Injection   

**Exercise:**   
Enter a number into the User ID: field and see if there is a corresponding user.   
**Hint:** Start small!   

**Answer:** Enter a User ID of 1 in the “User ID” field. Now enter other numbers  and experiment.   
Try other numbers.  

What if this website had a large user base with thousands of users? The login form of this application has very poor input validation and can be exploited.  


**Exercise:**   

Craft a SQL injection that will allow you to see all the users within the application.   

<img width="886" alt="Untitled 9" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/f1ee31ec-7f58-42be-810d-a325eef5095d">   
  
   
**Answer: **Enter the following in the User ID Field: `%' or '1'='1 `   

This will create a SQL query in the backend that looks like the following ( 1=1 will always result in "true" and therefore the script will execute):  

`SELECT first_name, last_name FROM users WHERE user_id = '%' or '1'='1';  `  

## Local File inclusion   

Click on the “File Inclusion” button and then the "**file1.php**" link you will see the following page:    

<img width="1000" alt="Untitled 10" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/7403cd1b-31af-4075-ab5c-98988ac7ecf5">     

**Exercise:**  


Can you find a way to be able to dump the /etc/passwd file?   

**Hint:** the password file is located in the `../../../../../../etc/passwd` directory   

<img width="1154" alt="Untitled 11" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/83f86e1f-d781-49c9-b9aa-3195ad3e5ffd">   


If the vulnerable application accepts protocols, then it’s also possible to include files and scripts located on external website:  
http://example.com/index.php?file=http://www.owasp.org/malicioustxt    



**Exercise:** Try this out on the DVWA app - use this technique to grab the contents of `http://www.msftconnecttest.com/connecttest.txt` in the **File Inclusion** lab section.    


# Terraform Deployment
## Documentation

**Fastly Terraform Provider (for Edge, Compute and CDN deployments) **  

`https://registry.terraform.io/providers/fastly/fastly/latest/docs`    

**NGWAF (formerly Signal Sciences) Terraform Provider **  

`https://registry.terraform.io/providers/signalsciences/sigsci/latest/docs`   

**Using the Terraform to deploy protection to the application**   

Now that we have identified that our core enterprise application has some security vulnerabilities, its time now to provide some protection against these threats.

Using Terraform, it is possible to deploy the WAF purely by code, and then apply and manage the WAF policy with it also.   

In this exercise, the WAF has already been deployed and integrated into the Fastly Edge Cloud network - only there is no WAF policy installed. This is why the WAF was not blocking the different attacks against the DVWA website. **We need to change this! **  

Using Terraform, you will go through the process of deploying the WAF policy from your laptop using the supplied WAF Policy.

### Terraform background
A handdy Intro guide to Terraform is here: `https://developer.hashicorp.com/terraform/intro` but dont worry - this guide will provide enough information to do the exercises.  

**The core Terraform workflow consists of three stages:**

* **Write:** You define resources, which may be across multiple cloud providers and services. For example, you might create a configuration to deploy an application on virtual machines in a Virtual Private Cloud (VPC) network with security groups and a load balancer.  

* **Plan:** Terraform creates an execution plan describing the infrastructure it will create, update, or destroy based on the existing infrastructure and your configuration.  

* **Apply:** On approval, Terraform performs the proposed operations in the correct order, respecting any resource dependencies. For example, if you update the properties of a VPC and change the number of virtual machines in that VPC, Terraform will recreate the VPC before scaling the virtual machines.  
 
![Untitled 12](https://github.com/FastlySE/FastlyForwardLab/assets/113071464/0697f1a0-7791-4a24-bd96-17924b41caea)   


## Deploy Terraform Code to add attack protection within the Site:   


Each student will need to log into the Fastly NGWAF Console and generate an API Access Token for use with the Terraform code examples below.   

**Login to the Fastly Next Gen WAF Console:**

**URL:** https://dashboard.signalsciences.net    

**Username:** student<1-20>@fastlylab.com    

**Password:** (see instructor).    


Generate the API Access Token for use with Terraform by following the following guides:   
https://docs.fastly.com/en/ngwaf/using-our-api   

<img width="518" alt="Untitled 13" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/70b6b63f-0eec-4c40-83c9-ecaf784b8d70">   

Call the API Token: TechLab    

### While you are logged in, navigate to the dashboard page.   
Do you see events in the Dashboard already - even though there isnt a WAF policy in place yet?  

NGWAF has built in protection for core OWASP Style threats without even needing a policy in place.   

If you are curious - talk to the instructor to learn more about it 

 

### Create Terraform Files   

- Create a directory for the NGWAF Terraform project called - WAF Policy.
- In the root of the directory, create a file called main.tf.
- Copy the contents of the WAF policy in the github repo (or download it) and save the file.  

The Terraform files can be downloaded:
https://github.com/FastlySE/FastlyForwardLab/tree/main/WAF_Policy

The main terraform code utilises variables that need to be defined. We will do this in a variables file that resides in the same directory as the **main.tf** file.   

You can also do this in other ways, including command line options to the Terraform command, or as environment variables in the shell. In this exercise, we are going to create a file to store the environment variables but feel free to use environment variables also.   

See the docs on Environment Variables for more information: https://developer.hashicorp.com/terraform/language/values/variables   


In this lab, we will be using the **site.auto.tfvars** file located in the github repository, however you can explicitly specifiy your own variables file on the command line, for example: `terraform apply -var-file="fastlyforward.tfvars"`  

Terraform also automatically loads a number of variable definitions files if they are present:    
Files named exactly terraform.tfvars or terraform.tfvars.json.  
Any files with names ending in .auto.tfvars or .auto.tfvars.json.  



**Environment Variables Example**  

`export NGWAF_CORP="fastlyforward"`  

`export NGWAF_SITE="studentX"`  

`export NGWAF_EMAIL="student<1-20>@fastlylab.com"`  

`export NGWAF_TOKEN=""`  


## Deploy the WAF Policy   

**Phase 1:** Terraform Init  

The `terraform init` command initialises a working directory containing Terraform configuration files. This is the first command that should be run after writing a new Terraform configuration or cloning an existing one from version control. It is safe to run this command multiple times.  

<img width="685" alt="Untitled 14" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/e61c4361-0fc5-46a4-bf81-dcd539de67ac">   

   

**Phase 2:** Terraform Plan   

The `terraform plan` command creates an execution plan, which lets you preview the changes that Terraform plans to make to your infrastructure. 

By default, when Terraform creates a plan it:

* **Reads** the current state of any already-existing remote objects to make sure that the Terraform state is up-to-date.  

* **Compares** the current configuration to the prior state and noting any differences.  

* **Proposes** a set of change actions that should, if applied, make the remote objects match the configuration.  

<img width="976" alt="Untitled 15" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/fd08c259-8a7b-4486-a2f1-a54f9cacaab9">   

   
**Phase 3:** Terraform Apply   

The `terraform apply` command executes the actions proposed in a Terraform plan.      

When you run terraform apply without passing a saved plan file, Terraform automatically creates a new execution plan as if you had run [terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan), prompts you to approve that plan, and takes the indicated actions.   

You can use all of the [planning modes](https://developer.hashicorp.com/terraform/cli/commands/plan#planning-modes) and [planning options](https://developer.hashicorp.com/terraform/cli/commands/plan#planning-options) to customize how Terraform will create the plan.  


You can pass the **-auto-approve** option to instruct Terraform to apply the plan without asking for confirmation.

You can also pass the -parallelism=1 option to instruct Terraform to ensure that the terraform limits the concurrent operations to only 1 - the default is 10.)   

Apply the Terraform config using the command: `terraform apply -auto-approve -parallelism=1`   

<img width="984" alt="Untitled 16" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/4a4baeb0-152c-4e96-a62d-025f36669a96">   



If the apply was successful, you should see the following:    


<img width="688" alt="Untitled 17" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/7ec6a19e-7fc2-43d9-9719-f72f99f122ba">   



### Verify the WAF policy has been created    

**NGWAF Dashboard:**   

**URL: **https://dashboard.signalsciences.net/

Assuming the Terraform apply command has executed without any errors, you will now be able to see that the WAF policy has been created within the NGWAF Console.  

When you log into the NGWAF Console using the credentials supplied above, you can navigate to the **Rules → Site Rules** Menu.   

You should be able to now see that there is two WAF rules in place - one for **OWASP style** core attack protection, and another for **Anomaly style** attacks (like Abnormal paths, Malformed Data, Invalid Encoding, etc).    

<img width="1448" alt="Untitled 18" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/df64731a-d110-4426-b474-1f03761caa99">   

### Send Attack Request after WAF protection has been applied   

Using the DVWA Website (studentx.fastlylab.com), repeat the same attacks that were used in the first exercise. You should be seeing that the behaviour has changed and the attacks will be blocked.   

**Alternatively, ask the instructor to launch attacks against your DVWA website to save time in the lab.    **


By default, when NGWAF blocks an attack, it returns a HTTP 406 Error back to the browser. Great for a B2B apps, but not always the best for Humans! This can be customised to include a custom block page by the Fastly Edge network - but if you see an error like below, then don’t be alarmed. As we can see its returning an HTTP 406 response.   


<img width="367" alt="Untitled 19" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/f12092f2-e723-40ed-88b4-8627512a95d3">.    

In the lab exercise, you should be seeing the following (very basic!) custom block page for any attacks that have been blocked:   

<img width="646" alt="Untitled 20" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/413da107-fcff-48c9-92a6-573043e409f9">   


You can use tools like OWASP Zap to launch additional attacks against the DVWA Website. This will provide plenty of attacks to help view the logging and reporting information if time allows. Please see the Appendix for more information on using OWASP Zap.    

### Policy Consistency  

The `terraform plan` command lets you preview the changes that Terraform plans to make to your infrastructure.   

By default, when Terraform creates a plan it:   
* Reads the current state of any already-existing remote objects to make sure that the Terraform state is up-to-date.
* Compares the current configuration to the prior state and noting any differences.
* Proposes a set of change actions that should, if applied, make the remote objects match the configuration.

**Exercise:**   
Log into the Dashboard and try modifying one of the rules that the Terraform policy deployed.   

Go to Rules -> Site Rules.   

Navigate to the second rule and click Edit.   

<img width="1094" alt="2023-10-23_15-54-28" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/efcb5f8d-2188-44ec-b157-eb5b96acd3a5">   

Delete the first Attack Signal that is in the rule:   

<img width="1094" alt="2023-10-23_15-54-28" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/a227d65d-374c-4cdb-895c-39770dfd15aa">   


Scroll down and then click on Update

<img width="399" alt="2023-10-23_15-59-02" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/ed7c945a-af13-4e8f-8cbe-195829d098ec">   

Now go back to the command line and ask Terraform to see if there is any difference in the WAF policy deployed, to the WAF policy outlined in the Terraform plan.   

Run the command - `terraform plan` and see what the output is. It will show you that the configs dont match and will outline what changes will be made the next time a `terraform apply` command is run.    

Run the terraform apply command to bring back the deployed policy to a consistent state.   


# WAF Reporting and Rule Tuning  


When you start attacking the website, NGWAF will provide visibility into those attacks via the built in Dashboards, The Signals Dashboard, as well as the raw request logs.   

### Workspace Dashboard:  



<img width="855" alt="Dashboard" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/546a8516-962f-4f1f-92ce-aa2ee5ae32a3">   


When you click on the “Quick Look” button, you will be able to drill into the timeline of the different attack types, and also be able to view the actual attack request directly from this screen (**spoiler alert** for the attack exercise at the start!):   


<img width="1406" alt="Untitled 27" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/6461c4a2-9a7f-409a-8d26-51f5abdf65c7">   


If you want to view the complete information of the attack request, select “View Request Detail” to the left of the request summary. This will bring you into the Request View where you can see all the necessary details needed to investigate an attack, including:   

* Remote Client details
* Request Details (like path, hostname, etc)
* Request Headers
* Response Headers
* Response Details (like HTTP Response Codes)
* Signal Information


<img width="1453" alt="Untitled 28" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/aed39514-760f-447a-9066-774115fb6a99"> 
   

**Exercise:** Investigate an attack payload generated from the command injection attack exercise.   

Which section shows the payload that actually triggered the attack?   

### Consolidation of Attack Events    


Nobody wants to spend hours on trying to piece together all the elements of an attack - including when the attack started, what attacks the IP address had launched, and what are the targets of the attack. Luckily, NGWAF can do this for you!   

The WAF policy deployed into the workshop environment via Terraform installs an Alert policy which defines a threshold of attacks (checkout the menu **Rules→Site Alerts**  to see what it look like). 

When the attack gets close to the threshold level defined in the alert, the IP address gets marked as suspicious and NGWAF starts tracking it. You will then be able to see the timeline of the attack from within the **Monitor→Events** menu.   

<img width="1127" alt="events" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/2ea85780-4976-4fb9-96e1-925a9800f8ac">   


### Signals Dashboard


Fastly is built upon the concept of Signals which is essentially a way to tag different types of traffic. There are built in Attack Signals used for OWASP style attacks that are used in place of more complex WAF rules that legacy WAF’s currently use. 

Attack signals are labels that describe malicious requests that contain attack payloads designed to hack, destroy, disable, steal, gain unauthorised access, and otherwise take harmful actions.  

Navigate to the **Monitor→Signals Dashboard** Menu and view the traffic that has been tagged with different attack signals. (If you dont see any, then be sure to run OWASP Zap against your website, or run through the DVWA attack exercises again).   

Also, but sure to increase the timeframe on the top right to longer than the default of 1 hour.   

<img width="1055" alt="Untitled 30" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/cea6f5e7-1ae8-4b75-9369-f07c3f5eebe8">   

If you select a signal that has some activity, it will then drill into that information further and allow you to use the timeline graph, and also more details on the top Targets, IPs, etc.   


<img width="1434" alt="Untitled 31" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/b23a8489-28eb-404f-9fd3-2995e7fc9d67">   


### Custom Signals   

The administrator also has the ability to create custom signals - which allows an admin to be able to tag any type of traffic and give it a custom signal label. That custom signal can then be used for reporting (like the signals dashboard), in custom rules, and in alerts and thresholds.   

A common use for a custom rule would be if an application owner wanted to understand how much traffic specific areas of the website gets. You can create a custom signal to tag any traffic that reaches that location.   

**Exercise:** Create a custom signal to tag anytime someone goes to change the password of the DVWA app (which in this app is done via the CSRF Attack Section) - http://studentx.fastlylab.com/vulnerabilities/csrf/   

To create a custom WAF rule do the following:

* Navigate to **Rules→Site Rules**
* Click “Add Site Rule”
* Complete the Rule conditions to tag the right path
* Instead of the default action of Block, click on “Add Signal”   

<img width="474" alt="Untitled 32" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/68b8af5d-44c7-4768-b7f4-3790429d17ea">


* Create a relevant signal name of your choice 
* Add a description to the rule
* Click “Create site rule”


Navigate to the are of the DVWA website that you created for the rule and refresh it a few times to add data (or navigate away and come back to it). 

Investigate the activity that has been tagged by the custom signal in the Signal Dashboard, and also in the Requests Menu in the main areas.  

<img width="865" alt="Untitled 33" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/fdd96144-7568-480f-841c-a28cb3aebd5b">  

**Feel free to investigate the other areas of the NGWAF Console.**

## I hope you enjoyed your time during this workshop!


**Optional Exercise**
If you have gone through all the exercises and have loads of time left and wondering what to do - then I have a bonus exercise!  

In the presentation portion of the workshop, I walked through some of the findings of the Network Learning Exchange (NLX) Threat Intelligence. We can leverage this threat intel stream within the Fastly NGWAF WAF Policy by leveraging the “SigSci IP” signal.   

Create a custom rule - either via Terraform or via the GUI to leverage that signal. Also include other Threat Intel signals available by adding the additional signals of “Malicious IP” and “Tor”.   

Ensure the rule is set to blocking! 

Thank you!

# Appendix.  

## Attack Tools

### OWASP Zap


OWASP Zap is a great tool that will allow you to not only crawl through a website directory structure and web pages, but also test for vulnerabilities like XSS and SQLi.

Its also a great way to populate the graphs and events within the WAF - which allows you to investigate the capabilities of the reporting for NGWAF.



To download OWASP ZAP, follow the link below:

**ZAP – Download**   

`https://www.zaproxy.org/download/`   

There is also a headless Docker version you could install if you have Docker installed on your laptop.
Docker installation if preferred:

**ZAP – ZAP Docker User Guide:** `https://www.zaproxy.org/docs/docker/about/`   

When you first start OWASP Zap, you will be asked whether you want to have the session persist - for this exercise its ok to keep the default of No.   

<img width="522" alt="Untitled 21" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/cb945e46-49c3-4001-8ade-1bbad3b637ad">  

To launch a default attack, its just a matter of putting in the URL and clicking on attack. It will be enough to populate the WAF logs and Dashboards.   

<img width="1244" alt="Untitled 22" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/72017029-f17d-4b7f-aead-2c7974d55d8d">   


You can also customise the policy that OWASP Zap will use to attack a website by right clicking on the “Default Context” and selecting “Active Scan”.   


<img width="862" alt="Untitled 23" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/39377828-1d87-4f4d-b197-e7e1114aae68">   

When you start scanning/attacking a website, you will see the progress at the bottom. You can select the “Show Scan Progress” button (where the red arrow is pointing to) to see more details.   

<img width="1704" alt="Untitled 24" src="https://github.com/FastlySE/FastlyForwardLab/assets/113071464/3a3f0a59-af6e-4208-8ab2-d39add9691c4">   


Press the Square next to it to stop the active scan in progress.

### Owasp Zap Exercise Complete

***


