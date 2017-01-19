## ngFormioGrid Documentation
This library is a wrapper around the [UI Grid](http://ui-grid.info/) library which automatically connects to the Form.io Submission API to show the data within a form.

#### Basic usage example: 
To use this library, you can connect to the Form URL of your form, and as long as you have the permissions to view the submissions within that form, you will see the data.

`<formio-grid src="'https://examples.form.io/example'"></formio-grid>`

There are many other parameters the allow you to govern the behavior of the grid, which are as follows.

<table>
    <tr>
        <th>Attributes</th>
        <th>Type</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>src</td>
        <td>String</td>
        <td>The url to the Form.io resource you would like to display.</td>
    </tr>
    <tr>
        <td>columns</td>
        <td>Array</td>
        <td>An array of columns to add to the grid. Each object within the array represents each column, and that object can have the following properties. You may use the properties provided within the <a href="http://ui-grid.info/docs/#/api/ui.grid.class:GridOptions.columnDef">UI Grid Column Documentation</a>, but also provide these following properties along with the column definitions.
            <table>
                <tr>
                    <th>Property</th>
                    <th>Type</th>
                    <th>Description</th>
                </tr>
                <tr>
                    <td>field</td>
                    <td>string</td>
                    <td>The field to reference in this column. Example: "data.firstName"</td>
                </tr>
                <tr>
                    <td>key</td>
                    <td>string</td>
                    <td>The key of the column. This is simply a unique key string to describe the column. Example "firstName".</td>
                </tr>
                <tr>
                    <td>sort</td>
                    <td>object</td>
                    <td>An object representing the sort criteria, in the following format. {field: 'data.email', direction: 'asc'}</td>
                </tr>
                <tr>
                    <td>label</td>
                    <td>string</td>
                    <td>The label to provide for this column.</td>
                </tr>
                <tr>
                    <td>link</td>
                    <td>boolean</td>
                    <td>Turn the data into a link, which will fire the <strong>linkEvent</strong> when clicked.</td>
                </tr>
                <tr>
                    <td>linkEvent</td>
                    <td>string</td>
                    <td>The event to fire when the link is clicked.</td>
                </tr>
                <tr>
                    <td>linkClass</td>
                    <td>string</td>
                    <td>The CSS class to attach to the link element.</td>
                </tr>
                <tr>
                    <td>linkClass</td>
                    <td>string</td>
                    <td>The CSS class to attach to the link element.</td>
                </tr>
            </table>
        </td>
    </tr>
    <tr>
        <td>query (optional)</td>
        <td>Object</td>
        <td>[Use these Resource.js queries to filter your data.](https://github.com/travist/resourcejs#filtering-the-results)
        These queries are based on the submission entry object. It will look something like this: <br><br><img src='../docs/querySubmissionObject.png'><br><br>
        From here, you can use something like:
          `{
            ‘data.amount__gt’: 1000
          }`
        to filter your results.
        </td>
    </tr>
    <tr>
        <td>gridOptions (optional)</td>
        <td>Object</td>
        <td>These are identical to ui-grid. Refer to <a href="http://ui-grid.info/docs/#/api">UI-Grid documentation</a> to see a list of the possible options. <br><br><i>NOTE:</i> A common and easier way to use this attribute is to create a scope variable in the controller and pass in that scope variable to the gridOptions attribute inside the formio-grid element.</td>
    </tr>
</table>

### Example:

#### home.html:
`<formio-grid src="'https://(your Formio project ID).form.io/exampleResource'"></formio-grid>`

#### controller.js:
`$scope.gridOptions = {
  enableSorting: true,
  columnDefs: [
    { name: 'field1', enableSorting: false },
    { name: 'field2' },
    { name: 'field3', visible: false }
  ]
};`

