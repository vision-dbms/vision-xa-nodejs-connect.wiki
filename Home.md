# Connecting Vision to External Environments

## **THIS PROJECT IS A WORK IN PROGRESS.   THIS STATEMENT IS IN ALL CAPS TO MAKE SURE THAT IS CLEAR!**

This document describes how to incorporate a <b>Node.js</b> module to
connect Vision with external environments.  <b>Node.js</b> is an
open-source, cross-platform, JavaScript runtime environment.
<b>Node.js</b> allows unifying web-application development
around a single programming language, rather than different languages
for server- and client-side scripts.

The instructions for installing the [node](https://nodejs.org) module
are available in the [README](../blob/inprog/README.md).  This document describes the
starter protocol provided to interact with JSON from two
perspectives:

* [Vision Connect](https://github.com/vision-dbms/vision-xa-nodejs-connect)
   * A node.js native add-on to Vision
   * Runs url from Vision 
   * Returns JSON which Vision parses into a navigateable structure

* [Vision Server](https://github.com/vision-dbms/vision-xa-nodejs-serve) 
   * Configurable web server implementing a simple Vision expression evaluation
   * Invoked by Vision or non-Vision clients such as Python
   * Uses JSON to communicate between Vision server and client


***


##  The _node.vis_ file and the <b>JS</b> Class

The <i>node.vis</i> file contains the protocol to create the Vision <b>JS</b>
class designed to interact with the _nodejs_ module.  The methods are written in
Vision, but are highly stylized in a way that interfaces with the JS
langauge and JS objects.  (For those of you who can't read between the lines, that means that Mike named and implemented these methods :-) ).
The class and its methods are included with the _nodejs_ downloaded from git.

### Open an External Connection

To start, you need to create a connection to an external object using
the _serverByName:_ message defined at the <b>JS</b> class.

> !jsConnect <- JS serverByName: "Node_Fetch" ;

The parameter to this message references an entry in the
<i>sessions.cfg</i> file in the form:

<pre>
Connection_Template Begin
Name Node_Fetch
Program $$(DummyLocation)/vision-xa-nodejs-connect/setup.js
Option plumbed
Connection_Template End
</pre>

When you run this expression, you should see a _node_ subprocess
created and owned by your current _batchvision_ session.


> &nbsp; &nbsp;   \_ current/vision/software/builds/Linux/bin/batchvision <br>
> &nbsp; &nbsp; &nbsp;  &nbsp; &nbsp; |   <b>\_ node current/vision-xa-nodejs-connect/setup.js </b> <br>

The file _combined.log_ will be created or updated in your current directory with lines in the form:

> { "level":"info","yargv":{"_":["-plumbed"],"":"../../software/inprog/vision-xa-nodejs-connect/setup.js"},"pid":9492," service":"vision-fetch"} <br>
> {"level":"info","message":true,"pid":9492,"service":"vision-fetch"} <br>
> {"level":"info","runState":"Starting","activityCount":0,"activeOfferCount":0,"passiveOfferCount":0,"listenerCount":0,"rest[],"pid":9492,"service":"vision-fetch"} <br>
> {"level":"info","runState":"Running","activityCount":2,"activeOfferCount":1,"passiveOfferCount":0,"listenerCount":0,"rest[],"pid":9492,"service":"vision-fetch"} <br>



### Building JS Objects

You can create an object in Vision that can be delivered as JSON
to an external environment.  JS objects are written in key/value pairs.
Keys must be strings, and values can be numbers, strings, arrays,
or other JS objects.

To create a new object use:

> !jsObject <- jsConnect newObject ;

<b>jsObject</b> represents a basic JS object.  To add simple
key/value pairs to this object, use:

> jsObject
>    set: "keyString" to: "this is a string" .
>    set: "keyNumber" to: 123.45 .
>  ;

To look at the key/value pairs in this object use:

> jsObject display;

You can access an individual value in this object using the <i>get:</i>
message.  The parameter to <i>get:</i> can be supplied as either a
string or block and names the key you want to retrieve:


> jsObject get: "keyString"

or

> jsObject get: [ keyString ]

For simple navigations, the string form is often preferred.
You will see later examples where the advantages of using the block
form become more obvious.

You can create and name a reference to a JSON array using:

> jsObject <br>
>    set: "ids" toArrayFrom: ("FDS", "IBM", "MSFT") ; <br>
> jsObject display ; <br>

Notice that the display prints values for atomic data types like
number and string.  Since _ids_ references an external array object, you will just
see an indication that the value is _JS_.  The <i>get:</i> message can
be used to navigate to a structure within the JS object and display
its content.

>  jsObject get: "ids" . display ;

or

> jsObject get: [ ids ] . display ;

Since the _ids_ object is a JSON array, the displayed output is an
enumerated list of position/value pairs.  You can look at a specific
element in this array using the _get:_ message with an integer value
as its parameter.  Note that the array is indexed starting at 0.  To
see the first element, use:

> jsObject get: "ids" . get: 0

One advantage of using the block form for the _get:_ parameter is
that the entire library of JS functions are available as operations.
For example, to get the length of the array and display each element, use:

> !ids <- jsObject get: "ids" ; <br>
> !length <- ids get: [ length ] ;   #<-- this is a JS function <br>
> length sequence0 <br>
> do: [ print ; ^my ids get: ^self . printNL ] ; <br>


JS objects can reference other JS objects.  For example:

> !idInputs <- jsConnect newObject <br>
>    set: "type" to: "Security" . <br>
>    set: "ids" toArrayFrom: ("FDS", "IBM", "MSFT") ; <br>

> !settingInputs <- jsConnect newObject <br>
>    set: "curr" to: "USD" . <br>
>    set: "adjust" to: "NO" ; <br>

> !requestObject <- jsConnect newObject <br>
>    set: "inputs" to: idInputs . <br>
>    set: "settings" to: settingInputs ; <br>

> "--- Display requestObject: " printNL ; <br>
> requestObject display ; <br>

> "--- Display requestObject settings: " printNL ; <br>
> requestObject get: "settings" . display ; <br>


You can navigate the JSON object using multiple _get:_ messages:

> requestObject get: "settings" . get: "adjust"

Alternatively, messages can be applied within a single block:

> requestObject get: [ settings adjust ]

The _at:_ message can be used to reference a JSON array element from within a block.
For example, both of the expressions below can be used to find the second identifier:

> requestObject get: "inputs" . get: "ids" . get: 1 . printNL ; <br>

> requestObject get: [ inputs ids at: 1 ] . printNL ;  <br>


***


## Defining and Running a URL

You can use the JS objects to run a url and return data as a JSON text object or a parsed, navigateable JS structure.

### Running a URL and Navigating the JSON Response

To run a url and return a JSON text blob, use:

> !url <- "https://data.cityofnewyork.us/api/views/he7q-3hwy/rows.json?accessType=DOWNLOAD" ; <br>
> jsConnect fetchTextFrom: url . display ; <br>

This is a public url and returns all sorts of interesting subway information:

> promise             JS <br>
> status              success <br>
> result              { <br>
>   "meta" : { <br>
>     "view" : { <br>
>       "id" : "he7q-3hwy", <br>
>       "name" : "DOITT_SUBWAY_ENTRANCE_01_13SEPT2010", <br>
>       "averageRating" : 0, <br>
>       "createdAt" : 1365616189, <br>
>       "displayType" : "geoRows", <br>
>       "downloadCount" : 11744, <br>
>       "hideFromCatalog" : true, <br>
> ... <br>

When you fetch a url, the file _combined.log_ will be updated in your current directory with lines in the form:

> {"level":"info","url":"https://data.cityofnewyork.us/api/views/he7q-3hwy/rows.json?accessType=DOWNLOAD","options":{},"pid":9492,"service":"vision-fetch"}

Instead of having to parse the text yourself, you can run the _fetchJSONFrom:_ message to return a navigateable data structure:

> !url <- "https://data.cityofnewyork.us/api/views/he7q-3hwy/rows.json?accessType=DOWNLOAD" ; <br>
> !response <- jsConnect fetchJSONFrom: url ;<br>
> response display ;

Returns the JS object and displays:

> promise             JS <br>
> status              success <br>
> result              JS <br>

The variable _response_ references a JS object.  The _display_ message shows the status of running the url which returns the string value _success_ and returns the actual results in the object named _result_.  Navigating to that object shows:

> response get: "result" . display ;

displays: 

>  meta                JS <br>
> data                JS <br>

showing that there are two key/value pairs in the _result_ object, _meta_ and _data_, and both keys reference other objects.  Navigating further:

> response get: [ result meta ] . display ;

displays:

> view   JS <br>

showing that there is one key/value in this object named _view_.  Navigating further:

> response get: [ result meta view ] . display ;

displays:

> id                  he7q-3hwy <br>
> name                DOITT_SUBWAY_ENTRANCE_01_13SEPT2010 <br>
> averageRating               0 <br>
> createdAt           1365616189 <br>
> displayType         geoRows <br>
> downloadCount           11785 <br>
> ... <br>
 

Let's try another one.  Here's a public url that accesses earthquake data:

> !jsConnect <- JS serverByName: "Node_Fetch" ; <br>
> !url <- "https://soda.demo.socrata.com/resource/6yvf-kk3n.json?source=nn" ; <br>
> !response <- jsConnect fetchJSONFrom: url ; <br>
> response display ; <br>

displays:

> promise             JS <br>
> status              success <br>
> result              JS <br>

Let's take a look at the value of _result_:

response get: "result" . display ; <br>

displays:

> 0                   JS <br>
> 1                   JS <br>
> 2                   JS <br>
> 3                   JS <br>
> ...

This display indicates that the object returned in _result_ is a JS array.  To look at a specific element in the array, use:

> response get: "result" . get: 0 . display ; <br>

displays:

> source              nn <br>
> earthquake_id       nn00444821 <br>
> magnitude           1.84 <br>
> depth               8.9453 <br>
> number_of_stations  12 <br>
> region              17km ENE of Hawthorne, Nevada <br>

To get the length of the array and display some of this information for each record, use:

> !count <- response get: [ result length ] ; <br>
> "Array contains: " print ; count print ; " elements." printNL ; <br>
> !result <- response get: [ result ] ; <br>
> count sequence0 <br>
> do: [ !record <- ^my result get: ^self ; <br>
>       record get: "earthquake_id" . print: 20 ; <br>
>       record get: "region" . print: 40 ; <br>
>       record get: "magnitude" . printNL ; <br>
>     ] ; <br>

displays:

> Array contains:       511 elements. <br>
> nn00444821          17km ENE of Hawthorne, Nevada           1.84 <br>
> nn00445798          16km ENE of Hawthorne, Nevada           0.9 <br>
> nn00446695          37km SE of Hawthorne, Nevada            1.14 <br>
> nn00446718          38km SE of Hawthorne, Nevada            0.92 <br>


### Adding a Post Body

> !url <- "http://cts-fql-proxy.factset.io/getdata?username=LNEWMAN&serial_number=any&homecluster=3&" ;  <br>

> #--  create headers object <br>
> !headers <- jsConnect newObject <br>
>   set: "Content-Type" to: "application/json" ; <br>

> #--  create a post body and plug in expressions and ids  <br>
> !body <- jsConnect newObject <br>
>    set: "ids" toArrayFrom: ("FDS", "XOM-US", "foo", "MSFT") . <br>
>    set: "expressions" toArrayFrom: ("PROPER_NAME","P(0,-10)" ) ; <br>
> ; <br>

> #--  create options object that supplies both header and body <br>
> !options <- jsConnect newObject <br>
>    set: "method" to: "post" . <br>
>    set: "headers" to: (headers global get: [ :URLSearchParams \\.new:^my headers jsParam ]) . <br>
>    set:  "body" to: (body global get: [ JSON stringify: ^my body jsParam ] ). <br>
> ; <br>


> !json <- jsConnect fetchJSONFrom: url withOptions: options ; <br>
> json get: [ result data at: 0 ] . display ;  <br>

> displays:

> error                       0  <br>
> request_id          FDS  <br>
> expression          PROPER_NAME  <br>
> values              JS  <br>
> data_type           STRING  <br>
> object_type         SCALAR  <br>
> value               FactSet Research Systems Inc.  <br>



***


## Creating and Using a Web Service

### Setting up the Service

* Environment Variables

   * setenv VisionNodeServeRoot ../software/20181106/vision-xa-nodejs-serve
   * setenv vision_xa_nodejs_serve_http_port 10010

   * setenv VxaICE 1

* run node.js vision-dbsm/connect and express.js server

   * cd $VisionNodeServeRoot
   * node index &

*  test access via curl
   * curl 'http://hostname.foo.com:10010/vision/api?expression=AdminTools+totalNetworkAllocation+printWithCommasNL:18.0;'

*  sessions.cfg entry

> Connection_Template Begin <br>
> Name NodeEvaluator <br>
> Program $$(FedVisionRoot)/scripts/startFederation.cmd -u node <br>
> Connection_Template End <br>


### Adding some_vconnect_ functions in PYthon

Create a file named _vconnect.py_ that includes the following.  Note that PYthon is indention sensitive and markdown samples are not, so this code will NOT copy-and-paste nicely into your python session.

> import urllib.request as ur <br>
> import urllib.parse as up <br>
> import json <br>

> def runvexpression(query): <br>
   > &nbsp; &nbsp; url='http://hostname.foo.com:10010/vision/api' <br>
   > &nbsp; &nbsp;request = url + '?expression=' + query <br>
   > &nbsp; &nbsp;response=ur.urlopen(request) <br>
   > &nbsp; &nbsp;return response.read().decode('ascii') <br>

> def runvision(query): <br>
   > &nbsp; &nbsp; url='http://hostname.foo.com:10010/vision/api' <br>
   >  &nbsp; &nbsp; request=ur.Request(url,up.urlencode(query).encode('ascii')) <br>
   >  &nbsp; &nbsp; response=ur.urlopen(request) <br>
   >  &nbsp; &nbsp; return response.read().decode('ascii') <br>

> def runvisionJSON(query): <br>
   >  &nbsp; &nbsp; return json.loads(runvision(query)) <br>

Include the following import in your python code:

> import vconnect as vc


###  Simple Vision Request in PYthon

The PYthon code:

> ################ <br>
> ### Running a Basic Vision Expression <br>
> ################ <br>
>  
> #--  Put your Vision expression inside single quotes. Use 3 quote marks to store a multi-line string <br>
> query = ''' <br>
> SecurityMap locateId: "FDS" . profile <br>
> ''' <br>

> #--  Call Vision to run the expression <br>
> response = vc.runfvision({'expression' : query}) <br>

> #--- Print the response <br>
> print (response) <br>

Displays:

> SecurityMap entry 303075105 <br>
> Aliases: CUSIP_303075105 | MSCITSCODE_TS66137 | PERMID_DJC0PL-S-US | SEDOL_2329770 | TICKERUS_FDS |  <br>

>  * FactSet   303075105    FDS          FACTSET RESEARCH SYSTEMS INC <br>

###  Passing JSON Objects to and from Vision

The PYthon code:

> query = ''' <br>

> !acct <- Account findId: "SP50" ; <br>

> #--  Create a JS object with some key/value pairs <br>
> !data <- JS newObject  <br>
>    set: "id" to: acct id . <br>
>    set: "name" to: acct name . <br>
>    set: "count" to: acct holdings count . <br>
>    set: "date" to: acct holdingsDate asInteger ; <br>
>    
> #-- Return the object as JSON    <br>
>  JS jsObject returnJSON: data jsParam <br>

> ''' <br>

> #--  Call Vision to run the expression, returning a JS object <br>
> response_json = vc.runfvisionJSON({'expression' : query}) <br>

> #--- Print the response and its type <br>
> print ("the response is of type ",  type(response_json)) <br>
> print (response_json) <br>

> #-- When we use the JSON call, the response is converted to a python dictionary <br>
> #--   so we can access elements directly <br>
> print("We can access pieces of the response:") <br>
> print ("Id is: " , response_json['id'], " and name is: ", response_json['name']) <br>

Displays:

> the response is of type  <class 'dict'> <br>
> {'id': 'SP50', 'name': 'S&P 500', 'count': 505, 'date': 20200702} <br>

> We can access pieces of the response: <br>
> Id is:  SP50  and name is:  S&P 500
