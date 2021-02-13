# Library of Peers
Name subject to change. Feel free to suggest better ideas.

### Potential Names

* Bookshelf
* ShelfShare or ShareShelf
* Alexandria
* iHave
* Collectors Catalog/Files/Register/Store

## The Problem

Johnny owns a lot of books, movies, and games.

Johnny goes to lots of thrift stores but forgets what books he already owns.

Johnny buys board games for his family, but always buys them games they already have.

Johnny wants to watch all 6 \*good\* Star Wars movies this weekend, but the copies at the public library won't be available until 2023.

Johnny needs to download Library of Peers!

## The Solution

Library of Peers crowd-sources media ownership among friends and family. It is a mobile app for tracking which books, movies, music, and games you and your friends own. You download the app and build your own digital catalog, just like at a library. Then, you can reference this catalog when out shopping to prevent redundant impulse buys. You can also connect to friends' accounts to see what they own. That way, you can consult their lists to borrow books, movies, and games, as well as avoid buying them something they already have.

Media Types: Books, Movies, Board Games, Misc, add your own as well

For the other category: Pick from list of less-common items

When you want to borrow an item: Id card w/ contact info

Which items can be borrowed: Private/Public - who can see the items; Borrowable - can be borrowed or not

## The Stack

Below is the current plan, subject to change based on group members' expertise.

### Back End

Java w/ API Gateway and Lambdas through AWS.

### Database

MySQL through BYU

### Front End

We'll start with stage 1 and see how far we make it before the semester ends.

* Stage 1: Android
* Stage 2: Website (likely w/ React or Angular)
* Stage 3: iOS

Ideas: Flutter for the app, maybe website first, maybe stage 2.5 that's more features

## Other Cool Functionality (to be added in future versions)

If we have time, we'll add this functionality:
* Notifications of incomplete series of books or movies you own
* Recommendations of items similar to yours (take inspiration from Netflix's algorithm)
* Ability to search all of friends' catalogs for a specific item
* Track to whom you've lent a given item
* Push notifications reminding you to return borrowed items
* Automatic barcode scanner for adding items to your catalog
* In-app messaging system
* Auto-fill info when adding books
* Auto-grab book/movie covers, icons, etc.
* Filter catalog by genre

## Deliverables

1. [Team Organization](https://cheneycreations.com/cs428/TeamOrganizationChart.png)
2. [Requirements](https://docs.google.com/spreadsheets/d/1MiJBsG4lmiIKYVXaBiGn5zciwaYpNgDlByQK0nXOunc/edit?usp=sharing)

## Status Reports

1. [Feb 6](https://drive.google.com/file/d/13f2fKW-t87H5AaVmCZWAayBGG5gJnVZQ/view?usp=sharing)

## Roles

### Leadership

**Project Manager - Matthew Cheney**
* Defines and interprets project requirements
* Hosts weekly team meetings
* Prepares and presents reports to investors (aka professor and TA)
* Receives progress reports

**Chief Architect - Jason McDonald**
* Oversees implementation of project requirements
* Receives progress reports
* Receives QA reports

### Front End

**UI/UX Guru - Sam Smith**
* Designs and implements user interface
* Reports on status of front end to leadership
* Assists The-Man-Behind-The-Curtain

**The-Man-Behind-The-Curtain - Jordan Hall**
* Implements functionality behind the user interface
* Assists UI/UX Guru

### Back End

**API Artiste - Christian Lewis**
* Builds handlers for API endpoints
* Assists Database Dogg

**Database Dogg - Chayston Wood**
* Manages database schema
* Connects database to back end
* Assists API Artiste

**Config Contractor - Matthew Cheney**
* Sets up database on remote server
* Provides connection credentials to Database Dogg

### HTTP Bridge

**Front End Ambassador - Jordan Hall**
* Coordinates the needs of the front end with Back End Ambassador and Chief Architect

**Back End Ambassador - Christian Lewis**
* Coordinates the needs of the back end with Front End Ambassador and Chief Architect
* Sets up back end deployment (API Gateway, Lambda, etc.)

### QA

**Integration Guy - Jason McDonald**
* Responsible for integration tests of the entire system
* Reports on QA to leadership
* Assists Unit Test Guy

**Unit Test Guy - Chayston Wood**
* Responsible for unit tests of the entire system
* Assists Integration Test Guy