---
description: >-
  Accessing your Spectrum endpoint from a web application running in the browser
  will likely require CORS configuration to allow your frontend to connect
  successfully.
---

# 🛡️ Setup CORS For Your Endpoint

## ℹ️ What is CORS?

**CORS (Cross-Origin Resource Sharing)** is a browser security feature that restricts web pages from making requests to a different domain than the one that served the web page.

By setting the correct CORS policy on your endpoint, you can allow trusted domains (like your frontend app) to interact with your Spectrum endpoint securely.

### Step 1: Log in to Your Dashboard

1. Visit: [dashboard.spectrumnodes.com](https://dashboard.spectrumnodes.com)
2. Enter your user credentials if logged out.

### Step 2: Navigate to Endpoint Details

1. Identify which endpoint you want to configure in your **Nodes** dashboard.
2. Click the **＞ arrow icon** right of your desired endpoint to view more details.

<div><figure><img src="../.gitbook/assets/Endpoint_Created.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/Endpoints_Regions.png" alt=""><figcaption></figcaption></figure></div>

### Step 3: Add Domains

1. Scroll down and select **Add domains** in the Whitelisted Domains (CORS) tile.&#x20;

### Step 4: Enter Your Domains

1. Type your Domains and **Press Enter** after each one to add them.&#x20;
2. Click **Save Whitelist** to confirm your new CORS policy.&#x20;

<figure><img src="../.gitbook/assets/CORS_Domains.png" alt=""><figcaption></figcaption></figure>

### 🛡️ Best Practices

* Only allow trusted domains.
* Avoid wildcards (\*) in production environments.
* Update your CORS settings if your frontend URL changes.
* Use CORS alongside other security measures (e.g., IP Whitelisting, rate limits).
