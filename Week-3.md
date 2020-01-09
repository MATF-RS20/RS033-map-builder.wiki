This week we have spent doing the following two tasks:
+ Creating the initializing process and adding a splash screen
+ Testing with QGraphicsView 

A detailed description of what we have done: 
## Task 1: initializing process and splash screen
When the program is launched two threads are created: 
+ main thread(GUI thread) - launches the loading thread and awaits further instructions.
+ loading thread - starts loading and doing initialization required for the program to run.

Because we wanted to have a splash screen during this process and also to control some GUI elements during this process we had to make a way for loading thread and main thread to communicate because in QT every GUI widget has to be created on main(appropriately named GUI) thread and then we need a way to send information between this threads (ex. the update progress bar on splash screen that lives on main thread but is updated form loading thread). This is achieved in the following way: 

To make things easier we have created a class [communicator](https://github.com/MATF-RS20/RS033-map-builder/blob/master/include/comunicator.hpp) which is used to clean up resources for communication and wrap multiple sub-communicators(communicators made to manage communications about a certain problem) like 
+ [splash screen communication](https://github.com/MATF-RS20/RS033-map-builder/blob/master/include/comunication/splash_screen_comunicatior.hpp) used to create, show, hide and delete splash screen and update progress
+ [main window communication](https://github.com/MATF-RS20/RS033-map-builder/blob/master/include/comunication/main_window_communication.hpp) used to create and show main window 
+ in future there probably will be more of this 

This communicator is created on the main thread alongside [init worker](https://github.com/MATF-RS20/RS033-map-builder/blob/master/include/init_worker.hpp) to whom it is passed, then the worker is moved to loading thread and is started.
Now because we have communicators that live on the main thread and worker that lives on loading thread we can use [Qt::invokeMethod](https://doc.qt.io/qt-5/qmetaobject.html#invokeMethod-1) from the worker to invoke any function from 
sub-communicators and that function will run on main thread which makes it safe to update GUI or create other GUI elements
in those functions.

Extra notes:
+ Communicator can have only one of each type of the sub-communicator(ex. can't have two splash_screen_comunicator)
+ In init worker we are using [linear_executor](https://github.com/MATF-RS20/RS033-map-builder/blob/master/include/linear_executor.hpp) which is some sort of primitive piping mechanism.
+ [mp directory](https://github.com/MATF-RS20/RS033-map-builder/tree/master/include/mp) contains some metaprogramming 
that made classes like linear executor, communicator possible

## Task 2: Testing with QGraphicsView

Our project is heavily dependent on QGraphicsView and its components QGraphicsScene QGrahpicsItem and so on, so testing how these components play together was crucial.  We have found out:
+ How to manipulate scene rect to simulate scroll and zoom
+ How position works
+ How to add items and draw primitives


