---
layout: post
title: "Signatures ~ Default it in SAP Service Cloud"
date: 2019-08-11
author: Tamit Kumar Das Sharma
categories:
  - "CRM and CX"
tags:
  - "SAP Service Cloud"
  - "C4C Service"
  - "SAP Cloud for Customer add-ins"
  - "SAP Customer Relationship Management"
  - "Product Information"
excerpt: "How an administrator defines corporate signatures in SAP Service Cloud and how an agent defaults one for replies and forwards."
description: "How an administrator defines corporate signatures in SAP Service Cloud and how an agent defaults one for replies and forwards."
image: /images/blog/covers/email-signatures.svg
image_alt: "Hand-drawn cover of an agent choosing a default handwritten signature for an outgoing service email"
original_url: https://community.sap.com/t5/crm-and-cx-blog-posts-by-sap/signatures-default-it-in-sap-service-cloud/ba-p/13398364
---

# Business Use Case:

Signatures are widely used in an organisation on every response sent out of the organisation, especially when it is as a response to a ticket or a case of that organization. Using this feature of the SAP Service Cloud an organization can achieve harmonized responses being sent out from different divisions.

Consider the following example. ABC corporation is a leading manufacturing organisation which provides spare parts to the reputed manufacturers of the automobile industries. ABC corp has various divisions pertaining to the different spare parts being used in the automobiles.

- Division 1: Related to Nuts & Bolts
- Division 2: Manufactures shafts
- Division 3: EMP Processors

Now in such a huge organisation, division 1 have a different signature than division 2, and agents have to be very specific about these when they are sending an email interaction.

With this new feature this can be achieved easily. An admin user can define the signatures for each line of business in the system and then an agent can log in to the system and apply the signature using the default signature functionality.

## Procedure to use this feature:

### Admin User

The end user with administrative priviledges needs to specify the signatures in the system.

#### Steps to create signature in the system:

- Go to **Templates** Work Centre View under Service Work Centre Floor-plan.![Screenshot 2019 08 12 at 2.26.12 AM](/images/blog/signatures/Screenshot-2019-08-12-at-2.26.12-AM.png)
- Select the **New Template** option to open the Quick Create.  
  ![Screenshot 2019 08 12 at 2.31.57 AM](/images/blog/signatures/Screenshot-2019-08-12-at-2.31.57-AM.png)

Create as many signatures required by the organisation. While doing so the user should remember to ***set the signature as corporate*** or else other users won’t be able to see the signature.

### Service Agent:

The service agent needs to select the signature dedicated for his/her division.

#### Steps to set default signature:

- Go to **Settings** option available for every user.  
  ![Screenshot 2019 08 12 at 2.39.16 AM](/images/blog/signatures/Screenshot-2019-08-12-at-2.39.16-AM.png)
- Then select **My Email Settings** from the available options.  
  ![Screenshot 2019 08 12 at 2.44.08 AM](/images/blog/signatures/Screenshot-2019-08-12-at-2.44.08-AM.png)
- Next click on the **edit** option (the **pencil icon**) to pull up the available signatures in the system.  
  ![Screenshot 2019 08 12 at 2.46.49 AM](/images/blog/signatures/Screenshot-2019-08-12-at-2.46.49-AM.png)
- The user needs to **Select** the appropriate signature from the list (above step) pertaining to his/her division in the organisation and click on **Save/Save and Close**.  
  ![Screenshot 2019 08 12 at 2.49.09 AM](/images/blog/signatures/Screenshot-2019-08-12-at-2.49.09-AM.png)

Now when the user replies to or creates an interaction in a ticket, the signature (set via My Email Settings) is applied by default.  
![Screenshot 2019 08 12 at 2.53.12 AM](/images/blog/signatures/Screenshot-2019-08-12-at-2.53.12-AM.png)

##### *Note: This can also be used by an end user to default their own signature.*

Originally published on [SAP Community](https://community.sap.com/t5/crm-and-cx-blog-posts-by-sap/signatures-default-it-in-sap-service-cloud/ba-p/13398364).
