# This is a place where the guidelines of our project are described.

# Exporting 
1. When there is a module living in a folder (eg folder name `dateUtilities` ) we use an `index.js` in the root of that folder to export all the elements that might be used outside of the scope of the folder (eg `dateUtilities/index.js` ). For example if there is a function called `addDays` in the `dateUtilities` folder and we would like this to be used in another part of the software we would add an export in the `dateUtilities/index.js` file.


