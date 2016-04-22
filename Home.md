# ngFormioGrid Docs

#### Basic usage example: `<formio-grid src="'https://(your Formio project ID).form.io/exampleResource'" gridOptions="gridOptions"></formio-grid>`


<table>
    <tr>
        <th>Attributes</th>
        <th>Type</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>src</td>
        <td>String</td>
        <td>The url to the Form.io resource you would like to display</td>
    </tr>
    <tr>
        <td>buttons (optional)</td>
        <td>Array</td>
        <td>COMING SOON</td>
    </tr>
    <tr>
        <td>columns (optional) </td>
        <td>Array</td>
        <td>COMING SOON</td>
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

