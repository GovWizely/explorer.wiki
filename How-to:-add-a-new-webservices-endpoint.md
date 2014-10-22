1. Choose a name for your model. It should be as close to the corresponding webservices endpoint URL as possible, but also indicative of the fact that the model represents a single "thing". Examples of name choices are:

<table>
  <tr><th>webservices URL</th><th>Explorer model</th></tr>
  <tr><td>/consolidated_screening_list/search</td><td>consolidated-screening-list-entry</td></tr>
  <tr><td>/trade_events/search</td><td>trade-event</td></tr>
</table>

2. Generate a model, route and controller for your endpoint:

#### Model:
```
ember g model trade-event
```

