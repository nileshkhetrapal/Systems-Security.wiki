# Technical Documentation for OAuth Lab

This documentation provides an overview of steps required to complete the OAuth Lab project. The project involves creating a test and production OAuth application on Github, configuring a Flask web app on an Xubuntu system, monitoring the OAuth process using Firefox developer mode, and cloning and updating the Flask app to an AWS EC2 instance.

## Step 1: Create an OAuth "test" app on Github

1. Navigate to Github and go to the "Settings" menu.
2. Click "Developer settings" and then "OAuth apps."
3. Click the "New OAuth app" button.
4. Fill out the required fields, including the client ID, client secret, and callback URL.
5. Once you have filled out the required fields, click the "Register application" button.

## Step 2: Configure a Flask web app on Xubuntu that uses the Github OAuth "Test" app

1. Install the necessary packages by running the following commands:
  - `apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev`
  - `apt install python3.10-venv`
  - `pip3 install virtualenvwrapper`
2. Create a virtual environment by running the following command: `python3 -m venv venv`
3. Activate the virtual environment: `source venv/bin/activate`
4. Create a directory called "oauthlab" and navigate to that directory.
5. Create a `creds.json` file with the following contents:

jsonCopy code

`{ "client_id":"your_client_id_here", "client_secret":"your_client_secret_here", "authorization_base_url":"https://github.com/login/oauth/authorize", "token_url":"https://github.com/login/oauth/access_token" }`

6. Replace "your_client_id_here" with the client ID from the OAuth Test app you created in Step 1.
7. Replace "your_client_secret_here" with the client secret from the OAuth Test app you created in Step 1.
8. Copy the Flask web app code to a file called `webapp.py`.
9. Import the `json` module and read in the `creds.json` file:

makefileCopy code

`import json fileObject = open("creds.json", "r") jsoncontent = fileObject.read() creds = json.loads(jsoncontent)`

10. Replace the `client_id` variable with the value from `creds.json`: `client_id = creds['client_id']`
11. Replace the `client_secret` variable with the value from `creds.json`: `client_secret = creds['client_secret']`
12. Change the `if __name__ == "__main__":` block to use SSL:

bashCopy code

`if __name__ == "__main__": # This allows us to use a plain HTTP callback os.environ['OAUTHLIB_INSECURE_TRANSPORT'] = "1" app.secret_key = os.urandom(24) app.run(ssl_context="adhoc")`

## Step 3: Monitor the OAuth process using Firefox Developer mode

1. Open Firefox and navigate to the Flask web app you created in Step 2.
2. Open Firefox Developer mode.
3. In the "Network" tab, check "Persist Logs" and "Disable Cache."
4. Click the "Login with Github" button.
5. Follow the OAuth process and observe the logs in the "Network" tab.

## Step 4: Create an OAuth "prod" app on Github

1. Repeat the steps from Step 1 to create a production OAuth app on Github.

## Step 5: Clone and update the Flask app to an AWS EC2 instance - and configure to use the OAuth "Prod" app

After testing the application on the local server, you can now proceed to deploy it on AWS EC2 instance. Here are the steps:

1. Launch an EC2 instance with an Ubuntu operating system.
  
2. Once the instance is up and running, SSH into it using your preferred terminal.
  
3. Update the Ubuntu packages using the following commands:
  
  sqlCopy code
  
  `sudo apt-get update sudo apt-get upgrade`
  
4. Install Python3 on the EC2 instance using the command below:
  
  arduinoCopy code
  
  `sudo apt-get install python3`
  
5. Install pip3 using the command below:
  
  arduinoCopy code
  
  `sudo apt-get install python3-pip`
  
6. Install Git using the command below:
  
  arduinoCopy code
  
  `sudo apt-get install git`
  
7. Clone the Flask app from your GitHub repository to the EC2 instance using the command below:
  
  bashCopy code
  
  `git clone <your_github_repo_url>`
  
8. Navigate to the cloned directory using the command below:
  
  bashCopy code
  
  `cd <your_app_directory>`
  
9. Install the necessary Python packages using pip3 and the requirements.txt file that you created earlier:
  
  Copy code
  
  `pip3 install -r requirements.txt`
  
10. Update the creds.json file with the OAuth “Prod” app details.
  
11. Modify the webapp.py file to use the credentials from creds.json file.
  
12. Run the Flask app using the command below:
  
  Copy code
  
  `python3 webapp.py`
  
13. The Flask app should now be running on the EC2 instance. To access it, open a web browser and navigate to the public IP address of the EC2 instance on port 5000.
  

Congratulations! Your Flask app is now up and running on AWS EC2 instance, and it's configured to use the OAuth “Prod” app.

## Reflections

In this lab, I created an OAuth "test" app on Github and then configured a Flask web app on xubuntu-wan that uses the Github OAuth "Test" app. Next, I monitored the OAuth process using Firefox Developer mode. After that, I created an OAuth "prod" app on Github and then cloned and updated the Flask app to an AWS EC2 instance and configured it to use the OAuth "Prod" app. Finally, I wrote a tech journal and reflection.

One challenge I encountered was in Step 2 when I had to adjust the Flask app so that sensitive data was not mixed with the source code and the application runs over TLS. I overcame this challenge by following the guidance in the demo video and carefully reading the instructions.

One suggestion for improving the lab would be to provide more guidance on how to set up an AWS EC2 instance and how to configure it to use the OAuth "Prod" app. This would make it easier for students who are not familiar with AWS to complete this step.

Overall, I found this lab to be very informative and useful. I learned a lot about OAuth and how it can be used to authenticate users in web applications. I also gained valuable experience in setting up a Flask web app and deploying it to a remote server.