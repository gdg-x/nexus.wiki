## References

- [Angular2-Polymer docs](https://vaadin.com/docs/-/part/elements/angular2-polymer/overview.html)
- [Using Angular2-Polymer with angular-cli docs](https://vaadin.com/docs/-/part/elements/angular2-polymer/ng-cli.html)
- [Vaadin Grid docs](https://vaadin.com/elements/-/element/vaadin-grid)
- [@angular/router Beta.2 docs](https://angular.io/docs/ts/latest/guide/router.html)
- [Angular Material2](https://github.com/angular/material2/tree/master/src/components)

## Getting Started

- Open [repo page](https://github.com/gdg-x/nexus/tree/angularMeetups)
- Fork it
- Clone your repo for example: `git clone https://github.com/gdg-x/nexus.git`
- `cd nexus`
- `git checkout origin/angularMeetups`
- `npm i`
- `npm install -g angular-cli@https://github.com/DevIntent/angular-cli.git`
- `ng serve`

## Tasks

- Change `app.component.html` to use a Polymer [paper-toolbar](https://elements.polymer-project.org/elements/paper-toolbar?view=demo:demo/index.html&active=paper-toolbar), [paper-button](https://elements.polymer-project.org/elements/paper-button?view=demo:demo/index.html&active=paper-button), and [paper-icon-button](https://elements.polymer-project.org/elements/paper-icon-button?view=demo:demo/index.html&active=paper-icon-button).
- Change `groups.component.html` to use a [Google Map Component](https://elements.polymer-project.org/elements/google-map) instead of the `app-chapter-map` which uses [angular2-google-maps](https://github.com/SebastianM/angular2-google-maps).
- Update `UsersService` to check that a user does not exist in the [Firebase Database](https://firebase.google.com/docs/database/web/retrieve-data) via [AngularFire2](https://github.com/angular/angularfire2/blob/master/docs/4-querying-lists.md) before adding them to the `/users` list.

### Advanced Tasks

- Upgrade Routing from `router-deprecated@2.0.0-rc.2` to `@angular/router@3.0.0-beta.2`.
- Upgrade `groups.component.html` from a `md-nav-list` to a `vaadin-grid` with name and info columns, paging, etc.
- Create a Gallery component under each group page that allows logged in users to upload and view images via [Firebase Storage](https://firebase.google.com/docs/storage/web/upload-files).
- Convert the app to use [iron-flex-layout](https://elements.polymer-project.org/elements/iron-flex-layout?view=demo:demo/index.html&active=iron-flex-layout) instead of the global styles from Angular Material 1.x in `app/shared/layouts.css`.
- Update `GroupEventsService` functions `getAbout()` and `getEvents()` to take in a dynamic `groupName` instead of always using `GDG-Kansas-City`. This should make the app much more useful and dynamic!