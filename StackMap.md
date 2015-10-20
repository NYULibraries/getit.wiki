[StackMap](https://stackmap.com/) is a vendor JavaScript product that allows libraries to add their floor images and it visually maps where the requested item is based on call number.

Currently only **The New School** subscribes to this service, however the infrastructure is in place to expand this to other institutions if they decide to purchase a license.

## Configuration

To add a new library or collection there are three files that need to be considered:

### Authorizer

[The authorizer](https://github.com/NYULibraries/getit/blob/master/app/policies/stackmap_policy.rb) determines when the user and holding combination are eligible to see the StackMap button. This can be modified to include any combination of sub libraries and collections.

### Presenter

Assuming the user/holding combination is authorized [the presenter](https://github.com/NYULibraries/getit/blob/master/app/presenters/stackmap_presenter.rb) is used to determine if we can display the StackMap button for the given holding. The holding plain text library name will have to match the mapper in the presenter to display properly.

### JavaScript Presenter

We've customized [the StackMap API Javascript](https://github.com/NYULibraries/getit/blob/master/app/assets/javascripts/resolve/stackmap.js) so we can configure it to run for certain whitelisted collections. Don't forget to add the new library for querying to this file as well, **but it has to match what StackMap has configured in their system as the library name otherwise it won't work.**

## Writing Tests

When adding new libraries and collections to the StackMap configuration it is important to keep the stackmap feature story up to date so we know we are correctly displaying the button when it should be displayed. See [[Writing Cucumber Tests]] for GetIt for more information.

## Documentation

- [StackMap JSON API Specification 3.0](StackMap JSON API Specification 3.0.pdf)
- [StackMap API Specification 3.0](StackMap API Specification 3.0.pdf)
