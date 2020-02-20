Formol is separated in 
 * An _API server_ that manage authentication, polls and statistics
 * A _backend_ that listen asynchronous tasks and generate the static page of the poll
 * A _dashboard_ gives a user-friendly way to manages their polls and their account.

## API
The API have 5 main services exposed:
 * Authentication
 * Authorization
 * Account management
 * Polls management
 * Stats management

### Authentication/Authorization
For the Authentication we will uses a basic _user/email+password_ credentials set. When the user is successfully authenticated, the API will give to the user a _JWT_ token with a _expiration delay_ of **2h** or with a expiration delay of **1 week** if the user selected _Stay my session active_ on the login form or via the API.

For invalidating JWT tokens on logout, we will stores the JWT ID (`jti`) into the Redis server and check if the value is present or not. In case is it, the API will return `expired token` message.

### Rate limits
For protecting the API of any abuse, we will add theses limitations:
 * 10 calls/minutes for _account sign-in/sign-up_.
 * 30 calls/minutes for polls creations, updates and deletes (for avoiding to create too many intensive tasks per user)
 * No rate-limit for stats routes.

> _Note:_ for now, we are still searching a good solution for protecting `POST /stats/:poll-uuid` of potential attacks.  

### Functional diagram: Poll generation on creation/update
![](https://raw.githubusercontent.com/SN-DAI18-20/Formol/master/.github/wiki/images/formol-poll-generation-functional-diagram.png)

### Poll routes
Global routes:
 * GET /polls: return all available polls
 * POST /polls: create a new poll

Manage specific poll:
 * GET /polls/:uuid: return informations about the requested poll
 * PATCH /polls/:uuid: patch informations about the requested poll
 * DELETE /polls/:uuid delete the requested poll
 
Manage revisions of a poll:
 * GET /polls/:uuid/versions: return all available versions about the requested poll
 * PATCH /polls/:uuid/versions/:version: update the requested version of the requested poll
 * DELETE /polls/:uuid/versions/:version: delete the requested version of the requested poll
 
Manage the form of the poll:
 * GET /polls/:uuid/form: return the structure of the requested poll
 * POST /polls/:uuid/form: update the structure of the requested poll
 
Manage the list of recipients of the poll:
 * GET /polls/:uuid/recipients: return the list of recipients of the requested poll
 * POST /polls/:uuid/recipients: add a new recipient to the list of recipients of the requested poll
 * POST /polls/:uuid/recipients/:recipient/reinvite: send a new invitation for  
 * DELETE /polls/:uuid/recipients/:recipient: delete a recipient for the requested poll
 * PUT /polls/:uuid/recipients: erase the current list of recipients by the received list for the requested poll

Get events informations of the poll:
 * GET /polls/:uuid/events: return all events of the requested poll
 * GET /polls/:uuid/events/:event_id: return requested event for the requested poll

### Statistics
As requested, we will purposes two ways to return statistics:
 * Raw data
 * Using the Net promoter score (NPS).

We will exposes one route for each of theses methods.

## Front-end
...

## Poll generation and hosting
The poll generation is done by a asynchronous backend that retrieve poll informations and generate all static assets. The backend stores the content inside the S3 server (if used) or inside the filesystem.

For rendering the poll to the user, we will use a webserver (Nginx) that create a proxy for the s3 server (if used) or render the static page hosted locally.

Downloading the `zip` archive for allowing a user to host themself, it will be delivered to the user directly via the webserver that returns the archive from the filesystem or via the s3server.

