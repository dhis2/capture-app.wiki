# This is a place where the guidelines of our project are described.

## Exporting 
1. When there is a module living in a folder we would use an `index.js` file in the root of that folder to export the elements that will be used outside of the scope of the folder. For example if there is a method called `addDays` in the `dateUtilities` folder and we would like it to be used in another part of the software we would add an export in the `dateUtilities/index.js` file. Exporting from the `index.js` file will allow the developers to create a boarder between the module and the rest of the application.

2. When there are elements exported in an `index.js` file as mentioned above we would like to name the uniquely.  For example in a scenario where we are export from the `RegisterEvent/index.js` an object that is holding the `actionTypes`, we would export the element with a unique name that reflects the corelation between the `actionsTypes` and the `RegisterEvent` eg `registerEventActionTypes`. Unique name will allow the developers to better search and find where those elements are used in the rest of the codebase.

## Redux actions
1. Name each action type (constant) as `<NOUN>_<VERB>` with the present tense. This makes sense in the perspective of namespacing and sorting your reducers. Use PascalCase for the action type value. For example: `TEMPLATE_ADD: 'TemplateAdd'`.

2. Name each action creator as `<verb>< Noun>`. Why? As a convention to clearly identify what type of function it is. For example: `addTemplate`
