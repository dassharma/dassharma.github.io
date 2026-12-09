---
layout: post
title: "SLA milestone calculation affected due to new holiday introduced"
date: 2019-01-28
author: Tamit Kumar Das Sharma
categories:
  - "CRM and CX"
tags:
  - "C4C Service"
  - "SAP Cloud for Customer add-ins"
  - "SAP Service Cloud"
  - "cloud"
  - "customer relationship management"
  - "sap"
  - "Technical Articles"
excerpt: "Why a newly added holiday can be ignored by SLA milestone calculation, and how to refresh the working calendar so the new day is respected."
description: "Why a newly added holiday can be ignored by SLA milestone calculation, and how to refresh the working calendar so the new day is respected."
image: /images/blog/covers/holiday-sla.svg
image_alt: "Hand-drawn cover of a calendar gaining a holiday sun while an SLA clock is nudged forward"
original_url: https://community.sap.com/t5/crm-and-cx-blog-posts-by-sap/sla-milestone-calculation-affected-due-to-new-holiday-introduced/ba-p/13405002
---

### Business Scenario

SAP cloud for customer (C4C) [renamed to C4 Hana Service Cloud) delivers standard calendars as  **working calendars** and **holiday calendars** for different regions which needs to be configured in the system. This is a prerequisite for **Service Level Agreement (SLA) milestone calculation**. Sometime’s certain calendar days are declared as **ad hoc holidays** which are then needed to be maintained or introduced in the holiday calendar by extending them. Considering such a scenario, where in the customer has maintained certain holidays which were not there initially, the SLA milestone calculation must respect these dates and calculate the milestones.

But, sometimes it is observed that the result of a specific milestone calculation is incorrect as it did not respect the ad hoc holidays (introduced at a later period) maintained in the holiday calendar.

###### To know how to create a custom working and holiday calendar kindly refer to the following material – <https://blogs.sap.com/2016/11/02/how-to-create-new-working-calendars-holidayworking-day-for-a-not-listed-country-cloud-for-customer/>

### Root Cause Analysis

Such a situation occurs when the special holidays are added to the **holiday calendar** and the **working calendar** to which this holiday calendar is associated is not updated with the change. This leads to a wrong SLA milestone calculation, probably providing a result date which is a holiday in some cases.

### Solution

In such cases, the customer needs to manually refresh the working calendar, so that it is updated with the newly added days as holidays. The following steps need to be carried out to manually refresh the working calendar.

1. Find the service level ID which is affected. i.e. the service level responsible for the milestone calculation which resulted in a incorrect result. Then go to the **Service Levels** Work-Center view. ***(Service Entitlements Work-Center View > Service Levels Work-Center View)***  
   **Example**: *Service Level – MCSL-0004 [Superior Service Level US (EST)]*  
   ![ServiceLevels](/images/blog/holiday/ServiceLevels.png)
2. Edit the selected service level – **MCSL-0004** by selecting the edit option.  
   ![ServiceLevels 1](/images/blog/holiday/ServiceLevels-1.png)
3. Go to the **Operating Hours** facet in the Service Level maintenance screen and change the status of the active service level to blocked to make the service level editable.  
   ![ServiceLevels 2](/images/blog/holiday/ServiceLevels-2.png)
4. Next you need to edit the **Start Time/End Time** of the service level operating hours by a minute and save and activate and again save the service level.  
   ![ServiceLevels 3](/images/blog/holiday/ServiceLevels-3.png)
5. You need to again **revert** the changes and then save and activate the service level. (Follow steps 3 and 4).  
   ![ServiceLevels 4](/images/blog/holiday/ServiceLevels-4.png)

### Conclusion

The above mentioned activity will refresh the working calendar and all the newly declared holidays in the Holiday calendar will be taken into consideration. Now all the milestones that will be calculated will respect the newly declared holidays for calculation.

Originally published on [SAP Community](https://community.sap.com/t5/crm-and-cx-blog-posts-by-sap/sla-milestone-calculation-affected-due-to-new-holiday-introduced/ba-p/13405002).
