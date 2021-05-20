Welcome to the mockito wiki!
Steps 


1) add dependecies  (junit + h2 database)

2) add application.properties inside test/java/resources folder
    2.a) create package inside test/java 
            name :- resources
    2.b) paste application.properties 
    2.c) change the datasource enties for h2 database

3) Test service layer
    3.a) create class
    3.b) mock the repo object (becoz repository is the dependency in service class)
                // approach 1 : @Mock
                // approach 2 : mock(ABC.class)


    3.c) implment test() using mockito 