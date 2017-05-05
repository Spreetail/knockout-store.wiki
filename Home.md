# Motivation
As applications grow larger, so too does the complexity. In a large Knockout application, having a single view model for the entire app can grow incredibly difficult to maintain. Separating the app into smaller pieces with their own view model helps, but inevitably some of the app state need to be shared between each view model which can be difficult to manage. This leaves the developer with a choice: let the view models access and modify each other's properties directly, or assign a "parent" view model to coordinate state between them.

## Sharing Access
```javascript
// viewmodel1.js
function ViewModel1() {
     const self = this;
     self.someProperty = ko.observable('My Property');
     window.viewModel1 = this; // make this accessible to other view models
}

function ViewModel2() {
     const self = this;
     self.someComputed = ko.computed(() => {
          return viewModel1.someProperty() + '... or is it mine?'
     });
     self.updateTheProperty = function() {
          viewModel1.someProperty('No, MY property.');
     };
}
```
This is the worst approach. In this example, ViewModel1 and ViewModel2 are tightly coupled together. It's difficult to understand their interactions with one another unless you can view them both.

## Parent View Model
```javascript
function ViewModel1() {
     const self = this;
     self.someProperty = ko.observable('My Property');
}

function ViewModel2(someProperty) {
     const self = this;
     self.someComputed = ko.computed(() => {
          return someProperty() + '... or is it mine?'
     });
     self.updateTheProperty = function() {
          someProperty('No, MY property.');
     };
}

function ParentViewModel() {
     const self = this;
     self.viewModel1 = new ViewModel1();
     self.viewModel2 = new ViewModel2(self.viewModel1.someProperty);
}
```

This is better. Now ViewModel1 and ViewModel2 aren't coupled together. However, they are both coupled to the ParentViewModel, which is responsible for coordinating properties between the two of them. ParentViewModel has to pull the required properties off of ViewModel1 **and** pass them to ViewModel2. Is there a better way?