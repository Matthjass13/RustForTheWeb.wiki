The Loco folder contains a web app created with the loco framework.  
It is a CRUD app to manage differents posts.  
It uses SQLLite for the data management. 

# How to use the CRUD app

## Preparations

* Clone the project if not already done
* Go to the Loco/locoapp folder and open terminal B (for backend)
* Go to the Loco/locoapp/frontend folder and open terminal F (for frontend)

* Run those commands : 
> * cargo install loco (terminal B)
> * cargo install sea-orm-cli (terminal B)
> * npm install (terminal F)
> * npm run build (terminal F)
> * cargo loco start (terminal B) (launch the backend)
> * npm run dev (terminal F) (launch the frontend)

## Usage
* Access the app with http://localhost:3000/
* You can see, add, edit, delete articles.

## Try the example of concurrency


# What does it demonstrate ?

With only a few installs and command lines to generate models and controllers, it is relatively easy to build a CRUD application. We can then choose a framework to build the frontend on top of the backend.