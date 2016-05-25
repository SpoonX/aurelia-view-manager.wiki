The view manager will be responsible for fetching the path to a view.

## Configuration
All views will be registered within a _namespace_, allowing you to override specific views. There will be an application-wide framework configured, which may be overridden on a per-namespace level.

### Example
```js
export default {
  location   : 'my/views',                      // Set root dir for all components (if overriding all)
  framework  : 'bootstrap',                     // Default to bootstrap
  aureliaForm: {                                // namespace for the aurelia-form plugin
    location : 'my/override',                   // Override the location for these views
    framework: 'foundation',                    // Overwrite framework for this namespace
    map      : {                                // Map view names to locations
      checkbox: '{{location}}/checkbox.html',   // Map to a file using root + framework.
      number  : '{{framework}}/checkbox.html',  // Map to a file using framework.
      password: 'custom/path/to.html'           // Different path, not using framework or root.
    }
  }
};
```

## Resolving
The view manager will try to resolve to a path when asked for a template (`@resolve('pluginName', 'view')`). It will adhere to the following format: `{{location}}/{{framework}}/{{mapValue}}`. When unable to map to a value, it will default to the name of the view + `.html`. As an example, using the config example above:

`@resolve('aureliaForm', 'unmapped')` will resolve to `my/override/foundation/unmapped.html`.

This is useful if you don't want to map all your views and wish to use the convention in stead.

## Usage
```js
@viewManager('myPlugin', 'myComponent')
export class MyComponent {
  something;

  somethingChanged(previous, next) {
    // Do stuff
  }
}
```