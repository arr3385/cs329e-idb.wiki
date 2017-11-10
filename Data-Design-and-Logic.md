# Modeling the Data

After parsing through the data, we developed a few insights towards what the data represents. Once the data is understood, it is possible to plot and map the relations. The method we used to relate our data was developing Entity Relationship diagrams. ER diagrams entails using relational algebra to uniquely label instances of an entity via a primary_key and point to other entities via a foreign_key. Below is a picture of our initial diagramming:

![Initial ER Diagram](https://github.com/arr3385/cs329e-idb/blob/project3start/documentation/IMG_20171102_162026.jpg)

The initial method was to separate each model as its own entity: Book, Author, Publisher. Generally speaking, books can only have one publisher but could have multiple authors. A publisher could have published many books and an author could have written many books. From these observations, publisher to book exhibits a one to many relationship and author to books exhibit a many to many relationship. Initially, we saw that books tend to point to authors and publishers so we considered treating books as a junction table between the other two entities. We decided to have the relationships modeled clearer and keep the relationships separate. Since an author could have worked with multiple publishers and a publisher could have helped multiple authors get their books published, we saw an opportunity to make a many to many relationship and normalize via a junction table since it is bad practice to have a column attribute have multiple entries. These observations are reflected in the diagram provided above.

Here are some select * from SQL statements ran on each of the entities:
![select*from](https://github.com/arr3385/cs329e-idb/blob/project3start/documentation/Pasted%20image%20at%202017_11_07%2008_44%20PM.png)
![select*from2](https://github.com/arr3385/cs329e-idb/blob/project3start/documentation/Pasted%20image%20at%202017_11_07%2008_45%20PM.png)
![select*from3](https://github.com/arr3385/cs329e-idb/blob/project3start/documentation/Pasted%20image%20at%202017_11_07%2008_46%20PM.png)

The SQL statements that were run to allow to make better insights and observations on the data. As it turns out there were quite a few instances of a few entities that had missing attributes which would result in a "None" in the table displays for our front end layer. 

![UTF8_encoding issue](https://github.com/arr3385/cs329e-idb/blob/project3start/documentation/Pasted%20image%20at%202017_11_08%2004_33%20PM.png)

As you can see from above, there are some special characters that were involved. When working on a windows system, the default encoding for postgres was set to 'WIN1532'. To address this issue when testing locally, we were required to change the client encoding via #set client_encoding = 'UTF8';.

![Distinct entries](https://github.com/arr3385/cs329e-idb/blob/project3start/documentation/Pasted%20image%20at%202017_11_08%2005_54%20PM.png)

After loading the data into the tables, we decided to see the count(*) for each entity to see how many were plotted in each. There were 152 publishers, 152 books, and 161 authors. From this we were able to infer that for each book there can only be one publisher and that there were a couple cases that had more than one author. This does not mean that there is a one-to-one relationship between publisher and book it just states that a book can have only 1 publisher. The picture above shows how many distinct publishers and authors there were. Each book is distinct on its own. This was natural considering that our data parsing was going through a list of dictionaries of books.

![usecases](https://github.com/arr3385/cs329e-idb/blob/project3start/documentation/IMG_20171108_185539.jpg)

The picture above illustrates our mapping of the use cases. Within each entity there is a list view that displays each entry and a few of their attributes. When choosing to view a specific instance of an entity, it was forward the user to a detailed display page for that entity. From that entity, it should display the relations to two other entities. Consider an author for example; an author could have written several books and worked with several different publishers. This was the use case flow and logic that we decided to organize and implement our web application around. 