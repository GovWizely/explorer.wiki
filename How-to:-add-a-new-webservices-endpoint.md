This method introduces a fair amount of duplicated code, but it does allow you to get a new endpoint up and running quickly.

#### 1. Choose a name for your model

It should be as close to the corresponding webservices endpoint URL as possible, but also indicative of the fact that the model represents a single "thing". Examples of name choices are:

<table>
  <tr><th>webservices URL</th><th>Explorer model</th></tr>
  <tr><td>/consolidated_screening_list/search</td><td>consolidated-screening-list-entry</td></tr>
  <tr><td>/trade_events/search</td><td>trade-event</td></tr>
</table>

#### 2. Create the model
```
ember g model trade-event
```
Then populate the generated model class with attributes.

If you have nested documents in your results, you've have to create models for those. See the `trade-event` model's code for an example of how to do that.

#### 3. Create routes
```
ember g route trade-events/index
ember g route trade-events
```
[NEEDS DRYING UP:] Copy/paste code from existing routes into your newly created routes and adjust to suit. Do the same for the templates that were generated.

When editing templates, you'll have to create the search form. The way in which values bind to/from the controller and select elements can be tricky to get right. Examine other controllers and templates and follow how things are done in them closely.

#### 4. Create controllers
```
ember g controller trade-events/index
ember g controller trade-events
```
[NEEDS DRYING UP:] Copy/paste code from existing routes into your newly created controllers and adjust to suit.

#### 5. Add search results component

[For further reading on Ember components, go [here](http://guides.emberjs.com/v1.10.0/components/).]

- Create a component that will display your search results by copying an existing file in `app/components`. Give your component the name `app/components/my-model-name-search-result.js`.
- Create a template for your component in `app/templates/components`. Populate it based on the attributes of your model. Use other templates for guidance.

#### 6. Add new endpoint to nav

Add an appropriate value to `navItems` in app/controllers/application.js.

#### 7. Adjust the router

Open `app/router.js` and make sure that a resource is defined for your endpoint and that a function is passed to it (this makes sure that the route `your-endpoint/index` is recognized.
```
this.resource('trade-events', function(){});
```

#### 8. Check that tests pass

We haven't discussed writing tests, but tests are generated and by default will at least tell you if there are any basic things wrong with your code. Run the tests by hitting [localhost:4200/tests](http://localhost:4200/tests).