[Skip to main content](#__docusaurus_skipToContent_fallback)

# Elite Trading API Guide

Copy Page

On this page

# Elite Trading API Guide

This article explains how to create and use an Elite Trading API for Elite Trading Portfolio on Bitget. It also covers where to find the feature, what the API supports, and the current permission and usage limits.

---

## Overview ​

Elite Trading Portfolio now supports copy trading through API. You can create a dedicated Elite Trading API from the Bitget app or website and use it to manage futures copy trading more efficiently. This feature is designed for users who already have an Elite Trading Portfolio.

---

## Before you start ​

Make sure you have already completed the following:

- Created an Elite Trading Portfolio
- Logged in to the correct main account or sub-account
- Completed the required security verification setup

---

## Where to access Futures API Elite trading? ​

You can create and manage your Elite Trading API from both the app and web.

### On the Bitget app ​

Go to Elite Trader Center → Elite Trading Portfolio → API Settings  Open the shortcut panel to find API Settings .

Requirement: You must already have an Elite Trading Portfolio.

### On the Bitget website ​

Go to Personal Center → API Keys → Elite Trading API Key

Requirement: You must already have an Elite Trading Portfolio and select the correct main account or sub-account.

---

## How to create an Elite Trading API? ​

You can create a Elite Trading API in three steps.

### Step 1: Open the Elite Trading API Management page ​

1. - From the app or website, go to Elite Trading API Management.
2. - Click Create Elite Trading API to start.

### Step 2: Complete security verification ​

1. - Enter your passcode and complete the required security verification.
2. - After verification is successful:
3. - The system automatically generates an API Key
4. - A default API name is assigned, such as Elite Trading 01

### Step 3: View and save your API credentials ​

1. - After the API is created successfully, the page displays: API Key HMAC Key (Secret Key)
2. - Store these credentials securely after creation.

---

## API limits and important rules ​

Please review the current scope before integration.

### API key limit per portfolio ​

Each Elite Trading Portfolio can create up to two API Keys.

### Supported features ​

The Elite Trading API currently supports:

- Placing orders for elite trading futures pairs
- Canceling orders
- Amending orders
- Querying elite trading positions
- Querying active orders
- Querying position history
- Querying order history
- Accessing Unified Account trading APIs, the same as the standard API

### Not supported ​

The Elite Trading API does not currently support:

- Spot trading
- Futures trading for non-elite-trading pairs
- Isolated margin mode
- One-way position mode
- Account mode switching

The following features are still under development:

- Adjusting leverage for trading pairs
- Fund transfers

---

## API permissions ​

By default, a newly created Elite Trading API includes these permissions:

- Elite trading position read/write — View and modify elite trading positions
- Elite trading order read/write — Place, cancel, and amend orders
- Unified account trading read/write — Access standard trading APIs

You can also switch the API permission mode to Read Only .

---

## Important notes before deleting a Elite Trading API ​

You can remove an API key at any time. Please note the effects below.

### Delete a single API ​

When you delete one API key:

- That API key becomes invalid immediately
- It can no longer be used for any request

### Close the Elite Trading Portfolio ​

When you close the Elite Trading Portfolio:

- All API keys under that portfolio are deleted automatically

---

## Technical integration reference ​

The trading APIs used for Elite Trading Portfolio are the same as the Unified Account Trade APIs. This means you can directly integrate using the existing Unified Account trading interfaces for actions such as:

- Placing orders
- Modifying take-profit and stop-loss settings
- Canceling orders
- Querying order history

No separate trading API framework is required for this feature. For detailed endpoint-level development guidance, refer to the official API documentation.

---

## Tips for secure API usage ​

To protect your account and trading activity, we recommend that you:

- Store your API Key and Secret Key in a secure environment
- Limit access to trusted systems only
- Use Read Only mode when trading access is not required
- Delete unused API keys promptly
- Review portfolio-level API usage regularly

---

## FAQs ​

1. - Who can create an Elite Trading API?  Only users who have already created an Elite Trading Portfolio can create an Elite Trading API.
2. - Can I create an Elite Trading API on both the app and website?  Yes. You can create and manage your Elite Trading API from both the Bitget app and website.
3. - How many API keys can I create for one Elite Trading Portfolio?  Each Elite Trading Portfolio can create up to two API Keys.
4. - Does the Elite Trading API support spot trading?  No. The Elite Trading API currently does not support spot trading.
5. - What happens if I close my Elite Trading Portfolio?  If you close the Elite Trading Portfolio, all API keys under that portfolio are deleted automatically.

### How was your Reading Experience with us?

★

★

★

★

★

Feedback

- Overview
- Before you start
- Where to access Futures API Elite trading? On the Bitget app On the Bitget website
- How to create an Elite Trading API? Step 1: Open the Elite Trading API Management page Step 2: Complete security verification Step 3: View and save your API credentials
- API limits and important rules API key limit per portfolio Supported features Not supported
- API permissions
- Important notes before deleting a Elite Trading API Delete a single API Close the Elite Trading Portfolio
- Technical integration reference
- Tips for secure API usage
- FAQs