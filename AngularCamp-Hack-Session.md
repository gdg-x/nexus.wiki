## References

- [Angular2-Polymer docs](https://vaadin.com/docs/-/part/elements/angular2-polymer/overview.html)
- [Using Angular2-Polymer with angular-cli docs](https://vaadin.com/docs/-/part/elements/angular2-polymer/ng-cli.html)
- [Vaadin Grid docs](https://vaadin.com/elements/-/element/vaadin-grid)
- [@angular/router Beta.2 docs](https://angular.io/docs/ts/latest/guide/router.html)
- [Angular Material2](https://github.com/angular/material2/tree/master/src/components)

## Tasks

- Change `app.component.html` to use a Polymer [paper-toolbar](https://elements.polymer-project.org/elements/paper-toolbar?view=demo:demo/index.html&active=paper-toolbar), [paper-button](https://elements.polymer-project.org/elements/paper-button?view=demo:demo/index.html&active=paper-button), and [paper-icon-button](https://elements.polymer-project.org/elements/paper-icon-button?view=demo:demo/index.html&active=paper-icon-button).
- Change `groups.component.html` to use a [Google Map Component](https://elements.polymer-project.org/elements/google-map) instead of the `app-chapter-map` which uses [angular2-google-maps](https://github.com/SebastianM/angular2-google-maps).

### Advanced Tasks

- Upgrade Routing from `router-deprecated@2.0.0-rc.2` to `@angular/router@3.0.0-beta.2`.
- Upgrade `groups.component.html` from a `md-nav-list` to a `vaadin-grid` with name and info columns, paging, etc.