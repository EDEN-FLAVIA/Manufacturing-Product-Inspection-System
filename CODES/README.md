\# Manufacturing Product Inspection System



A simple Java project that checks the dimensions of manufactured components and determines whether they should be accepted or rejected.



\## Features

\- Accepts expected dimension and tolerance.

\- Stores actual measurements using an array.

\- Classifies components as ACCEPTED or REJECTED.

\- Uses an inclusive tolerance range.

\- Calculates the acceptance percentage.

\- Implements a custom InvalidMeasurementException.



\## Technologies Used

\- Java

\- Object-Oriented Programming

\- Arrays

\- Exception Handling

\- Java Packages



\## Project Structure

\- app – Main class

\- service – Inspection logic

\- model – Inspection status

\- exception – Custom exception



\## How to Run



Compile:

```bash

javac app/Main.java service/Inspector.java model/InspectionStatus.java exception/InvalidMeasurementException.java

