1) Install & Run GoPhish


Downloaded the GoPhish release, unzipped, and ran sudo ./gophish.

Adjusted config.json so the admin UI is on 0.0.0.0:3333

Commands

wget https://github.com/gophish/gophish/releases/latest/download/gophish-v<VER>-linux-64bit.zip
unzip gophish-*.zip -d gophish
cd gophish
# config.json → admin_server.listen_url "0.0.0.0:3333", "use_tls": false
sudo ./gophish

![install](https://github.com/mfaustino4786/Phishing-Email-Simulation/blob/main/screenshots/screenshots/.1%20install%20gophish.png)

2) Create Landing Page (SSO portal)


Built a simple SSO login page in Landing Pages → New Page.

Enabled Capture Submitted Data and Capture Passwords.


![createlanding](https://github.com/mfaustino4786/Phishing-Email-Simulation/blob/main/screenshots/screenshots/.10createlandingpage.png)


3) Create Sending Profile (MailHog)


Configured Sending Profiles → New Profile pointing to MailHog.

Verified by using Send Test Email and checking MailHog UI.

Settings

Name: MailHog Local

From: IT Support <it@phish.local>

Host: localhost:1025 (no auth)

![createsending](https://github.com/mfaustino4786/Phishing-Email-Simulation/blob/main/screenshots/screenshots/.11createsendingprofile.png)


4) Create Email Template (SSO Auth Notice)


Email Templates → New Template with a short action request.

Used GoPhish variables {{.FirstName}} and {{.URL}}.

Body (HTML)
<p>Hi {{.FirstName}},</p>
<p>We’re rolling out a security update. Please re-authenticate your account:</p>
<p><a href="{{.URL}}">Open Helpdesk Portal</a></p>
<p>If you have questions, contact IT.</p>

![createtemplt](https://github.com/mfaustino4786/Phishing-Email-Simulation/blob/main/screenshots/screenshots/.14ssoAuthnotice.png)

5) Create User Group (Lab Users)

Users & Groups → New Group with lab-only recipients.

Example entries:
user1@phish.local, User, One
user2@phish.local, User, Two

![users](https://github.com/mfaustino4786/Phishing-Email-Simulation/blob/main/screenshots/screenshots/.16createusrgroup.png)
![groups](https://github.com/mfaustino4786/Phishing-Email-Simulation/blob/main/screenshots/screenshots/.17addgroup.png)
6) Start the Campaign


Campaigns → New Campaign and launched.

Used  landing page, email template, sending profile, and group.

URL set to up server: http://192.168.27.10/ (or http://phish.local/ with /etc/hosts mapping).

![start](https://github.com/mfaustino4786/Phishing-Email-Simulation/blob/main/screenshots/screenshots/.18startcampaign.png)

7) MailHog Inbox (received messages)


Opened MailHog UI: http://192.168.27.10:8025

Verified the phishing emails arrived.

![inbox](https://github.com/mfaustino4786/Phishing-Email-Simulation/blob/main/screenshots/screenshots/.19mailhoginbox.png)

8) Received Email (open one message)

Opened a message and viewed the HTML body.

Confirmed the phishing link ({{.URL}}) is present.

![received](https://github.com/mfaustino4786/Phishing-Email-Simulation/blob/main/screenshots/screenshots/.20receivedemail.png)

9) SSO Credential Gathering (submit on landing page)

Clicked the link, landed on the Helpdesk Login page.

Entered dummy credentials and submitted.

![credential](https://github.com/mfaustino4786/Phishing-Email-Simulation/blob/main/screenshots/screenshots/.21ssocredentialgathering.png)

10) Campaign Dashboard (live results)


Viewed Campaigns →  Campaign to watch metrics update.

Metrics: Delivered, Opened, Clicked, Submitted Data.

![results](https://github.com/mfaustino4786/Phishing-Email-Simulation/blob/main/screenshots/screenshots/.22results.png)

11) View Results (submitted credentials)


Clicked View Results to see per-recipient actions and captured fields.


![data](https://github.com/mfaustino4786/Phishing-Email-Simulation/blob/main/screenshots/screenshots/.23campaigndata.png)
![passwords](https://github.com/mfaustino4786/Phishing-Email-Simulation/blob/main/screenshots/screenshots/.24credentialsgathered.png)









