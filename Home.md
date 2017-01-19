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
        <td>columns (optional)</td>
        <td>Array</td>
        <td>By default, this grid library will add the columns that have the <strong>Table View</strong> configuration checked, however you can with this configuration provide your own columns to show within the grid. This attribute is an array of columns to add to the grid. Each object within the array represents each column, and that object can have the following properties. You may use the properties provided within the <a href="http://ui-grid.info/docs/#/api/ui.grid.class:GridOptions.columnDef">UI Grid Column Documentation</a>, but also provide these following properties along with the column definitions.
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
                    <td>An object representing the sort criteria, in the following format.
<pre>{
  field: 'data.email',
  direction: 'asc'
}</pre></td>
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
        <td>This is the filter query to pass along with the src to filter the results of the grid. <a href="https://github.com/travist/resourcejs#filtering-the-results">Use these Resource.js queries to filter your data</a>()
        These queries are based on the submission entry object. As an example, the following will filter the grid results for any submission with the field value greater than 1000.
<pre>{
  'data.amount__gt': 1000
}</pre>
        </td>
    </tr>
    <tr>
        <td>gridOptions (optional)</td>
        <td>Object</td>
        <td>The are the UI Grid options to pass into the data grid. These are identical to ui-grid. Refer to <a href="http://ui-grid.info/docs/#/api/ui.grid.class:GridOptions.columnDef">UI Grid Column Documentation</a> to see a list of the possible options.</td>
    </tr>
    <tr>
        <td>aggregate (optional)</td>
        <td>Array</td>
        <td>Use the Form.io Aggregate API to show the grid results. This is an array of the pipeline objects used in the grid query. See <a href="https://documenter.getpostman.com/view/684631/formio-api/2Jvuks#Report-API">Report API</a> for more information on how to structure this query.</td>
    </tr>
</table>

### Examples:

#### Single Form grid

`<formio-grid src="'https://examples.form.io/example'"></formio-grid>`

#### Custom Columns

'''<formio-grid src="'https://examples.form.io/example'" columns="[
  {
    field: 'data.firstName',
    key: 'firstName',
    label: 'First Name
  },
  {
    field: 'data.lastName',
    key: 'lastName',
    label: 'Last Name'
  }
]"></formio-grid>'''

