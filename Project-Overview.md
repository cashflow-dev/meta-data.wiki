# Project Overview

CashFlow - An application that lets you track and manage personal finances. Incomes, expenses, loans, savings, budgets, etc. 

The project will have no finish line, so we work with one step at the time before moving on to the next one. The first ones that I’ve in mind are these:

1. REST API (Might be rewritten into microservices later on)
2. CLI
3. GraphQL gateway 
4. React + Apollo web app.

**Open Source Licence: GNU GPLv3**

Since it’s open source and voluntary you put in how much or how little time you feel like. 

If you got suggestions for a feature or similar open an issue and label it with _“feature-suggestion”_.

During the first few weeks I (Johan) will not write any code on my own, and instead focus on support and get everyone started. So if you need help with anything just ping me.

**All written in TypeScript (or JavaScript if you would like), everything tested (or skip tests if you like)**

# Functional Requirements

## REQ01

User should be able to add an income/expense/saving/budget either as a one-time event or as a recurrent event e.g salary 25th every month. The user should be able to add which account the money should be added to/removed from, as well as the amount and currency.

## REQ02

A user should be able to mark an event as “done”. Which will trigger a transaction.

## REQ03

Recurrent savings should have a “max/goal” e.g stop recurrent when max is reached.

## REQ04

A user should be able to register/login

## REQ05

A user should be able to create a monthly budget

## REQ06

A user should be able to view transactions

## REQ07

A user should be able to create accounts (bank account, savings account, etc)

## REQ08

A user should be able to manually set a balance of an account

## REQ09

A user should be able to see how much money his account contains and how much money he has access to in total on all accounts

## REQ10

A user should be able to categorize different savings

## REQ11

A user should be able to see how much money it’s estimated that he/she got left at the end of the month both incl. and excl. savings.

## REQ12

A user should be able to use any currency

## REQ13 

A user should be able to delete their account (should also delete all the user-generated data)

## REQ14

A user should be able to see how much savings he got per saving group

## REQ15

A user should be able to discard a recurrent event

## REQ16 

A user should be able to cancel a recurrent event

## REQ17

Transactions should belong to a group/category

## REQ18

A user should be able to see the total usage per month in terms of incomes, expenses, savings, transaction categories, etc.

## REQ19

A user should be able to see estimated projections ex. How much do I spend on rent in a year, how much savings will I have 5 years from now etc.

## REQ20

A user should be able to split up long recurrent range expenses. Example "Fordonsskatt 2080 SEK - Yearly" to be split into "Fordonsskatt 174 SEK - Monthly" (Moved to savings every month, then moved back when the payment is due".

## REQ21

A user should be able to add an asset and a deprecation rate ex. "Car deprecation rate 10% yearly" with the option to monthly move the decrease in value to savings to cover expenses when it's time to buy a new car.

# Future Functional Requirements Suggestions


* Multilang support
* Diagram/Statistics/Reports
* GDPR
* Export as CSV
* Import CSV 

