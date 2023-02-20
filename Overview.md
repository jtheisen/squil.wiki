Quick overview of [SQuiL](https://squil.net) - a SQL Server database browser that is designed around moving along relations between tables:
![2-related-many-back-and-forth](https://user-images.githubusercontent.com/1516294/220196644-08e7b43d-2c4e-4d15-8452-c0d1d44c81ac.gif)

Selecting indexes allows you to view data in the order of the index:
![3-index-order](https://user-images.githubusercontent.com/1516294/220196690-d2504e88-9d28-497d-bb55-9f4628b7c515.gif)

All indexes appear as one or more search fields. Here I seek to my own StackOverflow user account using a two-column index:
![4-index-search](https://user-images.githubusercontent.com/1516294/220196699-b252a55e-5163-4579-ad2e-f46beb5cd274.gif)

Small tables can also be scanned. Since we're not using indexes, a single search field already covers most searching needs.
![5-scanning](https://user-images.githubusercontent.com/1516294/220196705-16feaa46-9058-451d-96f0-c90a34e43760.gif)

To aid with working in combination with regular SQL-based tools, you can copy the WHERE-clause that gives the identity of a row:
![6-copy-keys](https://user-images.githubusercontent.com/1516294/220196714-a7d12765-664d-4437-ba38-6f3d2a739066.gif)

Basic editing is also supported:
![7-simple-editing](https://user-images.githubusercontent.com/1516294/220196720-e0b8147f-a026-4aed-8640-7f6af8d64a2c.gif)

SQuiL comes as both a standalone app for Windows as well as a web-version via Docker. SQL Server is the only supported database currently.
Visit [squil.net](https://squil.net) for more information and the online demo.
