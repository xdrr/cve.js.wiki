CVE.js provides an event notification system using the Broadcast Channel Web API.

Each handle may subscribe to events by calling the `on(channel_name)` method which returns a Promise that resolves a message object whenever a broadcast message is sent on the specified channel after the subscription occurs.

## Logout events

The current use of event notifications is for logout events.

To have each of the CVE.js instances receive a logout event notification, ensure they subscribe to the `logout` channel each time a user successfully logs in.

```js
# login code
await client.login();

# internal login code
...

# logout event handler
if (success) {
    client.on('logout').then(msg => alert(msg.message));
}
```

This event will be triggered once, whenever any handle calls `client.logout()`.

### Logout message object

```js
{error: "LOGOUT", message: "..."}
```
