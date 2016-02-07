## Passing scope to the modal

The modal has the `open` method that accepts options object. Among many options, there's the `scope` option that allows to inject scope into the modal, therefore having all the variables from outer scope inside the modal, which otherwise would exist somewhat outside the controller it was invoked for.

```javascript
$scope.openSettingsModal = function (party) {
  $scope.currentParty = party; // parties are iterable; party is item
  let modalInstance = $modal.open({
    templateUrl: 'client/parties/views/admin-party-modal.ng.html',
    controller: 'adminPartyDetailsCtrl',
    resolve: {
      'currentUser': function ($meteor) {
        return $meteor.requireUser();
      }
    },
    scope: $scope // now we can put values and use functions in this scope from within the modal's template
  });
};
```

This way, we ensure that, even though the modal has its own controller, it will use parent's scope.