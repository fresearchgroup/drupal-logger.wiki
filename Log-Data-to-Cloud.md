 ## Description
 
 * This feature creates a backup of the event log database by instataneously writing to a csv file every new record that is being logged to the database. All that is required is a google account for cloud storage (Drive) and a few implementation steps.
 * In totality, the following python libraries were required for implementing this feature :
   * import time
   * import json
   * import gspread (Connects to a particular spreadsheet and a worksheet)
   * from oauth2client.client import SignedJwtAssertionCredentials (For authentication via service key)
    Implementation
    
 * Prerequisites for implementing this functionality include a cloud storage, in this project we have used Google Drive which provides 15GB of free storage to begin with. Apparently, more storage can be purchased by upgrading Drive
Since security is a major concern for logging data which might include important credentials, Drive supports authentication using Google APIs.
 * Google APIs use the OAuth 2.0 protocol for authentication and authorization. Google supports common OAuth 2.0 scenarios such as those for web server, installed, and client-side applications. The basic steps to be followed for using OAuth 2.0 are :
   * Obtain OAuth 2.0 credentials from the Google API Console : Visit the Google API Console to obtain OAuth 2.0 credentials such as a client ID and client secret that are known to both Google and your application.  Note: The spreadsheet to which the backup is been taken has to be shared with the Client ID specified in the service key obtained from the credentials section in the Google Developers console. This key is in available in json & P12 format.
   * Obtain an access token from the Google Authorization Server. Before event log can access private data using a Google API, it must obtain an access token that grants access to that API. A single access token can grant varying degrees of access to multiple APIs. A variable parameter called scope controls the set of resources and operations that an access token permits. During the access-token request, event log sends one or more values in the scope parameter. Note: Scope for event log is https://spreadsheets.google.com/feeds
   * Send the access token to an API: Access tokens are valid only for the set of operations and resources described in the scope of the token request. 
   * Refresh the access token, if necessary: Access tokens have limited lifetimes. If event log needs access to a Google API beyond the lifetime of a single access token, it can obtain a refresh token. A refresh token allows event log to obtain new access tokens.
 * The data to be logged is collected from the MySQL drupal database (event_log) by ‘MySQLdb’  library. 
 * This data is logged to the Google Spreadsheet by the ‘gspread’ library.
 * This python script can be executed by using the exec function in PHP through sub-module.
 