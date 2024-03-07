### Installation and Activation

**Test steps:**

1. Install and activate the Stream plugin

**Expected Result:**

The plugin should install and activate without errors, and the Stream menu option should appear in the WordPress admin menu

---
### Basic Functionality

**Test steps:**
1. Log in as a user and perform various actions on the website

**Expected Result:**

The Stream activity stream should capture and display the logged-in user actions in real-time

---
### Filtering by User

**Test steps:**

1. Filter the activity stream by a specific user

**Expected Result:**

The stream should display only the actions performed by the selected user

---
### Filtering by Role

**Test steps:**
1. Filter the activity stream by a specific user role

**Expected Result:**

The stream should display only the actions performed by users with the selected role

---
### Filtering by Context

**Test steps:**

1. Filter the activity stream by a specific context (e.g., posts, users, settings)

**Expected Result:**

The stream should display only the actions related to the selected context

---
### Filtering by Action

**Test steps:**
1. Filter the activity stream by a specific action (e.g., create, update, delete)

**Expected Result:**

The stream should display only the actions that match the selected action type

---

### Filtering by IP Address

**Test steps:**

1. Filter the activity stream by a specific IP address

**Expected Result:**

The stream should display only the actions performed from the selected IP address

---
### ElasticPress Integration

**Test steps:**
1.  Install and activate ElasticPress Stream

**Expected Result:**

The ElasticPress Stream should be enabled, and there should be options in the settings to configure the connection to Elasticsearch

---

### Data Storage in Elasticsearch

**Test steps:**

1. Perform user actions and verify that the data is stored in Elasticsearch

**Expected Result:**

The activity stream should capture and store data in Elasticsearch, providing faster and more efficient access to the logged information

---
### Off-Site Storage

**Test steps:**
1.  Confirm that data is stored off-site in Elasticsearch

**Expected Result:**

The plugin should securely store data in Elasticsearch, enhancing security and preventing bloating of the local MySQL database

---

### Performance Testing

**Test steps:**

1. Log a large number of actions and measure the performance

**Expected Result:**

The ElasticPress integration should demonstrate improved performance compared to the core Stream plugin, especially as the volume of logged actions increases

---
### Security

**Test steps:**
1.  Verify that sensitive information is not exposed in the activity stream.

**Expected Result:**

No sensitive information should be visible to non-administrator users, ensuring that the logged data is handled securely

---
### Uninstallation

**Test steps:**
1.  Deactivate and uninstall both the Stream and ElasticPress Stream plugins

**Expected Result:**

The plugins should deactivate and uninstall cleanly without leaving any residual data or causing errors

---