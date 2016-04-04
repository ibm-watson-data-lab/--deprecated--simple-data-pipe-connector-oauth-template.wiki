## How to Build a Simple Data Pipe Connector

You want to build your own custom connector for the [Simple Data Pipe](https://github.com/ibm-cds-labs/simple-data-pipe)? Great!

>_**Tip:** Before you start, make sure nobody beat you to it, with a look at the [list of existing connectors](https://developer.ibm.com/clouddataservices/simple-data-pipe-connectors/)._

In this tutorial we will build a Simple Data Pipe connector for Stack Overflow.
The tutorial will walk you step by step through the process of building, registering, deploying, and running your connector inside the [Simple Data Pipe](https://github.com/ibm-cds-labs/simple-data-pipe).
You can also follow this tutorial to build a connector for other services. 

To build the Stack Overflow connector we will complete the following steps:

1. Ensure all pre-requisites have been satisfied, including a Simple Data Pipe instance running on Bluemix.
2. Fork an existing connector to your GitHub account.
3. Customize the connector metadata, such as the name and description.
4. Register your connector with the Simple Data Pipe.
5. Register and receive OAuth credentials from Stack Overflow.
6. Implement authentication in your connector.
7. Provide a list of data sets or endpoints your connector will make available to move into Cloudant.
8. Implement the logic for connecting to and retrieving data from Stack Overflow.

### Pre-requisites

#### Deploy the Simple Data Pipe

Follow the instructions on the [Simple Data Pipe repository](https://github.com/ibm-cds-labs/simple-data-pipe) to **manually deploy** the Simple Data Pipe to Bluemix.
Note: be sure to follow the instructions for deploying the service **manually**.
This includes configuring the Cloud Foundry CLI, cloning the repository, and running the ```cf push``` command to push the Simple Data Pipe to your Bluemix account.

#### GitHub Account

This tutorial requires that you have a GitHub account as you will fork an existing GitHub repository to your account.
Note: the new repository that is created must be made public in order for the Simple Data Pipe to access it on Bluemix.

#### Stack Overflow Account

In order to connect to Stack Overflow you will need a Stack Overflow account. If you are following this tutorial to connect to another service ensure you have the appropriate access required for that service.

### Fork an existing connector

To build the Stack Overflow connector we are going to start with the [Simple Data Pipe connector OAuth boilerplate](https://github.com/ibm-cds-labs/simple-data-pipe-connector-oauth-template).

>_**Tip:** You can start with any existing connector as your baseline. You can find a list of existing connectors [here](https://developer.ibm.com/clouddataservices/simple-data-pipe-connectors/)._

Follow these steps to fork the connector into your own GitHub repository:

1. Go to the <a href="https://github.com/ibm-cds-labs/simple-data-pipe-connector-oauth-template" target="_blank">Simple Data Pipe connector OAuth boilerplate</a> GitHub repository (or the connector that you would like to use as your baseline).
2. Click the **Fork** button
3. If prompted, choose the GitHub account you would like to fork to.

Rename the new GitHub repository:

1. In the new repository click the **Settings** button.
2. Under _Settings_ | _Repository name_ enter the new name for your repository. For the Stack Overflow connector we will call it **simple-data-pipe-connector-stackoverflow**.
3. Click the **Rename** button.

Clone the repository into any folder on your development machine:

<pre>git clone https://github.com/<b>your-github-account</b>/simple-data-pipe-connector-stackoverflow</pre>

If you are unsure how to clone a GitHub repository you can find instructions [here](https://help.github.com/articles/cloning-a-repository/).

On your development machine you should now have a folder structure similar to the following:

```
simple-data-pipe-connector-stackoverflow/
  lib/
    index.js
  sample_data/
    ...
  LICENSE
  package.json
  README.md
```

### Customize your connector metadata

To identify a module as a connector and understand its dependencies, the Simple Data Pipe application parses your _package.json_ file.
Refer to the [_package.json_ file in the Simple Data Pipe connector OAuth boilerplate](https://github.com/ibm-cds-labs/simple-data-pipe-connector-oauth-template/blob/master/package.json) for a detailed description of each property.
For now we will only change a few properties:

1. Open the _package.json_ file in your favorite text editor or IDE.
2. Set _name_ to the name of your new GitHub repository (for Stack Overflow we'll use **simple-data-pipe-connector-stackoverflow**).
3. Set _description_ to a user friendly description of the connector (ex. **Simple Data Pipe connector for Stack Overflow**).
4. Set _repository_ | _url_ to your new GitHub repository (ex. **ht<span>tps://</span>github.com/your-github-account/simple-data-pipe-connector-stackoverflow**).
5. Set _simple_data_pipe_ | _name_ to a shorter, unqiue name for this connector (ex. **stackoverflow**).
6. Set _author_ to your email address or contact information. 
7. Set _license_ if necessary.
8. Set _bugs_ | _url_ to Github (or your public) issue tracking system URL.

Your _package.json_ should look similar to the following:

<pre>
{
  <b>"name": "simple-data-pipe-connector-stackoverflow",</b>
  "version": "0.0.1",
  <b>"description": "Simple Data Pipe connector for Stack Overflow",</b>
  "repository": {
    "type": "git",
    <b>"url": "https://github.com/your-github-account/simple-data-pipe-connector-stackoverflow"</b>
  },
  "simple_data_pipe" : {
    <b>"name": "stackoverflow",</b>
    "service_dependencies" : []
  },
  <b>"author": "somebody@some.company",</b>
  "license": "Apache-2.0",
  "bugs": { 
    <b>"url" : "https://github.com/your-github-account/simple-data-pipe-connector-stackoverflow/issues"</b>
  },
  "...": "..."
}
</pre>

Before we can deploy the connector to Bluemix we need to edit the user-friendly name used to identify the connector in the Simple Data Pipe.
 
1. Open the _index.js_ file under the _lib_ folder.
2. Search for ```var connectorInfo```.
3. Set the _name_ to a user-friendly name (ex. **Stack Overflow**).

Your code should look similar to the following:

<pre>
var connectorInfo = {
    id: require('../package.json').simple_data_pipe.name,
    <b>name: 'Stack Overflow'</b>
};
</pre>

Push your changes to your GitHub account:

```
simple-data-pipe-connector-stackoverflow> git add package.json
simple-data-pipe-connector-stackoverflow> git add lib/index.js
simple-data-pipe-connector-stackoverflow> git commit -m "Updated connector metadata"
simple-data-pipe-connector-stackoverflow> git push
```

### Register your connector with the Simple Data Pipe

We are almost ready to run your connector (even though it doesn't do anything, yet!). To run your connector we first have to register it with the Simple Data Pipe:

1. When you deployed the Simple Data Pipe to Bluemix you should have followed the instructions to **manually** deploy it, including cloning the Simple Data repository. If you did not follow these steps, or do not have a local copy of the Simple Data Pipe [click here](https://github.com/ibm-cds-labs/simple-data-pipe) and follow the instructions for **manually** deploying the Simple Data Pipe to Bluemix.
2. Open the _package.json_ file in your local Simple Data Pipe directory.
3. Add a dependency to your new connector repository, similar to the following (be sure to replace _your-github-account_ with your actual GitHub account):

<pre>
"simple-data-pipe-connector-stackoverflow": "https://github.com/<b>your-github-account</b>/simple-data-pipe-connector-stackoverflow",
</pre>

Checkpoint: **Run the Simple Data Pipe**.

We are now ready to deploy the Simple Data Pipe with your connector.

1. Issue the ```cf push``` command from the Cloud Foundry CLI:

    ```simple-data-pipe> cf push```

2. Once your Simple Data Pipe has been updated, navigate to your Bluemix dashboard and open the Simple Data Pipe app (typically called **simple-data-pipe**).
3. Click one of the Routes to launch the Simple Data Pipe application.
4. Click **Create A New Pipe**.
5. You should now see your new connector under _Type_, similar to the following:

[[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-oauth-template/img/ss1.png]]

Note: Your connector won't actually do anything, yet, so there is no need to finish creating the pipe. If you do create the pipe you will need to delete it before proceeeding with the rest of the tutorial. You can do so by clicking **Settings**, under your data pipe name, and then **Delete**.

### Register and receive OAuth credentials from Stack Overflow

OAuth is an open standard for authorization, commonly used to connect to 3rd party APIs, such as Stack Overflow. 
To connect to Stack Overflow we need to register an application and receive OAuth credentials.
The instructions below apply specifically to Stack Overflow, however many services will have similar steps. 

1. To connect to Stack Overflow you will need an account on Stack Apps. <a href="http://stackapps.com/users/join?ssrc=login" target="_blank">Click here</a> to login or create an account.
2. Go to the <a href="http://stackapps.com" target="_blank">Stack Apps home page</a>.
3. Find and click the **Register an application** link. 
4. In the form, set the _Application Name_ (ex. **Simple Data Pipe Connector**).
5. Set the _Description_ (ex. **Simple Data Pipe Connector for Stack Overflow**).
6. Set the _OAuth Domain_ to **mybluemix.net**.
7. Set the _Application Website_ to the Bluemix route for your Simple Data Pipe app (ex. **ht<span>tps://</span>simple-data-pipe-stackoverflow.mybluemix.net/**). Note: you can view and edit the routes assigned to your Simple Data Pipe app from the Bluemix Dashboard:  

    [[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-oauth-template/img/ss2a.png]]
    
8. Click the **Register Your Application** button.

    [[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-oauth-template/img/ss2.png]]

9. After you have registered your application take note of the _Client Id_, _Client Secret_, and _Key_ as you will use this information in the next step to configure authentication for your connector.

    [[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-oauth-template/img/ss3.png]]

#### Implement authentication in your connector

The Simple Data Pipe SDK makes it easy to connect to 3rd party APIs that use OAuth or other authentication schemes by utilizing [Passport](http://passportjs.org/).
Passport is authentication middleware for Node.js with strategies available for a number of 3rd party APIs.

In this example, we will use the [Stack Exchange Passport strategy](https://github.com/geNAZt/passport-stackexchange) to connect to Stack Overflow.
You can find other strategies on the [Passport website](http://passportjs.org/).

1. Start by adding the passport strategy as a dependency in your new connector's _package.json_ file. It should look something like this:

    <pre>
    "dependencies": {
      "bluemix-helper-config": "^0.1.13",
      "fs": "0.0.2",
      "lodash": "^4.3.0",
      <b>"passport-stackexchange": "https://github.com/geNAZt/passport-stackexchange",</b>
      "path": "^0.12.7",
      "simple-data-pipe-sdk": "git://github.com/ibm-cds-labs/simple-data-pipe-sdk.git#pp_validation",
      "util": "^0.10.3"
    },
    </pre>

2. From the command-line run ```npm install``` in the root of your connector project (i.e. **simple-data-pipe-connector-stackoverflow**) to install the Passport dependency:

    ```simple-data-pipe-connector-stackoverflow> npm install```

3. Update the connector to use the Passport strategy:
    1. Open the _lib/index.js_ file.
    2. Find and update the ```dataSourcePassportStrategy``` variable. It should look similar to the following:

    <pre>
    var dataSourcePassportStrategy = require('<b>passport-stackexchange</b>').Strategy;
    </pre>

4. Add any authorization parameters required by the service to the ```getPassportAuthorizationParams``` function. Stack Overflow does not require any custom parameters (the app will be granted read-only access by default), but for the purposes of this tutorial we are going to request access tokens from Stack Overflow that do not expire. Update the ```getPassportAuthorizationParams``` function as follows:

    <pre>
    this.getPassportAuthorizationParams = function() {
      <b>return {no_expiry:true};</b>
    };
    <pre>

5. Add any custom options required by the service to the ```dataSourcePassportStrategy``` object in the ```getPassportStrategy``` function. For Stack Overflow we need to add the Key property.
    
    1. Copy the _Key_ value from the Simple Data Pipe Connector application registered on Stack Apps.
    2. Add a variable at the top of the _index.js_ file with the copied value:
    
        <pre>
        var dataSourcePassportStrategy = require('passport-stackexchange').Strategy; 
        
        <b>var stackoverflowKey = 'VK4XJN3aq4fa3RXOGDJjPg((';</b>
        </pre>
    
    3. Add a _key_ property to the ```dataSourcePassportStrategy``` instance that references the newly created variable:
    
        <pre>
        return new dataSourcePassportStrategy({
          clientID: pipe.clientId,											 // mandatory; oAuth client id; do not change
          clientSecret: pipe.clientSecret,									 // mandatory; oAuth client secret;do not change
          callbackURL: global.getHostUrl() + '/authCallback',		 			 // mandatory; oAuth callback; do not change
          customHeaders: { 'User-Agent': 'Simple Data Pipe demo application'}, // TODO define data source specific strategy options
          <b>key: stackoverflowKey</b>
        },
        </pre>

6. Push your changes to your GitHub account:

    ```
    simple-data-pipe-connector-stackoverflow> git add package.json
    simple-data-pipe-connector-stackoverflow> git add lib/index.js
    simple-data-pipe-connector-stackoverflow> git commit -m "Updated passport strategy"
    simple-data-pipe-connector-stackoverflow> git push
    ```

Checkpoint: **Run the Simple Data Pipe**.

Now that we have OAuth credentials and we have made the appropriate updates to our connector we can test authentication support for our connector from the Simple Data Pipe application.

1. Issue the ```cf push``` command from the Cloud Foundry CLI:

    ```simple-data-pipe> cf push```

2. Open or reload the Simple Data Pipe app.
3. Click **Create A New Pipe**.
4. Under _Type_ select **Stack Overflow** (or the name of your connector).
5. Under _Name_ enter a unique name for this pipe (ex. **stackoverflow**).
6. Click the **Save and continue** button.
7. In the Connect screen, under _Consumer key_ enter the _Client Id_ for the application you registered with Stack Overflow, or other service.
8. Under _Consumer secret_ enter the _Client Secret_ for the application you registered with Stack Overflow, or other service.
9. Click the **Connect to _Connector Name_** button (ex. **Connect to Stack Overflow**).

    [[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-oauth-template/img/ss4.png]]

10. You should be redirected to the Stack Exchange to approve access to the Simple Date Pipe. Click the **Approve** button:

    [[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-oauth-template/img/ss4b.png]]
    
11. Finally, you should be redirected back to the Simple Data Pipe app with a message stating that you have successfully connected:

    [[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-oauth-template/img/ss5.png]]

Note: Your connector still won't do anything, yet. In the next step we will walk through the process of connecting to 
Stack Overflow (or the service you are working with). Before moving on to the next step delete the pipe that was just created:

1. If not already selected, click the name of the new pipe in the left menu.
1. Click **Settings**.
3. Click the **Delete** button.

### Provide a list of data sets

The Simple Data Pipe allows you to provide users with a list of data sets that can be retrieved from the target service.
For the Stack Overflow connector we are going to provide users with a list of popular tags. When the connector is complete a
user will be able to select a tag and retrieve the most popular questions for that tag.
 
1. We are going to be using the [request module](https://github.com/request/request) to make HTTP GET requests to Stack Overflow. Add a dependency to the request module in the _package.json_ file of the new connector:
 
    <pre>
    "dependencies": {
      "bluemix-helper-config": "^0.1.13",
      "fs": "0.0.2",
      "lodash": "^4.3.0",
      "path": "^0.12.7",
      "passport-stackexchange": "https://github.com/geNAZt/passport-stackexchange",
      <b>"request": "^2.69.0",</b>
      "simple-data-pipe-sdk": "git://github.com/ibm-cds-labs/simple-data-pipe-sdk.git",
      "util": "^0.10.3"
    },
    </pre>
    
2. From the command-line run ```npm install``` to install the request dependency:
    
    ```simple-data-pipe-connector-stackoverflow> npm install```


3. Open the _lib/index.js_ file and add a reference to the request module at the top of the file:

    <pre>
    var stackoverflowKey = 'VK4XJN3aq4fa3RXOGDJjPg((';
    
    <b>var request = require('request');</b>
    </pre>

4. Stack Overflow uses gzip to compress responses. We will use the zlib library to decompress the data. Add a reference to the zlib module after the request module: 

    <pre>
    var request = require('request');
    <b>var zlib = require('zlib');</b>
    </pre>

5. The OAuth boilerplate connector (which we used as our baseline for the Stack Overflow connector) defines a function called ```getSampleDataSetList```.
Find the ```getSampleDataSetList``` function and replace the entire function with the following (we will walk through the code below):

    <pre>
    this.getSampleDataSetList = function(pipe, done) {
        
        // auth params required to connector to Stack Overflow 
        var authParams = '&access_token=' + encodeURIComponent(pipe.oAuth.accessToken);
        authParams += "&key="  + encodeURIComponent(stackoverflowKey);
        
        var url = 'https://api.stackexchange.com';
        url += '/2.2/tags'
        url += '?order=desc&sort=popular&site=stackoverflow';
        url += authParams;
        var requestOptions = {
            url : url,
            encoding: null
        };
        
        // submit a request to Stack Overflow to retrieve popular tags 
        request.get(requestOptions, function(err, response, body) {
            if(err) {
                // there was a problem with the request; abort processing
                // by calling the callback and passing along an error message
                return done('Fetch request err: ' + err, null);
            }
            // unzip the response
            zlib.gunzip(body, function(err, dezipped) {
                if(err) {
                    // there was a problem with the request; abort processing
                    // by calling the callback and passing along an error message
                    return done('Fetch request err: ' + err, null);
                }
                
                // get and parse the json response
                var json = dezipped.toString('utf-8');
                var items = JSON.parse(json).items;
                var dataSets = [];
                for (var i=0; i&lt;items.length; i++) {
                    dataSets.push({
                        name: items[i].name,
                        label: items[i].name
                    });
                }
                
                // attach the dataSets to the data pipe configuration
                pipe.tables = dataSets;
                
                // invoke callback and pass along the updated data pipe configuration, which now includes a list of data sets the user gets to choose from.
                return done(null, pipe);
            
            }); // zlib.gunzip
        
        }); // request.get
    
    }; // getSampleDataSetList
    </pre>

The ```getSampleDataSetList``` function starts by declaring authentication parameters to use with the HTTP request.
Stack Overflow requires that the access token and app key be included as parameters.
Here we are using the ```accessToken``` associated with the pipe (this was retrieved and saved by the connector) and the ```stackoverflowKey``` we defined earlier.
Other services may handle authentication differently. Refer to the documentation for the service you are working with.

```
var authParams = '&access_token=' + encodeURIComponent(pipe.oAuth.accessToken);
authParams += "&key="  + encodeURIComponent(stackoverflowKey);
```

After declaring the ```authParams``` we build the URL to retrieve popular tags and issue the request to Stack Overflow.

<pre>
var url = 'https://api.stackexchange.com';
url += '/2.2/tags'
url += '?order=desc&sort=popular&site=stackoverflow';
url += authParams;       
var requestOptions = {
    url : url,
    encoding: null
};
        
// submit a request to Stack Overflow to retrieve popular tags 
request.get(requestOptions, function(err, response, body) {
</pre>

If the request executes successfully we attempt to unzip the response (remember, all responses from Stack Overflow are compressed using gzip. Other services may or may not support this):

```
zlib.gunzip(body, function(err, dezipped) {
```

A sample response from Stack Overflow is below. For more information on the format of the objects received from the Stack Overflow API [click here](https://api.stackexchange.com/docs/wrapper).

```
"items": [
{

    "has_synonyms": true,
    "is_moderator_only": false,
    "is_required": false,
    "count": ​1087657,
    "name": "javascript"

},
{

    "has_synonyms": true,
    "is_moderator_only": false,
    "is_required": false,
    "count": ​1042610,
    "name": "java"

},
...
```

After the response is unzipped we parse it into an object and access the items array on the object.

```
var json = dezipped.toString('utf-8');
var items = JSON.parse(json).items;
```

The items array will contain a list of tags. These tags will be used as data sets.
In the following code snippet we create the ```dataSets``` array and populate it with the tags:
 
```
var dataSets = [];
for (var i=0; i<items.length; i++) {
    dataSets.push({
        name: items[i].name,
        label: items[i].name
    });
}
```
Finally, we attach the ```dataSets``` array to the pipe configuration (to be displayed to the user) and return:

```
// attach the dataSets to the data pipe configuration
pipe.tables = dataSets;

// invoke callback and pass along the updated data pipe configuration, which now includes a list of data sets the user gets to choose from.
return done(null, pipe);
```

Checkpoint: **Run the Simple Data Pipe**.

Now that we are populating a list of data sets let's test it from the Simple Data Pipe application.

1. Make sure you push your changes to your GitHub account:

    ```
    simple-data-pipe-connector-stackoverflow> git add package.json
    simple-data-pipe-connector-stackoverflow> git add lib/index.js
    simple-data-pipe-connector-stackoverflow> git commit -m "Populate dataSets array with tags"
    simple-data-pipe-connector-stackoverflow> git push
    ```

2. Issue the ```cf push``` command from the Cloud Foundry CLI:

    ```simple-data-pipe> cf push```

3. Open or reload the Simple Data Pipe app.
4. Click **Create A New Pipe**.
5. Under _Type_ select **Stack Overflow** (or the name of your connector).
6. Under _Name_ enter a unique name for this pipe (ex. **stackoverflow**).
7. Click the **Save and continue** button.
8. In the Connect screen, under _Consumer key_ enter the _Client Id_ for the application you registered with Stack Overflow, or other service.
9. Under _Consumer secret_ enter the _Client Secret_ for the application you registered with Stack Overflow, or other service.
10. Click the **Connect to _Connector Name_** button (ex. **Connect to Stack Overflow**). Note: since we have already authenticated you should not be redirected to Stack Overflow.
11. Click the **Save and continue** button.
12. On the _Filter Data_ page you should now see your data set list, similar to the following:

    [[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-oauth-template/img/ss6.png]]

### Implement logic to connect and retrieve data

The final step in building our connector is to retrieve data from your service to be stored in Cloudant. We are going to return
the most active questions for the specified tag in Stack Overflow. There are two functions we will need to modify:

1. Override the ```doConnect``` function to perform any custom work required before pulling data from the service.
Typically, this function is used to refresh expiring access tokens. For the purposes of this tutorial we are using non-expiring
access tokens from Stack Overflow. Refer to the documentation for the service you are working with to determine if you need
to refresh expiring access tokens.

    ```
    this.doConnectStep = function( done, pipeRunStep, pipeRunStats, pipeRunLog, pipe, pipeRunner ){
        // do nothing by default
        return done();
    };
    ```

2. Override the ```fetchRecords``` function to pull data from the target service and push records
to Cloudant. For the Stack Overflow connector replace the ```fetchRecords``` function with the one below:

    <pre>
    this.fetchRecords = function( dataSet, pushRecordFn, done, pipeRunStep, pipeRunStats, pipeRunLog, pipe, pipeRunner ){
    
        pipeRunLog.debug('Fetching ' + dataSet.name + ' questions from Stack Overflow.');
    
        // auth params required to connect to to Stack Overflow 
        var authParams = '&access_token=' + encodeURIComponent(pipe.oAuth.accessToken);
        authParams += "&key="  + encodeURIComponent(stackoverflowKey);
        
        // tag to run
        var tagParam = '&tagged=' + encodeURIComponent(dataSet.name);
        
        var url = 'https://api.stackexchange.com';
        url += '/2.2/search'
        url += '?order=desc&sort=activity&site=stackoverflow&filter=withbody';
        url += authParams;
        url += tagParam;
        var requestOptions = {
            url : url,
            encoding: null
        };
        
        // submit a request to Stack Overflow to retrieve most active questions for the specified tag 
        request.get(requestOptions, function(err, response, body) {
            if(err) {
                // there was a problem with the request; abort processing
                // by calling the callback and passing along an error message
                return done('Fetch request err: ' + err, pipe);
            }
            // unzip the response
            zlib.gunzip(body, function(err, dezipped) {
                if(err) {
                    // there was a problem with the request; abort processing
                    // by calling the callback and passing along an error message
                    return done('Fetch request err: ' + err, pipe);
                }
                
                // get and parse the json response
                var json = dezipped.toString('utf-8');
                var items = JSON.parse(json).items;
                for (var i=0; i&lt;items.length; i++) {
                    pushRecordFn(items[i]);
                };
            
                // finish
                return done();
            
            }); // zlib.gunzip
        
        }); // request.get
    
    }; // fetchRecords
    </pre>

Similar to the ```getSampleDataSetList``` function the ```fetchRecords``` function starts by declaring authentication parameters to use with the HTTP request.

```
var authParams = '&access_token=' + encodeURIComponent(pipe.oAuth.accessToken);
authParams += "&key="  + encodeURIComponent(stackoverflowKey);
```

After declaring the ```authParams``` we set the ```tagParam``` to be used to filter only those questions that match the tag selected by the user.
In this case the tag is the name of the data set.

```
var tagParam = '&tagged=' + encodeURIComponent(dataSet.name);
```
     
Then we build the URL to retrieve the most active questions for the specified tag and issue the request to Stack Overflow.

<pre>
var url = 'https://api.stackexchange.com';
url += '/2.2/search'
url += '?order=desc&sort=activity&site=stackoverflow&filter=withbody';
url += authParams;
url += tagParam;
var requestOptions = {
    url : url,
    encoding: null
};
        
// submit a request to Stack Overflow to retrieve popular tags 
request.get(requestOptions, function(err, response, body) {
</pre>

If the request executes successfully we attempt to unzip the response:

```
zlib.gunzip(body, function(err, dezipped) {
```

After the response is unzipped we parse it into an object and access the items array on the object.

```
var json = dezipped.toString('utf-8');
var items = JSON.parse(json).items;
```

This time the items array will contain a list of questions. This is the data that will be pushed to Cloudant.
To push the records to Cloudant we simply call the ```pushRecordFn``` function that was passed into this function.
You can pass the entire items array (```pushRecordFn(items)```), or push each item individually. Here we push each
item individually:
 
```
for (var i=0; i<items.length; i++) {
    pushRecordFn(items[i]);
};
```

When we are finished we simply call done:

```
return done();
```

Checkpoint: **Run the Simple Data Pipe**.

That's it. We should now have a fully functional connector. Let's test it: 

1. Make sure you push your changes to your GitHub account:

    ```
    simple-data-pipe-connector-stackoverflow> git add lib/index.js
    simple-data-pipe-connector-stackoverflow> git commit -m "Fetch questions for the selected tag"
    simple-data-pipe-connector-stackoverflow> git push
    ```

2. Issue the ```cf push``` command from the Cloud Foundry CLI:

    ```simple-data-pipe> cf push```

3. Open or reload the Simple Data Pipe app.
4. If not already selected, click the data pipe you created previously (if you deleted it then follow the steps above to create a new data pipe).
5. Click **Filter Data** under the name of your pipe.
6. Select a tag from the list and click **Save and continue**.
7. On the _Schedule_ page click **Save and continue**.
8. On the _Activity_ page click **Run now**:

    [[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-oauth-template/img/ss7.png]]

9. After your data pipe has finished running click the **View Details** button:

    [[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-oauth-template/img/ss8.png]]
    
10. The details page will show you the status of each run, including the number of records moved by the pipe into Cloudant:

    [[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-oauth-template/img/ss9.png]]
    
11. Navigate to your Cloudant dashboard for the Simple Data Pipe and you will see a new database has been created:
 
    [[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-oauth-template/img/ss10.png]]

12. Click the database name (ex. **stackoverflow_javascript**).
13. Click the edit document button for one of the documents and you will see the data moved by the pipe into Cloudant.
Here is an example of a Stack Overflow question:
 
    [[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-oauth-template/img/ss11.png]]

### Next Steps

Now that you've created a fully functional connector here are a few next steps to consider:

1. Make sure you are retrieving all the data you need.
    
    * Add support for paging, if necessary, to retrieve more records. In this example we are only returning the first 30 results from Stack Overflow; maybe you want to return 100 or 1,000.
    
    * Retrieve other related data from the same or other data sources. We are only returning questions from Stack Overflow. It would make sense to return the top answers for each question as well.

2. Enhance your connector with other Bluemix services.

    * You can add services, such as [Watson Tone Analyzer](http://www.ibm.com/smarterplanet/us/en/ibmwatson/developercloud/tone-analyzer.html), to modify or enhance your data. 

3. Optimize your data format.  

    * Optimize the format of the data you are saving to Cloudant based on how you plan to consume that data. For example, consider if you should embed related documents (i.e. answers with questions) or flatten your data.  

4. Connect to more services.

    * Follow these same steps to create connectors to retrieve data from other services.

5. Update the README.md file

    The connector's `README.md` main purpose is to guide Simple Data Pipe users through the connector deployment process: 
        * Verify that the stated pre-requisites can be met.
        * Deploy the Simple Data Pipe application.
        * Provision Bluemix services that are required by the connector.
        * If required, outline how to configure OAuth access in the cloud data source.
        
    The starter code contains README.md files that you can customize as needed.