---
layout: post
title: "Handling of Multiple – Channel E-mail addresses in the TO or CC field"
date: 2019-08-10
author: Tamit Kumar Das Sharma
categories:
  - "CRM and CX"
tags:
  - "C4C Service"
  - "SAP Cloud for Customer add-ins"
  - "SAP Customer Relationship Management"
  - "SAP Service Cloud"
  - "Product Information"
excerpt: "How SAP Service Cloud can open a separate ticket per email channel when a message lists more than one channel in TO or CC."
description: "How SAP Service Cloud can open a separate ticket per email channel when a message lists more than one channel in TO or CC."
image: /images/blog/covers/multichannel-email.svg
image_alt: "Hand-drawn cover of one customer letter splitting toward two different service mailboxes"
original_url: https://community.sap.com/t5/crm-and-cx-blog-posts-by-sap/handling-of-multiple-channel-e-mail-addresses-in-the-to-or-cc-field/ba-p/13399296
---

In this blog we will be talking about how an admin user can configure the SAP Service Cloud to handle multiple email channels present in the TO or CC address. But before we move forward let’s understand the concept of email flow and channels.

Here an email channel is the email ID exposed to customers for communicating with the company. This is the email ID where we write to in case we need some information or support. 

For more information on email channels kindly refer to the following blog – <https://blogs.sap.com/2016/06/14/sap-hybris-cloud-for-service-email-channels/>

![Email data flow single](/images/blog/multichannel/email_data_flow_single.png)

In the above diagram we can see a typical data flow of email from customers device to SAP Service Cloud via organisations dedicated mail server. Suppose Jhon needs a specific information about a product and hence decides to write an email to *help@xxx-company.com.* Now this email is received at the SAP mail server dedicated to the address (*help@xxx-company.com*). It is this mail server which then automatically forwards the email to SAP Service Cloud which is then converted to a ticket.

![Email1](/images/blog/multichannel/email1.png)

For the above email, the following ticket is created in the system.

![Ticket created from a single channel email](/images/blog/multichannel/ticket1.png)

It is also possible that Jhon decides to write the email for product information to *support@xxx-company.com* as well as *help@xxx-company.com* as he is unsure of the proper email address.

![Email data flow](/images/blog/multichannel/email_data_flow.png)

In this case the dedicated mail servers (*help@xxx-company.com* & *support@xxx-company.com*) send the email to SAP Service Cloud.

![Email2](/images/blog/multichannel/email2.png)

For the above email, following tickets are created with same email channel.

![Tickets created when two channels receive the same email](/images/blog/multichannel/ticket2.png)

So when an agent replies to these emails the from address is set to *help@xxx-company.com*for both the tickets, which is the first email channel in the TO address. 

SAP Service Cloud has released a feature in which the customer can handle multiple channel in the TO address. Previously, two tickets used to be created with the same email channel ID. With the current enhancement, two separate tickets can be created for the different channels. However, to make use of this feature customer needs to adapt the email MIME being forwarded to SAP Service Cloud.

## Procedure to use this feature:

#### Adaptation Required:

The email MIME can be enhanced with custom headers to default the mail box from which the email is being forwarded to SAP Service Cloud or they can use the ‘envelope-from’ attribute in the received from header.

#### Enabling the feature in SAP Service Cloud

To enable the feature to handle multiple email channel in the TO address, following steps need to be carried out by the admin user.

1. Go to Administration ~> Service & Social WC View.
2. Open Ticket Configuration under Tickets.
3. Look for Email Channel Configuration form
4. Enable Handle multiple email channel in TO address (switch on the button)
5. On turning on the feature, detail section opens up containing the mime-header from which the application will read the value of the email channel. By default this value is set to the attribute ‘envelope-from’ of the received from header.
6. To change this value click on the edit button and enter the custom header value. Once the default value (envelope-from) is changed, application will read from the custom header in the mime, the name that will be maintained here.  
     
   *Note: In case of using custom header, MIME should be adapted to only pass the email channel in the custom  header. (e.g. – X-Custom\_Header: email.channel@domain.com )*

![EmailConfigurationUI](/images/blog/multichannel/EmailConfigurationUI.png)

Once this feature is enabled and adjustments are done in the corresponding mail servers, if an email is sent to multiple email channels in the TO/CC address for every channel a ticket will be created in the SAP Service Cloud with the channel set to the corresponding channel in the custom header or the envelope-from.

One more thing to be noted here is that when this feature is active, when an agent replies to such a ticket interaction, all channels will be removed from the TO?CC address so that the outbound email is not threaded back as an inbound email interaction to the same ticket. Also an information message is displayed on the UI stating the same.

Limitation:

- Channel address maintained in custom header but not in TO/CC. In this case, email activity is created with blocking reason code and will be available in Unassociated email list.
- Channel address in custom header and also present in TO/CC, but not a valid channel. In this case, activity created with first channel in TO address field.
- Channel address present in custom header and is only present in BCC, then the email will land in unassociated email list (if BBC is allowed for B2B scenario is scoped).

#### Blocking Reason: Inconsistent channel address in custom/envelope-from header in mime

Originally published on [SAP Community](https://community.sap.com/t5/crm-and-cx-blog-posts-by-sap/handling-of-multiple-channel-e-mail-addresses-in-the-to-or-cc-field/ba-p/13399296).
