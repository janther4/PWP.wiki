# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: The API is designed to simplify the inventory management process within a retail environment. Its primary function is to handle real-time tracking, updating, and maintenance of product inventories, acting as a bridge between inventory data and client applications. While it doesn't cover all aspects of retail operations, it focuses specifically on inventory related tasks, making it a specialized component within a larger retail management system. Its integration ensures efficient and accurate inventory control, helping maintain product availability, optimize stock levels, and improve overall sales performance.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: The API allows users to access, add, and update the content of an online store catalog, which includes customer information and their product orders. Each order contains products, each with a stock quantity available in the warehouse.

Customer data and order history are stored in the catalog. The API supports GET, POST, PUT, and DELETE methods for interacting with the data. Communication with the API is done via HTTP requests, and the backend is built using Python and the Flask framework to manage data stored in an SQLite database.

The database stores product details such as product ID, description, price, and quantity. Information retrieved from the database is returned in JSON format, which the client then processes into readable content.

flowchart LR
    %% ===== Top: API capabilities =====
    subgraph API_Operations[API Operations]
        OP1["GET: Fetch product / customer / order / stock info"]
        OP2["POST: Add product / customer / stock"]
        OP3["PUT: Update product / customer / stock info"]
        OP4["DELETE: Delete product, customer info, stock, order"]
    end

    %% ===== Data Models =====
    subgraph Models[Data Models]
        CUSTOMER["CUSTOMER\n{\n id\n firstName\n lastName\n email\n phone\n}"]
        ORDER["ORDER\n{\n id\n customerId\n created_at\n}"]
        PRODUCT_ORDER["PRODUCT_ORDER\n{\n id\n orderId\n productId\n quantity\n}"]
        PRODUCT["PRODUCT\n{\n id\n name\n desc\n price\n}"]
        STOCK["STOCK\n{\n productId\n quantity\n}"]
    end

    %% ===== Main Components =====
    Client[Client]

    API["API\n(Python + Flask)"]

    DB[(DB\nSQLite)]

    %% ===== Communication =====
    Client -->|HTTP + URL\nJSON| API
    API -->|JSON| Client

    API -->|SQL query| DB
    DB -->|Result set| API

    %% ===== Client → API routes =====
    Client -.->|"POST /products/add\n/<customer>/<order>/"| API
    Client -.->|"PATCH /storage/{product}"| API
    Client -.->|"DELETE /storage/{product}"| API
    Client -.->|"GET /products/{product}\n/storage\n/customer\n/order"| API

    %% ===== API → DB actions =====
    API -->|INSERT Order / Product| DB
    API -->|UPDATE Product / Stock| DB
    API -->|DELETE Product| DB
    API -->|SELECT Product / Stock| DB

    %% ===== Logical relations =====
    CUSTOMER --> ORDER
    ORDER --> PRODUCT_ORDER
    PRODUCT --> PRODUCT_ORDER
    PRODUCT --> STOCK


---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: Client: Online Storefront A web-based interface that allows customers to browse the catalog, search for products, place orders, and view order history. It uses the Web API to:

GET: Retrieve product details and order history. POST: Create new orders. PUT: Update shopping cart contents. The API responds with JSON data, which the client processes into a user-friendly format. Service: Inventory Management System A system that keeps the warehouse inventory synchronized with the API. It ensures:

Monitoring and updating stock levels. Automatically adjusting inventory for new shipments. Removing out-of-stock products. It uses the Web API with GET requests for stock data and PUT/DELETE requests to update or remove products, ensuring accurate catalog data and smooth operations.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: [Fake Store](https://fakestoreapi.com/) API provides an interface between a web application, the backend of an online store, and its database. It serves a similar purpose to our planned API and is commonly used for developing and testing e-commerce applications.

The Fake Store API follows REST principles and supports all HTTP methods: GET, POST, PUT, PATCH, and DELETE.

While the Fake Store API is designed for use by customer-facing clients, our API will be primarily used by a sales application, making the client for our API different from those typically using the Fake Store API.

---

# Use of AI

---

:pencil: We used ChatGPT to summarise our thoughts and rephrase some sentences. 

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|----------|-------------|-------------------|
|API Description|Both|1|
|Main concepts|Both|1| 
|API uses|Both|1| 
|Related Work|Both|0.5| 
