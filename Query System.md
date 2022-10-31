**Speckle Query** is a part of the Grasshopper plugin that has been developed for this project. It enables the user to generate and run **GraphQL** queries on the streams and branches, from inside the Grasshopper. The queries consist of the target stream (or a branch's or commit's URL), a series of key/value parameters to be searched for, and a list of parameters to be returned as a result.

# Architecture

The query system enables searching for objects based on a set of key/value pairs, and returns the ID and URL of the objects that match the query. If specified, it can also return the specified properties of the objects that match the query. The system also allows for the nested queries, where the system can run a second query on the children of the objects that meet the criteria of the first query.  
The query system uses a layered architecture to capture the nesting capabilities of the queries. Each query is defined as a layer with its own key/value pairs and return list. These query layers can be stacked on each other and each query runs on the children of the objects that are returned from its previous layer.

## Query Layers

A query layer is a single query that can be ran on a _Speckle Object_. each commit is also a _Speckle Object_ that holds all the objects of that commit as its children.
A **Query Layer** has a series of criteria (key/value pairs in form of a _Query Parameter_), a list of **Field**s that define the parameters to be returned from each object that matches the criteria. Also, a _depth_ value on each layer defines how deep to into the children tree a child object should be searched for.

### Fields

Defines a list of all the parameters (fields) to has to be returned from the objects that match the query. The ID of the object is a mandatory field that is always returned, even if not enlisted.

### Query Parameters

Each query parameter consists of a **key**, a **value**, and an **operator** that defines the logical operation for testing (==, !=, <, >, <=, >=). The query only returns that has the key, and its value matches the defined value considering the logical operator.  
Each query layer has one or more **Query Parameters**. These parameters are combined using **AND**, meaning the query will only return results that match all the _query parameters_.

## Query Results

# Workflows

## Simple Queries Example

## Nested Queries Example
