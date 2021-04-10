## Introduction

Have you ever wish there was a service that aggregates data of dating locations/ideas, with that specific purpose?

That is an idea we can try to make happen. 

Currently, map apps like Google Maps are too broad for this sort of thing. 
We have apps like Yelp that handle our restaurant cravings, now let us create one that can handle our dating needs.

This app should be able to filter locations/ideas based on one's dating needs, whether it's a first date or a dating night for couples, whether it's a chill date or a romantic one, or whether it's private or great for group dates. The great thing this app could provide though is a platform for reviews specific to how a location can fulfill our dating needs!

## Weekly Status Report
[Weekly Status Report 2/6](https://docs.google.com/spreadsheets/d/e/2PACX-1vSESY2VWIqnNo_Vy5iBTOhDvdT6ZGRO-rLMZvNgcgZcLHLTsqGlCu7YZlt-bbrFZQQeXEvEDMBNxmDk/pubhtml)

[Weekly Status Report 2/13](https://docs.google.com/spreadsheets/d/1Jt3ZLz35qIbQCGhR9GLUZ6NJ0qxygn1VwK3Outrs25k/edit#gid=676720049)

[Weekly Status Report 2/20](https://docs.google.com/spreadsheets/d/e/2PACX-1vQUY6FmG8AnhANol5IOTJnEEVL52HUgNHPGdxZiI8VT63h-a_KSgnwJrVIjzidCL0YY9Y_OqN9vxVTQ/pubhtml)

[Weekly Status Report 2/27](https://docs.google.com/spreadsheets/d/e/2PACX-1vRHqDdcAmc0qRnIsxDI-Qbz3R1CQDKFB78PnZc436rG5c2pC92U5R1XgHZuHCfwd1iJb9P5fdBp1wJF/pubhtml)

[Weekly Status Report 3/6](https://docs.google.com/spreadsheets/d/e/2PACX-1vSsdNNktTcMVWVXHbCyjlbbLxl3Y2cZcPkTrpbz0G2PfoDQmG8Qv1pW3oPlpZ4PNWgneugpEvTbTGCq/pubhtml)

[Weekly Status Report 3/13](https://docs.google.com/spreadsheets/d/e/2PACX-1vSKNnK8EY9vkB8__svvt4wDvRdbLQ--j15Ffh0br6eiUlBskbl0HfyEXC01EVNTFPa9JJlXNX9zjJn4/pubhtml)

[Weekly Status Report 3/20](https://docs.google.com/spreadsheets/d/e/2PACX-1vTMOGGzm_avUHF0PhwqapDpXCz1M90kmRYOGyK51jKVzmQDYeCdAIshOd_phWONhvhl22l0t8XyRH2U/pubhtml)

[Weekly Status Report 3/27](https://docs.google.com/spreadsheets/d/e/2PACX-1vSPc1lwou-lp1osRc3BOhOQl1kWOr7v6H6ilbhbk02uO8DTWm165AjFcf5P2z_4rUuJQSKXP6v5FIg4/pubhtml)

[Weekly Status Report 4/3](https://docs.google.com/spreadsheets/d/e/2PACX-1vSYBjuxN7QBoIbgiGDOs4-zOqZpzAVI8VPaYfkHYluXEQFVhZbioRDytnbhd4AmSrE7ZAlqe09KGzX5/pubhtml)

[Weekly Status Report 4/10](https://docs.google.com/spreadsheets/d/e/2PACX-1vQCKg-D1gOqeQyA1GFCDUs66IanXAxaz5vTy6LoQr8hnGWUvXUe-WzcRevajLleyEQrN-LTmA2qt9Rn/pubhtml)

## Project Team

![Organizational Chart](https://docs.google.com/drawings/d/e/2PACX-1vR8rDc-qPd6A_biARAb1HrZjiwzEiAaytUhIAuYRJTCl9Y6oV8IB6GTPFUAsTGjkCHtd4EQdAdEO-sg/pub?w=720&h=540)

[View Definition of Project Roles Here.](https://docs.google.com/document/d/e/2PACX-1vQVwezj0e3_azhqZuBNv7xtMKLzr4aVVUaTpvzdujTu8dmzanMLJfyoay_nEPFCP2Hp4u7fugENqKPj/pub)

* Sam Meng - Chief Architect, Backend Developer
* Justin Yu - Project Manager, Frontend Developer
* Zach Richards - UI/UX Designer, Frontend Developer
* Brandon Scott - Test Manager, Developer
* Zhi-Hao Tsai -  Database Manager, Developer

## Project Requirements
[See Project Requirements Page here](https://docs.google.com/document/d/e/2PACX-1vRvcn8JaJ2NXbEa687vdlOeKOHsx_kvWBMnSh2XraTJPxwFDSFUkI4HYbWpMDUh0Ko5Yz4FWxbCwca5/pub)

## PERT chart and Gantt Chart
[PERT Chart](https://drive.google.com/file/d/1SRrVSGnvSeXqM0rMLB2LqPg6D6IZr77R/view?usp=sharing)

[Gannt Chart](https://docs.google.com/spreadsheets/d/e/2PACX-1vT4rdQqdoDY63dlEt9tb1JF-QsdtWzrZGqdmmpCoJtb9QMA_dwBYavuEkZ6bRJCXiUcqscv4M0aMyKA/pubhtml)

## Architecture and Design
[Architecture and Design](https://docs.google.com/document/d/e/2PACX-1vR0mULbbhbDkHOf9FDNSMlsrBJym15W7Bve6Gg2zGMpgn_Qw84IoF-m0CnjtAa6d3fWcSRp3j89A2TW/pub)

## Quality Assurance Plan
[Quality Assurance Plan](https://docs.google.com/document/d/e/2PACX-1vSRiLaAaRtCihQRVkNOnI0VOECXOnWr_82q-GsHJ8Hl09yLx98I0ZFsEGD1OXLGDsIEZOpFhbfZ-IEz/pub)

### Back-End

#### API Priorities
1. Login (User information)
2. Storage of Ratings and Ideas
3. Access to location information via Google Maps API
4. Filtering (storing of tags)

#### Technologies
* Spring Boot and Java for Backend (Access Database and Accept API calls)
* Call Google Maps API for location data
* Database: Firebase from Google
* App Engine from Google

### Front-End

#### Technologies
* Flutter
* Focus on Mobile Apps

#### Functionality Priority
1) Login Page
2) Map and Search
4) Rating System, leaving reviews
3) Add new Date Idea Interface
6) Filters based on Interests
5) Profile Page

