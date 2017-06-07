#  ngx-frenetiq-dnd
#### Overview
#### Table of Contents
## Dependencies
What you need to run this seed:
* `node` and `npm` (Use [NVM](https://github.com/creationix/nvm))
* Ensure you're running Node (`v4.1.x`+) and NPM (`2.14.x`+)
It will start a local demo server using `webpack-dev-server` which will watch, build (in-memory), and reload for you. The port will be displayed to you as `http://localhost:8080`.
### Build files
* single run: `npm run build`
* build files and watch: `npm run watch`
## Testing
#### 1. Unit Tests
* single run: `npm test`
* live mode (TDD style): `npm run test-watch`
#### 2. End-to-End Tests (aka. e2e, integration)
* single run:
* in a tab, *if not already running!*: `npm start`
* in a new tab: `npm run webdriver-start`
* in another new tab: `npm run e2e`
* interactive mode:
* instead of the last command above, you can run: `npm run e2e-live`
* when debugging or first writing test suites, you may find it helpful to try out Protractor commands without starting up the entire test suite. You can do this with the element explorer.
* you can learn more about [Protractor Interactive Mode here](https://github.com/angular/protractor/blob/master/docs/debugging.md#testing-out-protractor-interactively)
## Documentation
See _/docs_
## Credits
* Project setup based on [angular2-webpack](https://github.com/preboot/angular2-webpack)
* Testing strategies found from [Angular —  Unit Testing recipes by Gerard Sans](https://medium.com/google-developer-experts/angular-2-unit-testing-with-jasmine-defe20421584)
# License
[MIT](/LICENSE)
# Index
* *[Globals](globals.html)** ["app/app.component"](modules/_app_app_component_.html)* ["app/app.module"](modules/_app_app_module_.html)* ["app/example/container/container.component"](modules/_app_example_container_container_component_.html)* ["app/example/hello/hello.component"](modules/_app_example_hello_hello_component_.html)* ["core/directives/container.directive"](modules/_core_directives_container_directive_.html)* ["core/directives/draggable.base"](modules/_core_directives_draggable_base_.html)* ["core/directives/draggable.directive"](modules/_core_directives_draggable_directive_.html)* ["core/model/container.options"](modules/_core_model_container_options_.html)* ["core/model/core.options"](modules/_core_model_core_options_.html)* ["core/model/draggable-container.pair"](modules/_core_model_draggable_container_pair_.html)* ["core/model/draggable.options"](modules/_core_model_draggable_options_.html)* ["core/ngx-frenetiq-dnd"](modules/_core_ngx_frenetiq_dnd_.html)* ["core/services/drag.service"](modules/_core_services_drag_service_.html)* ["index"](modules/_index_.html)* ["main"](modules/_main_.html)* ["polyfills"](modules/_polyfills_.html)* ["vendor"](modules/_vendor_.html)
Generated using [TypeDoc](http://typedoc.io)