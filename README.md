# Cassibook
Tiny REST-ish servlet app that lets clients create and fetch “books” via XML. Data is stored in Cassandra using a denormalized model. All DB work is dispatched via a fixed ExecutorService. Packaged as a WAR and run on Tomcat.
