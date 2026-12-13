
# Hotel Management System

A console-based Hotel Management System developed in Java. The
application allows users to view room details, check room availability,
book rooms, order food, calculate checkout bills, and save hotel booking
data for later use.

## Features

-   **Room details:** Display the facilities and daily charges for each
    room category.
-   **Room availability:** Check how many rooms are currently available
    in a selected category.
-   **Room booking:** Book a single or double room and enter customer
    details.
-   **Food ordering:** Add food items to a booked room.
-   **Checkout and billing:** Generate a bill containing the room charge
    and any food orders, then release the room.
-   **Data persistence:** Save hotel room and customer data to a local
    file named `backup` when the application exits, and load it again on
    the next run.

## Room Categories

  --------------------------------------------------------------------------
  Option     Room             Capacity AC         Free          Daily charge
             category                             breakfast   
  ---------- ---------- -------------- ---------- ----------- --------------
  1          Luxury           2 guests Yes        Yes              Rs. 4,000
             Double                                           
             Room                                             

  2          Deluxe           2 guests No         Yes              Rs. 3,000
             Double                                           
             Room                                             

  3          Luxury            1 guest Yes        Yes              Rs. 2,200
             Single                                           
             Room                                             

  4          Deluxe            1 guest No         Yes              Rs. 1,200
             Single                                           
             Room                                             
  --------------------------------------------------------------------------

## Food Menu

  Option   Item          Price
  -------- ---------- --------
  1        Sandwich     Rs. 50
  2        Pasta        Rs. 60
  3        Noodles      Rs. 70
  4        Coke         Rs. 30

Food charges are calculated using the selected item's price multiplied
by the quantity ordered.

## Technologies and Java Concepts

-   Java
-   Object-oriented programming (classes, inheritance, and encapsulation
    through object fields and constructors)
-   Arrays and `ArrayList`
-   Exception handling and a custom `NotAvailable` exception
-   File handling and object serialization (`Serializable`,
    `ObjectInputStream`, and `ObjectOutputStream`)
-   Multithreading (`Runnable` and `Thread`) for saving the hotel data

## Project Structure

The supplied source code is contained in a single Java file:

``` text
Hotel-Management-System/
└── main.java
```

The application creates a `backup` file in the working directory to
store serialized hotel data after exit.

## Requirements

-   Java Development Kit (JDK) installed
-   A terminal or command prompt

Check that Java is installed:

``` bash
java -version
javac -version
```

## How to Run

1.  Save the source code in a file named `main.java` (the filename must
    match the public class name `main`, including capitalization).

2.  Open a terminal in the directory containing the file.

3.  Compile the program:

    ``` bash
    javac main.java
    ```

4.  Run the application:

    ``` bash
    java main
    ```

## Application Menu

When the program starts, it displays these options:

1.  Display room details
2.  Display room availability
3.  Book
4.  Order food
5.  Checkout
6.  Exit

Follow the on-screen prompts to select a room category, enter room and
customer details, place food orders, or check out.

## Room Number Ranges

The program assigns room numbers by category:

  Room category   Room numbers
  --------------- --------------
  Luxury Double   1--10
  Deluxe Double   11--30
  Luxury Single   31--40
  Deluxe Single   41--60

Use the assigned room number when ordering food or checking out.

## Data Storage

On startup, the program checks for a file named `backup`. If it exists,
the application reads the previously serialized hotel data. On exit, it
starts a thread that writes the current hotel data to that file.

Keep the `backup` file in the same working directory when restarting the
application if you want to retain the saved bookings.

## Notes

-   This is a command-line application; it does not include a graphical
    user interface or a web interface.
-   The source code uses `Scanner` for interactive input.
-   The program's room and food prices are defined directly in the Java
    source code.
-   The application currently uses a local serialized file rather than a
    database.

## Future Improvements

Possible extensions include:

-   Add input validation for room numbers, menu choices, and food
    quantities.
-   Support customer names containing spaces.
-   Add date-based check-in/check-out and calculate charges by the
    number of days stayed.
-   Store records in a database such as MySQL.
-   Add search, update, and cancellation features for bookings.
-   Improve the user interface and separate the classes into individual
    files.

## License

No license is specified for this project.
