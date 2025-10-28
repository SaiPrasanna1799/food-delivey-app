<!-- this is our mark up file -->


# Parcel
-> Parcel created a Dev Build
-> it creates a local server for you
->Parcel automatically refreshes page . HMR = Hot module replacement
->how parcel is doing that automatic chnages - because of file watching algorithm which written in c++
->it has cache files it cashes everything we do 
-->the files are installed in .parcel-cache
->it does image optimization  
->Minification of our file if wwe use production
->It compress the files, romoves the spaces
-->Consistency hashing 
-->code splitting
-->differential bundling to support older browsers
->Diagnostics
->Error Handling
-->we can host app in HTTPS parcel gives this feature also
-->Tree shaking algorithm it removes unused code 
-->Different dev and production



#Namstey Food

/**
 * Header component
    * --Logo Component
    * --Navigationa Bar Items(home, about,contact).
 * Body
    * -->Search Bar component
    * -->card container
    *      -->Restaurant container
    *          -->RestaurantCard
    *               -->IMG
    *               -->Name of the container,rating,cuisines,delay time, etc
 * Footer
    * -->Copyright
    * -->Links
    * -->Address
    * -->Contact
 * 
 */

Episode 5
 -->There are 2 types of export and import

   -->Default Export/Import
      -->export default Component (this is how we have to export)
      -->import Component from "./Component"

   -->Named Export/Import
      -->export const Component;
      -->import {Component} from "path"

# React Hooks
-->Normal JS unitity functions , FB developer has written this
-->Types of Hooks - 99% will use below 2 
   ->useState() - 80%
      -->it gives super powerful state react variables
   ->useEffect() - 20%


Episode 6:
-->shimmer UP
-->Spinner loading
-->useEffect()
-->monolithic 
-->micro services
-->Shimmer UI
-->Conditional Rendering
-->Reconciliation


# Episode 12

-->Install @reduxjs/toolkit and react-redux
-->Build our own store
-->connect our store to our app
-->slice(cartslice)
-->dispatch(action)
-->selector



# Testing
-->Types of testing a developer can do 
   -->Unit testing
   -->Integrstion testing
   -->End to end testing - e2e testing

# things we have done👍
--installingReact testing library
--Installed jest
--Installed Babel dependencies
--Configure Babel
--configure parcel config file to disable default babel 
--jest configuration
--npx create-jest
--install jsdom library
