# Intro
Create an app for previewing and editing art items info.

# Back-end
1. [Database](https://github.com/wayseven/angular/wiki/Assignment-details#back-end-task-1---database) 
2. [API](https://github.com/wayseven/angular/wiki/Assignment-details#back-end-task-2---api)
3. [Back-end architecture](https://github.com/wayseven/angular/wiki/Assignment-details#back-end-task-3---back-end-architecture)
4. [Caching mechanism (optional)](https://github.com/wayseven/angular/wiki/Assignment-details#back-end-task-4---caching-mechanism-optional)

## Back-end Task 1 - Database

Create an MSSQL database called Museum with the following requirements:
- each art collection can be part of another collection (tree-like structure)
- each collection can have a Name and Type (museum, department)
- collection can have multiple Items
- each Item has a Name, Type (pottery, painting), Description and ImageUrl

For database access, we recommend using EntityFramework ORM. Prepopulate data using SQL script or Seed method. Data should be something like a tree on a mock image.

[to the top](https://github.com/wayseven/angular/wiki/Assignment-details#intro)

## Back-end Task 2 - API

Create .NET Core Web API for Museum project. API should have 3 endpoints:
- GetCollection - returns full collection tree with items
- GetItem - returns only one item
- UpdateItem - updates item
Add server-side validation (custom or using a third-party library)

Bonus: Add security using JWT Tokens or some other mechanism.

[to the top](https://github.com/wayseven/angular/wiki/Assignment-details#intro)

## Back-end Task 3 - Back-end architecture

For backend architecture, we recommend you to use some good practices like CQRS, Repository pattern, etc.

[to the top](https://github.com/wayseven/angular/wiki/Assignment-details#intro)

## Back-end Task 4 - Caching mechanism (optional)

Create caching mechanism using .NET Core MemoryCache. Extend repositories using Decorator Pattern to support caching.

[to the top](https://github.com/wayseven/angular/wiki/Assignment-details#intro)

# Front-end
1. [Express API app](https://github.com/wayseven/angular/wiki/Assignment-details#front-end-task-1---express-api) 
2. [App setup](https://github.com/wayseven/angular/wiki/Assignment-details#front-end-task-2---the-app-setup)
3. [Consuming the data](https://github.com/wayseven/angular/wiki/Assignment-details#front-end-task-3---consuming-the-data)
4. [Using the local storage](https://github.com/wayseven/angular/wiki/Assignment-details#front-end-task-4---using-the-local-storage)
5. [Tree component](https://github.com/wayseven/angular/wiki/Assignment-details#front-end-task-5---tree-component)
6. [Detail preview component](https://github.com/wayseven/angular/wiki/Assignment-details#front-end-task-6---detail-preview-component)
7. [Art preview page](https://github.com/wayseven/angular/wiki/Assignment-details#front-end-task-7---art-preview-page)
8. [Edit details page](https://github.com/wayseven/angular/wiki/Assignment-details#front-end-task-8---edit-details-page)



## Front-end Task 1 - Express API
In order to consume data within the app, you will need to use an express app API and local storage combination.
For express app API you will create two endpoints:

1. "getCollection" which will return data from the [Tree](https://github.com/Bubo-DBM/museum-art/blob/main/tree.json) file
2. "getCollectionById" which will filter and return data from the [Collection](https://github.com/Bubo-DBM/museum-art/blob/main/collection.json) file

**NOTE**

You can copy and paste mock data in the express app mock

[to the top](https://github.com/wayseven/angular/wiki/Assignment-details#front-end)

## Front-end Task 2 - The app setup
In this task, you need to set up an app with needed dependencies and set up a basic app layout.

Note:
_In case if chosen technology is **Angular **we recommend that the app uses angular material for some components and forms, and [angular flex layout](https://github.com/angular/flex-layout) for app layout._
_In other cases, feel free to find a similar solution for the chosen technology._

[to the top](https://github.com/wayseven/angular/wiki/Assignment-details#front-end)

## Front-end Task 3 - Consuming the data
In this task, you need to add the capability to consume data in the following actions:
1. "getCollection"
2. "getItemById"
3. "updateItem"

[to the top](https://github.com/wayseven/angular/wiki/Assignment-details#front-end)

## Front-end Task 4 - Using the local storage
Once data are consumed by the app via express API, you need to store them in local storage. 
So in order to consume data, the app needs first to check local storage, and if there is no data to call an API endpoint.

[to the top](https://github.com/wayseven/angular/wiki/Assignment-details#front-end)

## Front-end Task 5 - Tree component
In this task, you will need to create a tree component for filtering museum art information.

This component will filter art info by the next filters:
1. Type filter (all or painting or potteries)
2. Name filter (match by part of an item name)

Data for this component should be provided via the main service ("getCollection").

**NOTE**

Please pay attention to match filter combinations. I.e. if the filter type is "All" and the filter name can be found in both categories (painting or potteries - the type of the last node level), then the tree should be filtered on both types.
But in case there is selected one type, other type items should be filtered out. I.e. if the filter type is "Painting" and the filter name is "Engl", then only items with the type "painting" should be considered,
and items with other types should be filtered out.

Mock for tree component:
![Tree component](https://github.com/Bubo-DBM/museum-art/blob/main/screen%20tree%20component.jpg)

[to the top](https://github.com/wayseven/angular/wiki/Assignment-details#front-end)

## Front-end Task 6 - Detail preview component
In this task, you will create a Detail preview component, for previewing an item's art data.

This component will show the following data:
1. Art image
2. Art description (contains item title and short description)

The layout for this component will be two rows:
1. Art image 40% of space
2. Art description 60% of space

In the case of the "Art preview" page, the component will show the "Edit" button.
Data for this component should be provided via the main service ("getItemById").

Mock for Detail preview component:
![Detail preview component](https://github.com/Bubo-DBM/museum-art/blob/main/screen%20detail%20component.jpg)

[to the top](https://github.com/wayseven/angular/wiki/Assignment-details#front-end)

## Front-end Task 7 - Art preview page
In this task, you will implement interaction between the tree component and parent page, and the preview component.

By clicking an item in the tree component, the item gets highlighted and the details are shown in the preview component.

Mock for the page:

![Art preview page](https://github.com/Bubo-DBM/museum-art/blob/main/screen%20art%20preview.jpg)

[to the top](https://github.com/wayseven/angular/wiki/Assignment-details#front-end)

## Front-end Task 8 - Edit details page
In this task, you will implement editing and storing updated item data.
By accessing the page user will get a pre-populated form with the item data, on one side, and on the other side user will get a preview of the current state.

The layout for the edit form and preview component is split into two equal columns.

Edit form needs basic validation for inputs, an additional validation (like URL pattern) check is surplus. 

After successfully saving, redirect the user to the "Art preview" page with the selected updated item for the tree and the preview component.

Mock for the page:

![Edit detail page](https://github.com/Bubo-DBM/museum-art/blob/main/screen%20edit-preview%20details.jpg)

[to the top](https://github.com/wayseven/angular/wiki/Assignment-details#front-end)

## Testing
Testing is not mandatory but it will be a great surplus.


## License 
[Wayseven](https://wayseven.com)

[to the top](https://github.com/wayseven/angular/wiki/Assignment-details#intro)

