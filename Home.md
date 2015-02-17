# Troubleshooting

## page won't load

Check that the `<base href="">` tag has the correct path.

## setting the default value of `select` controls

The MAM script syncs the search form with URL query string parameters. To select a value in a form, use `ng-init`. Example:

```html
<select ng-model="form.search.Stage" id="status" ng-init="form.search.Stage = 'Current'">
    <option value="Complete">Complete</option>
    <option value="Current">Current</option>
    <option value="Planning study">Planning study</option>
    <option value="">All</option>
</select>
```

We are reviewing ways to get `ng-selected` supported.