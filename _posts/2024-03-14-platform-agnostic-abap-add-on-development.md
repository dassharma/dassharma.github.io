---
layout: post
title: "Platform agnostic ABAP Add-On Development and use of standard objects in Cloud Development"
date: 2024-03-14
author: Tamit Kumar Das Sharma
categories:
  - "Technology"
tags:
  - "ABAP Development"
  - "Add-on development"
  - "SAP Business Technology Platform"
excerpt: "How to build ABAP add-ons that run on SAP S/4HANA and on the ABAP environment in SAP BTP, and how released C1 APIs fit into that design."
description: "How to build ABAP add-ons that run on SAP S/4HANA and on the ABAP environment in SAP BTP, and how released C1 APIs fit into that design."
image: /images/blog/covers/platform-agnostic-abap.jpg
image_alt: "Caricature of Tamit balancing an on-premise server and a cloud on an ABAP plank"
original_url: https://community.sap.com/t5/technology-blog-posts-by-members/platform-agnostic-abap-add-on-development-and-use-of-standard-objects-in/ba-p/13637199
---

Last year we celebrated ABAP as SAP's programming language as it turned 40 and from the vision and roadmap from SAP it is evident that it is going to stay here for some more decades. SAP has been leading in the Gartner's quadrant for ERP for decades now and this has been possible because of SAP's vibrant partner eco-system.

Having said this, let's turn our focus to one of its advancement, i.e., the ABAP environment in the Business Transformation Platform (commonly know as SAP BTP). With the introduction of SAP BTP in the last couple of years there has been a huge shift of mindset in the development fraternity of SAP. At least in the partner ecosystem now solutions are being developed keeping SAP BTP in mind, i.e., solutions being developed in the partner eco-system are being made more platform agnostic.

To achieve a clean and controlled design paradigm in the cloud environment of ABAP, SAP came up with the ABAP Language Version for cloud which is known as ABAP for Cloud Development. The value for the ABAP Language Version determines which language elements can be used in the development. For example, the language version of ABAP for Cloud Development has a more restricted use and has an extensive list of elements that can be used but not as the language version Standard ABAP where there are no restrictions. [The list can be viewed in Language Elements in ABAP Versions] As mentioned already the language version ABAP for Cloud Development has a more restricted use and therefore not all objects from Standard SAP language version can be used in objects with language version ABAP for Cloud Development. Only APIs having language version as Standard ABAP and with a C1 contract which are released for Use in Cloud Development can be used in the development objects with language version ABAP for Cloud Development. [ABAP for Cloud Development is a good read to understand the concepts of Restricted Language use and API contracts.]

As mentioned before, SAP's partner eco-system has to always go hand in hand with SAP. This means that with the introduction of SAP Business AI Platform, ABAP environment, partners needs to build solutions that are more platform agnostic, i.e., solutions which can run independently on the on-premise solution SAP ERP, SAP S/4HANA and as well on the SAP Business AI Platform, ABAP environment. This is a most widely accepted paradigm in the solution design, otherwise maintenance cost of the code-base would increase exponentially. And anyone from the partner eco-system's development fraternity will agree with the fact that refusing APIs from SAP standard solution makes our life easy and reduces the cost and time of the development life-cycle of the add-on solutions.

To be able to build solutions which are platform agnostic, i.e., would run independently on SAP S/4HANA as well as SAP Business AI Platform, ABAP environment the minimum on-premise version that can be used is the SAP S/4 HANA 1909 version. However, for objects to be deployed to SAP Business AI Platform, ABAP environment it is mandatory that the objects have the ABAP Language Version is set to ABAP for Cloud Development. But then if one tries to make use of any objects from the Standard ABAP, i.e., ABAP Language Version set to as Standard ABAP the following compilation error occurs.

![Compilation error when a Standard ABAP class is used from ABAP for Cloud Development](/images/blog/platform/compilation-error.svg)

*A class whose language version is Standard ABAP, and which is not released for cloud, fails to compile inside an ABAP for Cloud Development object.*

Now since this class belongs to the Standard ABAP Language Version and is not released for use in Cloud the compilation error is displayed. This can be resolved by Adding a Release Contract, i.e., C1 contract in this scenario and marking the object for Use in Cloud Development.

![Adding a C1 release contract and marking Use in Cloud Development](/images/blog/platform/c1-release-contract.svg)

*Adding a C1 contract and marking the object for use in cloud development clears that error. The post says this is not the recommended way to deploy to the cloud.*

This way you can make sure that the standard object can be used in cloud environment, but it is not a recommendable approach as there will be issues in deploying to the cloud environment.

Another scenario is where the development fraternity of the partner eco-system tries to reuse objects from standard SAP solution. And to identify objects with a released API state is cumbersome. But with ADT it can be achieved with using keyword in the properties field of the search. The search can be triggered using Search option from the menu bar and selecting ABAP Object Search, or using the keyboard shortcut of Control + H or using the Open ABAP Development Option or the using the keyboard shortcut Control + Shift + A. [Refer the screenshots below]

![ABAP Object Search in ADT, filtered by a properties keyword for released APIs](/images/blog/platform/adt-object-search.svg)

*ABAP Object Search (Search menu or Ctrl+H) or Open ABAP Development Object (Ctrl+Shift+A) lists released APIs when a keyword is set in the properties field.*

This way one can list out the released API or artefacts for use in SAP Business AI Platform, ABAP environment, i.e., the objects that would always be available for use in SAP Business AI Platform, ABAP environment. [Refer to the blog Searching Development Objects with the ABAP Object Search for better understanding of search options in ADT.]

Originally published on [SAP Community](https://community.sap.com/t5/technology-blog-posts-by-members/platform-agnostic-abap-add-on-development-and-use-of-standard-objects-in/ba-p/13637199).
